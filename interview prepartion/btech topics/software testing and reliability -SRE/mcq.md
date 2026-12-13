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

**A.** `200 × 0.6 = 120 h` verification; `200 × 0.4 = 80 h` validation.

</details>

**2.** A 500-hour testing effort splits as: unit 40%, integration 25%, system 20%, acceptance 15%. How many hours go to integration testing?

A. 125 h
B. 100 h
C. 200 h
D. 75 h

<details><summary>Answer</summary>

**A — 125 h.** `500 × 0.25 = 125`.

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

**A — 45.5 min.** `30 sec + 300 sec + 2,400 sec = 2,730 sec = 45.5 min`.

</details>

**4.** A "healthy" testing pyramid ratio is roughly 70% unit / 20% integration / 10% E2E. For a suite of 1,000 total tests, how many tests fall at each level?

A. 700 unit; 200 integration; 100 E2E
B. 500; 300; 200
C. 800; 100; 100
D. 600; 300; 100

<details><summary>Answer</summary>

**A.** `1,000 × 0.70 = 700`, `1,000 × 0.20 = 200`, `1,000 × 0.10 = 100`.

</details>

**5.** 20 E2E tests run before every release; each has a 5% chance of a *false* (flaky, not a real bug) failure per run. What is the expected number of flaky false failures in one full run of all 20?

A. 1
B. 5
C. 0.05
D. 20

<details><summary>Answer</summary>

**A — 1.** `20 × 0.05 = 1`.

</details>

**6.** Unit tests (30 sec) run on every commit (50 commits/day); the 40-minute E2E suite runs once/day. What is the total daily time spent on unit-test runs versus the single daily E2E run?

A. 25 min (unit, across 50 runs) vs. 40 min (E2E, one run)
B. 40 min (unit) vs. 25 min (E2E)
C. Equal at 30 min each
D. 1,500 min (unit) vs. 40 min (E2E)

<details><summary>Answer</summary>

**A.** `50 × 30 sec = 1,500 sec = 25 min` total unit-test time/day, versus a single 40-min E2E run — unit tests still give far faster per-commit feedback despite more cumulative daily time.

</details>

**7.** Maintenance cost per test: unit=1 unit, integration=3 units, E2E=10 units. For a suite of 700 unit / 200 integration / 100 E2E tests, what is the total relative maintenance cost, and what % of it comes from the E2E tests (only 10% of the test *count*)?

A. Total=2,300; E2E contributes ≈43.5% despite being only 10% of the test count
B. Total=1,000; E2E contributes 100%
C. Total=700; E2E contributes 0%
D. Total=2,300; E2E contributes 10%

<details><summary>Answer</summary>

**A.** `700×1 + 200×3 + 100×10 = 700+600+1,000 = 2,300`. E2E's share `= 1,000/2,300 ≈ 43.5%` — a concrete illustration of why the smallest tier of the pyramid is disproportionately expensive to maintain.

</details>

---

## Module 3: Testing Techniques (Black-Box, White-Box, Grey-Box, EP, BVA)

**8.** An age field accepts integer values 18–60 inclusive, using Equivalence Partitioning. How many equivalence classes exist (below-range, in-range, above-range), and how many representative test cases are needed at minimum?

A. 3 partitions; 3 test cases
B. 2 partitions; 2 test cases
C. 43 partitions; 43 test cases
D. 1 partition; 1 test case

<details><summary>Answer</summary>

**A.** 3 partitions: `<18` (invalid), `18–60` (valid), `>60` (invalid) — minimum 1 representative test case per partition = 3 total.

</details>

**9.** For the same 18–60 field, exhaustively testing every valid value requires how many test cases?

A. 43
B. 42
C. 60
D. 18

<details><summary>Answer</summary>

**A — 43.** `60 − 18 + 1 = 43`.

</details>

**10.** EP reduces the exhaustive 43-value valid range down to just 1 representative valid test case. What is the resulting reduction factor for the valid-range portion alone?

A. 43×
B. 3×
C. 14.3×
D. 2×

<details><summary>Answer</summary>

**A — 43×.** `43 / 1 = 43`.

</details>

**11.** Boundary Value Analysis (BVA) for the same field tests the boundaries and the values just outside them: 17, 18, 19 (lower cluster) and 59, 60, 61 (upper cluster). How many BVA test cases does this require?

A. 6
B. 2
C. 4
D. 43

<details><summary>Answer</summary>

**A — 6.** 3 values at each of the 2 boundaries `= 6`.

</details>

**12.** A password-length field is valid for 6–20 characters inclusive. Using the same BVA approach (boundary ± 1 at both ends), how many test cases are needed?

A. 6
B. 3
C. 15
D. 2

<details><summary>Answer</summary>

**A — 6.** `5,6,7` (lower cluster) and `19,20,21` (upper cluster) `= 6`.

</details>

**13.** A form has 4 independent fields, each needing 3 EP representative values. Full combinatorial testing needs `3⁴=81` test cases. Testing each field's 3 values independently (one at a time against fixed baselines for the others) needs roughly `4×3=12` test cases. What is the reduction factor?

A. 6.75×
B. 27×
C. 3×
D. 4×

<details><summary>Answer</summary>

**A — 6.75×.** `81 / 12 = 6.75`.

</details>

**14.** A 100-element array has valid indices 0–99. Using BVA (boundary ± 1 at each end: `-1, 0, 1, 98, 99, 100`), how many test values are needed?

A. 6
B. 100
C. 99
D. 4

<details><summary>Answer</summary>

**A — 6.** 3 values at each boundary `= 6`.

</details>

**15.** A discount-percentage field accepts 0–100 inclusive. Combining EP (1 valid representative, e.g. 50, + 2 invalid representatives, e.g. -1 and 101 = 3 values: `{-1, 50, 101}`) with BVA (`{-1, 0, 1, 99, 100, 101}` = 6 values), how many *unique* test values result after removing the duplicates shared between both sets (-1 and 101 appear in both)?

A. 7
B. 9
C. 3
D. 6

<details><summary>Answer</summary>

**A — 7.** Union of `{-1,50,101}` and `{-1,0,1,99,100,101}` `= {-1,0,1,50,99,100,101}` = 7 unique values.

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

**A.** One run `= 500 × 0.8 sec = 400 sec ≈ 6.67 min`. `15 runs × 6.67 min ≈ 100 min ≈ 1.67 hours/day`.

</details>

**17.** A feature requires 12 TDD red-green-refactor cycles, each averaging 8 minutes. How long does pure TDD cycle time take for the full feature?

A. 96 min (1.6 hours)
B. 12 min
C. 8 min
D. 144 min

<details><summary>Answer</summary>

**A.** `12 × 8 = 96 min = 1.6 hours`.

</details>

**18.** A test suite makes 300 calls to a real external API at 2 sec/call (network latency). Mocking the API drops each call to 2 ms. What time is saved by mocking?

A. ≈10 min saved
B. ≈5 min saved
C. ≈1 min saved
D. ≈0.6 sec saved

<details><summary>Answer</summary>

**A.** Real: `300 × 2 sec = 600 sec = 10 min`. Mocked: `300 × 0.002 sec = 0.6 sec` (negligible). Savings `≈ 10 min`.

</details>

**19.** A full regression suite has 500 tests; a smoke-test subset uses just 4% of them. How many smoke tests run?

A. 20
B. 50
C. 4
D. 200

<details><summary>Answer</summary>

**A — 20.** `500 × 0.04 = 20`.

</details>

**20.** After a small bug fix, a sanity check runs only the 2 directly-affected test modules out of 20 total (10 tests/module average). How many tests run in the sanity check, versus the full suite's 200 tests?

A. 20 tests (10% of the full 200)
B. 200 tests (full suite)
C. 2 tests
D. 10 tests

<details><summary>Answer</summary>

**A.** `2 × 10 = 20` — `20/200 = 10%` of the full suite.

</details>

**21.** Without TDD, a feature costs 3 h coding + 2 h separate testing + 1 h post-release bug-fixing `= 6 h` total. With TDD, the same feature costs 4.5 h (tests+code interleaved) + 0.25 h bug-fixing `= 4.75 h` total. How much time does TDD save?

A. 1.25 hours
B. 0.5 hours
C. 0 hours (equal)
D. TDD is slower

<details><summary>Answer</summary>

**A — 1.25 hours.** `6 − 4.75 = 1.25 h`.

</details>

---

## Module 5: Code Coverage and Code Quality

**22.** A function has 50 executable statements; tests execute 42 of them. What is the statement coverage?

A. 84%
B. 42%
C. 50%
D. 8%

<details><summary>Answer</summary>

**A — 84%.** `42/50 = 0.84`.

</details>

**23.** A function has 20 decision branches; tests exercise 16 of them. What is the branch coverage?

A. 80%
B. 16%
C. 20%
D. 4%

<details><summary>Answer</summary>

**A — 80%.** `16/20 = 0.80`.

</details>

**24.** A function `return a/b;` has exactly 1 executable statement. A test with `a=10, b=2` achieves what statement coverage, and does it catch the `b=0` division-by-zero bug?

A. 100% coverage; the bug is NOT caught
B. 50% coverage; the bug is caught
C. 100% coverage; the bug is caught
D. 0% coverage; the bug is NOT caught

<details><summary>Answer</summary>

**A.** The single statement runs, so coverage is 100% — but coverage only tracks which *lines* executed, not which *values* were tried. `b=0` was never tested, so the division-by-zero bug survives completely undetected despite "full" coverage — the canonical answer to "why 100% coverage doesn't mean no bugs."

</details>

**25.** A function has 2 independent if-statements (4 individual branches total), but their combinations create `2×2=4` distinct execution paths. Minimal branch coverage needs as few as 2 well-chosen tests (e.g. `(T,T)` and `(F,F)`) to hit all 4 branches; full path coverage needs all 4 combinations tested. How many more test cases does full path coverage need versus minimal branch coverage?

A. 2 more (path=4 total; branch=2 total)
B. 0 more (same)
C. 4 more
D. 8 more

<details><summary>Answer</summary>

**A.** Path coverage needs `4` tests; minimal branch coverage needs just `2`. Difference `= 4 − 2 = 2`.

</details>

**26.** A module has 5,000 lines of code and 23 defects found in testing. What is its defect density (defects per KLOC)?

A. 4.6 defects/KLOC
B. 23 defects/KLOC
C. 0.0046 defects/KLOC
D. 230 defects/KLOC

<details><summary>Answer</summary>

**A — 4.6/KLOC.** `23 / (5,000/1,000) = 23/5 = 4.6`.

</details>

**27.** Module A: 10,000 LOC, 15 defects (1.5/KLOC). Module B: 2,000 LOC, 8 defects (4/KLOC). Which module has the *worse* defect density, despite fewer absolute defects?

A. Module B (4 vs. 1.5 defects/KLOC — worse despite fewer absolute defects)
B. Module A (more absolute defects)
C. They are equal
D. Cannot be compared

<details><summary>Answer</summary>

**A.** `8/2 = 4` defects/KLOC for B versus `15/10 = 1.5` for A — B is proportionally buggier despite having fewer total bugs, exactly why defect *density* (not raw count) is the meaningful comparison metric.

</details>

**28.** Improving coverage from 70%→80% took 20 hours (2 hrs/point). Improving from 90%→95% took 35 hours (7 hrs/point). How much more expensive is each percentage point at the higher coverage range?

A. 3.5× more expensive
B. Equally expensive
C. 2× cheaper
D. 7× more expensive

<details><summary>Answer</summary>

**A — 3.5×.** `7 / 2 = 3.5` — a concrete illustration of diminishing returns as coverage approaches 100% (the remaining uncovered code is typically hard-to-reach edge cases).

</details>

**29.** A mutation-testing tool introduces 50 code mutants; the existing test suite catches (kills) 41 of them. What is the mutation score?

A. 82%
B. 41%
C. 50%
D. 18%

<details><summary>Answer</summary>

**A — 82%.** `41/50 = 0.82`. (Mutation score measures test-suite *effectiveness* — distinct from, and often more revealing than, plain code coverage.)

</details>

---

## Module 6: Defect Management and Test Automation in CI/CD

**30.** A defect spends 2 h in New, 4 h in Assigned, 6 h in In-Progress (actual fix), 1 h in Ready-For-Test, 3 h in Testing before Closed. What is the total lifecycle time, and what % was actual fix work?

A. 16 hours total; 37.5% was actual fix work
B. 16 hours total; 100% was fix work
C. 6 hours total; 100% fix work
D. 16 hours total; 6% fix work

<details><summary>Answer</summary>

**A.** Total `= 2+4+6+1+3 = 16 h`. Fix-work fraction `= 6/16 = 37.5%` — the rest is waiting/handoff overhead.

</details>

**31.** Automating a test costs 8 hours up-front + 0.02 hours/re-run; it runs 50 times over the project. Running it manually each time costs 0.5 hours/run. What is the total cost of each approach, and the savings from automating?

A. Automated=9 h; manual=25 h; savings=16 h
B. Automated=8 h; manual=25 h; savings=17 h
C. Equal cost
D. Automation is more expensive

<details><summary>Answer</summary>

**A.** Automated `= 8 + (50×0.02) = 8+1 = 9 h`. Manual `= 50×0.5 = 25 h`. Savings `= 25−9 = 16 h`.

</details>

**32.** Using the same cost structure (automation: 8 h setup + 0.02 h/run; manual: 0.5 h/run), at what run count does automation become cheaper than manual?

A. 17 runs
B. 8 runs
C. 25 runs
D. 50 runs

<details><summary>Answer</summary>

**A — 17 runs.** Solve `8+0.02N < 0.5N → 8 < 0.48N → N > 16.67`, so automation pays off starting at the 17th run (at N=16: automated=`8+0.32=8.32` vs. manual=`8.0` — manual still cheaper; at N=17: automated=`8.34` vs. manual=`8.5` — automation wins).

</details>

**33.** A CI pipeline has a 10-minute total budget; the build stage takes 3 min. Unit tests take 30 sec and integration tests take 4 min. How much time remains for any additional stages (e.g., linting, security scan)?

A. 2.5 min
B. 3 min
C. 7 min
D. 0.5 min

<details><summary>Answer</summary>

**A — 2.5 min.** `10 − 3 − 0.5 − 4 = 2.5 min`.

</details>

**34.** 10% of a team's 20 daily CI runs trigger a flaky-test retry cascade, each needing 2 extra full-suite reruns at 15 min each. How much extra daily CI time is wasted on these retries?

A. 1 hour/day wasted
B. 2 hours/day
C. 30 min/day
D. 3 hours/day

<details><summary>Answer</summary>

**A — 1 hour/day.** Affected runs `= 20 × 0.10 = 2`. Extra time `= 2 runs × 2 reruns × 15 min = 60 min = 1 hour`.

</details>

---

## Module 7: Non-Functional Testing

**35.** A load test simulates 500 concurrent users, each sending 2 requests/sec. What total load (RPS) must the system handle?

A. 1,000 RPS
B. 500 RPS
C. 250 RPS
D. 2 RPS

<details><summary>Answer</summary>

**A — 1,000 RPS.** `500 × 2 = 1,000`.

</details>

**36.** A load test's p95 latency is 800 ms (95% of requests complete within it). Out of 1,000 requests, how many took *longer* than 800 ms?

A. 50
B. 950
C. 5
D. 100

<details><summary>Answer</summary>

**A — 50.** `5% × 1,000 = 50`.

</details>

**37.** A stress test increases load by 100 RPS every 5 minutes, starting at 200 RPS. The system fails during the 7th step. What RPS level caused the failure, and how much time had elapsed at the *start* of that step?

A. 800 RPS; 30 minutes elapsed (6 completed steps)
B. 700 RPS; 30 minutes
C. 900 RPS; 40 minutes
D. 200 RPS; 5 minutes

<details><summary>Answer</summary>

**A.** Step 7's level `= 200 + 100×(7−1) = 200+600 = 800` RPS. 6 full steps (5 min each) complete before step 7 begins: `6×5 = 30 min` elapsed at that point.

</details>

**38.** A security scanner flags 200 potential vulnerabilities; manual review confirms only 35 are actually exploitable. What is the scanner's false-positive rate?

A. 82.5%
B. 17.5%
C. 35%
D. 65%

<details><summary>Answer</summary>

**A — 82.5%.** `(200−35)/200 = 165/200 = 0.825`.

</details>

**39.** A system handles 2,000 RPS at 70% CPU utilization. Using linear extrapolation, at what RPS would the system reach 100% utilization (its theoretical max)?

A. ≈2,857 RPS
B. 2,000 RPS
C. 2,800 RPS
D. 3,500 RPS

<details><summary>Answer</summary>

**A — ≈2,857.** `2,000 / 0.7 ≈ 2,857`.

</details>

**40.** A spike to 5× normal traffic degrades service for 90 seconds while auto-scaling provisions capacity. This happens 3 times/day on average. What is the total daily degraded-service time?

A. 4.5 min/day
B. 90 sec/day
C. 270 min/day
D. 3 min/day

<details><summary>Answer</summary>

**A — 4.5 min.** `3 × 90 sec = 270 sec = 4.5 min`.

</details>

**41.** A security test plan covers 7 of the 10 OWASP Top 10 categories with dedicated test cases. What percentage coverage is this, and how many categories remain untested?

A. 70% covered; 3 uncovered
B. 30% covered; 7 uncovered
C. 70% covered; 7 uncovered
D. 100% covered; 0 uncovered

<details><summary>Answer</summary>

**A.** `7/10 = 70%`; `10−7 = 3` remain uncovered.

</details>

---

## Module 8: SRE Fundamentals and the Four Golden Signals

**42.** A service's p99 latency is 500 ms. Out of 1 million daily requests, approximately how many experience latency at or above the p99 threshold?

A. 10,000
B. 1,000
C. 100,000
D. 500,000

<details><summary>Answer</summary>

**A — 10,000.** By definition, 1% of requests fall at/above p99: `1% × 1,000,000 = 10,000`.

</details>

**43.** Traffic (QPS) grows from 5,000 to 8,000 over 6 months, assumed linear. What is the average monthly growth rate?

A. 500 QPS/month
B. 3,000 QPS/month
C. 1,000 QPS/month
D. 8,000 QPS/month

<details><summary>Answer</summary>

**A — 500 QPS/month.** `(8,000−5,000)/6 = 500`.

</details>

**44.** Out of 1,000,000 daily requests, 2,500 return HTTP 5xx errors. What is the error rate, and how does it compare to a 0.1% SLO threshold?

A. 0.25% — exceeds the 0.1% threshold by 2.5×
B. 0.025% — under threshold
C. 2.5% — 25× over
D. 0.1% — exactly at threshold

<details><summary>Answer</summary>

**A.** `2,500/1,000,000 = 0.25%`, which is `0.25/0.1 = 2.5×` the 0.1% SLO threshold.

</details>

**45.** A service runs at 85% CPU utilization at peak, with a saturation alert threshold at 90%. How much headroom remains (percentage points), and roughly what % traffic increase (assuming linear CPU scaling) would trigger the alert?

A. 5 points headroom; ≈5.9% traffic increase triggers it
B. 10 points; 10%
C. 5 points; 15%
D. 15 points; 5%

<details><summary>Answer</summary>

**A.** Headroom `= 90−85 = 5` points. Traffic increase to reach 90%: `90/85 − 1 ≈ 0.0588 ≈ 5.9%`.

</details>

**46.** During an incident, p99 latency jumps 4× while saturation rises from 80% to 98%, against a 95% capacity limit. Is the service saturation-bound, and by how much did it exceed the limit?

A. Yes — exceeded the 95% limit by 3 percentage points
B. No — still under the limit
C. Yes — exceeded by 18 points
D. Cannot be determined

<details><summary>Answer</summary>

**A.** `98% − 95% = 3` percentage points over the capacity limit — a clear saturation-bound incident.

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

**A.** `99.95% − 99.9% = 0.05` percentage points of margin.

</details>

**48.** An SLA guarantees ≥99.5% availability over a 30-day month (43,200 min), with penalties below that. Actual availability was 99.3%. Is this an SLA breach, and by how many minutes of excess downtime?

A. Yes — ≈86.4 minutes of excess downtime
B. No — within SLA
C. Yes — ≈216 minutes excess
D. Yes — ≈302 minutes excess

<details><summary>Answer</summary>

**A.** Allowed downtime at 99.5%: `43,200 × 0.005 = 216 min`. Actual downtime at 99.3%: `43,200 × 0.007 = 302.4 min`. Excess `= 302.4 − 216 = 86.4 min`.

</details>

**49.** An SLO of 99.9% availability over a 30-day month (43,200 min) — what is the total error budget (allowed unavailability) in minutes?

A. 43.2 min
B. 4.32 min
C. 432 min
D. 4,320 min

<details><summary>Answer</summary>

**A — 43.2 min.** `43,200 × (1 − 0.999) = 43,200 × 0.001 = 43.2`.

</details>

**50.** Using the 43.2-minute budget from MCQ 49, an incident on the 10th of the month consumed 28 minutes. How much budget remains for the rest of the month?

A. 15.2 min
B. 28 min
C. 43.2 min
D. 71.2 min

<details><summary>Answer</summary>

**A — 15.2 min.** `43.2 − 28 = 15.2`.

</details>

**51.** Using the same 43.2-minute monthly budget, if incidents consume budget at a constant rate of 2 minutes/day, how many days until the budget is fully exhausted?

A. 21.6 days
B. 30 days
C. 43.2 days
D. 15 days

<details><summary>Answer</summary>

**A — 21.6 days.** `43.2 / 2 = 21.6`.

</details>

**52.** A team's policy freezes new feature releases once >75% of the error budget is consumed. Using the 43.2-minute budget, at what consumed-minutes threshold does the freeze trigger?

A. 32.4 min
B. 10.8 min
C. 21.6 min
D. 43.2 min

<details><summary>Answer</summary>

**A — 32.4 min.** `43.2 × 0.75 = 32.4`.

</details>

**53.** A "three nines" SLO (99.9%) gives a 43.2 min/month budget (MCQ 49). A "four nines" SLO (99.99%) gives `43,200 × (1−0.9999) = 4.32` min/month. What is the budget reduction factor moving from three nines to four nines?

A. 10× smaller budget
B. 10× larger
C. Equal
D. 100× smaller

<details><summary>Answer</summary>

**A — 10×.** `43.2 / 4.32 = 10` — each additional "nine" of reliability target shrinks the error budget by roughly an order of magnitude.

</details>

**54.** A user-facing 99.9% SLO depends on 3 backend services in series, each independently at 99.97%. What is the combined theoretical availability of the chain, and does it meet the 99.9% target?

A. ≈99.91% — just meets the 99.9% target, with a slim margin
B. ≈99.97% — comfortably exceeds it
C. ≈99.7% — fails to meet it
D. ≈100% — perfect

<details><summary>Answer</summary>

**A.** `0.9997³ ≈ 0.99910` (`0.9997×0.9997=0.99940009`, `×0.9997≈0.999100`) `= 99.91%` — barely clears the 99.9% bar, illustrating how availability compounds (multiplicatively degrades) across a serial dependency chain.

</details>

**55.** A latency SLO states "95% of requests must complete under 300 ms" over a 30-day window with 10 million total requests. How many requests are *allowed* to exceed 300 ms while still meeting this SLO?

A. 500,000
B. 50,000
C. 9,500,000
D. 100,000

<details><summary>Answer</summary>

**A — 500,000.** `10,000,000 × 0.05 = 500,000`.

</details>

**56.** A 43.2-minute budget is exhausted via 3 incidents averaging 14.4 min each (`3×14.4=43.2`) in one month, versus 6 incidents averaging 7.2 min each (`6×7.2=43.2`) in another. Is the budget consumption the same in both scenarios, despite the different incident counts?

A. Yes — identical 43.2 min consumed regardless of incident count
B. No — 6 incidents consume more
C. No — 3 incidents consume more
D. Cannot be compared

<details><summary>Answer</summary>

**A.** Error budgets track *total downtime*, not incident count — both scenarios exhaust the identical 43.2-minute budget.

</details>

---

## Module 10: Toil, On-Call, and Incident Management

**57.** An SRE spends 4 hours of an 8-hour workday on repetitive, manual, automatable work (toil). What percentage of their day is toil, relative to Google's commonly-cited "keep toil below 50%" guideline?

A. 50% — exactly at the guideline threshold
B. 25% — well under
C. 75% — clearly over
D. 100%

<details><summary>Answer</summary>

**A — 50%.** `4/8 = 50%` — right at the commonly-cited ceiling, not comfortably under it.

</details>

**58.** A service had 5 incidents in a quarter, resolved in 30, 45, 20, 90, and 15 minutes. What is the Mean Time To Resolve (MTTR)?

A. 40 min
B. 50 min
C. 30 min
D. 45 min

<details><summary>Answer</summary>

**A — 40 min.** `(30+45+20+90+15)/5 = 200/5 = 40`.

</details>

**59.** A service ran for 2,160 hours (90 days) and experienced 6 evenly-spaced failures. What is the Mean Time Between Failures (MTBF)?

A. 360 hours
B. 2,160 hours
C. 6 hours
D. 180 hours

<details><summary>Answer</summary>

**A — 360 hours.** `2,160 / 6 = 360`.

</details>

**60.** A Sev-1 incident needs acknowledgment within 5 min; if the primary on-call misses it, it escalates to secondary after 5 more min (10 min total), then to the engineering manager after another 10 min (20 min total). If the full escalation chain is needed, how much time elapses before the manager is engaged?

A. 20 min
B. 10 min
C. 5 min
D. 15 min

<details><summary>Answer</summary>

**A — 20 min.** `5 + 5 + 10 = 20`.

</details>

**61.** A team logs 40 incidents in a quarter: 5 Sev-1, 15 Sev-2, 20 Sev-3. What percentage are Sev-1 or Sev-2 combined ("significant")?

A. 50%
B. 12.5%
C. 37.5%
D. 62.5%

<details><summary>Answer</summary>

**A — 50%.** `(5+15)/40 = 20/40 = 0.5`.

</details>

**62.** 6 engineers share on-call duty equally across 52 weeks/year. How many weeks of on-call duty does each engineer serve per year on average?

A. ≈8.67 weeks
B. ≈6 weeks
C. ≈12 weeks
D. ≈4.33 weeks

<details><summary>Answer</summary>

**A — ≈8.67 weeks.** `52 / 6 ≈ 8.67`.

</details>

**63.** An on-call engineer receives 45 pages over a 168-hour (1-week) shift. Assuming roughly even spacing, what is the average time between pages?

A. ≈3.73 hours (≈224 min)
B. ≈1 hour
C. ≈7 hours
D. ≈24 hours

<details><summary>Answer</summary>

**A.** `168 / 45 ≈ 3.73` hours `≈ 224` minutes.

</details>

**64.** A postmortem generates 12 action items; 8 months later, 9 are completed. What is the completion rate?

A. 75% completed — reasonable progress, though incomplete
B. 100% completed
C. 25% completed — poor follow-through
D. 50% completed

<details><summary>Answer</summary>

**A — 75%.** `9/12 = 0.75`.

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

**A — 13,000 RPS.** `10,000 × 1.3 = 13,000`.

</details>

**66.** Traffic is expected to grow 20% over the next year. Combined with the 30% headroom target (MCQ 65) applied to that *future* peak, what total capacity is needed a year from now?

A. 15,600 RPS
B. 13,000 RPS
C. 12,000 RPS
D. 12,600 RPS

<details><summary>Answer</summary>

**A — 15,600 RPS.** Future peak `= 10,000 × 1.2 = 12,000`. With headroom: `12,000 × 1.3 = 15,600`.

</details>

**67.** A chaos experiment targets 5% of production traffic on a fleet of 200 instances. How many instances are expected to be involved in its blast radius?

A. 10 instances
B. 5 instances
C. 20 instances
D. 100 instances

<details><summary>Answer</summary>

**A — 10.** `200 × 0.05 = 10`.

</details>

**68.** A load test needs to sustain target load for at least 3× the average connection/cache TTL (90 seconds) to produce stable, trustworthy results. What is the minimum recommended load-test duration?

A. 4.5 min
B. 90 sec
C. 270 min
D. 9 min

<details><summary>Answer</summary>

**A — 4.5 min.** `90 × 3 = 270 sec = 4.5 min`.

</details>

**69.** Provisioning for 10,000 RPS (no headroom) costs $5,000/month but has a 5% monthly chance of a $50,000-loss outage. Provisioning with 30% headroom (13,000 RPS) costs $6,500/month and (assumed) fully prevents that outage. Which option is cheaper on average?

A. No-headroom's expected cost ($7,500/month) exceeds headroom's guaranteed $6,500 — headroom is cheaper on average
B. No-headroom ($5,000) is cheaper
C. Both are equal
D. Headroom costs $10,000, making it more expensive

<details><summary>Answer</summary>

**A.** No-headroom expected cost `= 5,000 + (0.05×50,000) = 5,000+2,500 = $7,500`. This exceeds the headroom option's flat `$6,500` — paying for headroom is the cheaper choice in expectation.

</details>

**70.** A runbook has 8 sequential steps at 90 sec each (`=12 min` total). Automating the 4 simplest steps cuts their time to 10 sec each. What is the new total execution time?

A. ≈6.67 min
B. 12 min (no change)
C. 6 min
D. 1 min

<details><summary>Answer</summary>

**A — ≈6.67 min.** `4×10 + 4×90 = 40+360 = 400 sec ≈ 6.67 min` (down from the original `8×90=720 sec = 12 min`).

</details>

---

## Module 12: Progressive Delivery and the Reliability-Velocity Trade-off

**71.** A canary deployment starts at 5% traffic, doubling every 30 minutes if no errors are detected (5%→10%→20%→40%→80%→100%, capped). How many 30-minute intervals does it take to reach 100% traffic?

A. 6 intervals (≈3 hours)
B. 5 intervals (≈2.5 hours)
C. 1 interval (≈1 hour)
D. 10 intervals (≈5 hours)

<details><summary>Answer</summary>

**A.** `5→10→20→40→80` is 5 doublings, and the 6th step caps at 100% (since the literal doubling would be 160%). `6 × 30 min = 180 min = 3 hours`.

</details>

**72.** If a critical bug is caught at the canary stage (5% traffic) and causes 100% failure *within* that slice before rollback, what percentage of *total* production traffic was impacted?

A. 5% of total traffic (limited blast radius)
B. 100%
C. 50%
D. 10%

<details><summary>Answer</summary>

**A — 5%.** Only the canary slice (5% of total traffic) was ever exposed to the bug, versus the 100% that a big-bang rollout would have exposed.

</details>

**73.** A big-bang (100%-at-once) rollout of a buggy release affects all 1,000,000 requests in a 15-minute detection window before rollback. A canary approach catches the same bug at the 5% stage within the same 15-minute window. How many requests are affected in each scenario, and what's the reduction factor?

A. Big-bang=1,000,000 affected; canary=50,000 affected; 20× fewer with canary
B. Both equal
C. Canary affects more
D. Big-bang=50,000; canary=1,000,000

<details><summary>Answer</summary>

**A.** Big-bang: `1,000,000 × 100% = 1,000,000`. Canary: `1,000,000 × 5% = 50,000`. Reduction `= 1,000,000/50,000 = 20×`.

</details>

**74.** A canary failure affects 5% of traffic at 100% error rate for 15 minutes. Weighting by the fraction of traffic actually impacted, this consumes how much "effective" global-downtime-equivalent against the error budget, versus a big-bang failure affecting 100% of traffic for the same 15 minutes?

A. Canary≈0.75 min-equivalent vs. big-bang=15 min-equivalent — 20× less budget consumed
B. Both consume 15 min each
C. Canary consumes more
D. Neither consumes any budget

<details><summary>Answer</summary>

**A.** Canary's weighted impact `= 5% × 15 min = 0.75` min-equivalent. Big-bang's `= 100% × 15 min = 15` min-equivalent. Ratio `= 15/0.75 = 20×` less error budget consumed by catching the bug at the canary stage.

</details>

**75.** A team targets weekly releases (52/year) but freezes releases during any month the error budget is exhausted. In a year where 3 months (≈4.33 weeks each ≈13 weeks total) were frozen, how many weekly releases actually happened?

A. ≈39 releases (13 weeks skipped out of 52)
B. 52 releases (none skipped)
C. ≈9 releases
D. ≈26 releases

<details><summary>Answer</summary>

**A.** Frozen weeks `≈ 3 × 4.33 ≈ 13`. Active weeks `= 52 − 13 = 39`, each yielding roughly 1 release `≈ 39` releases — a direct, quantified illustration of how error-budget policy gates release velocity.

</details>
