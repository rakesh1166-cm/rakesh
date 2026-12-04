# TOPIC: SOFTWARE TESTING AND SITE RELIABILITY ENGINEERING (SRE) - FREQUENTLY ASKED INTERVIEW QUESTIONS

How each answer is written: Definition -> 1 to 3 simple lines (the line you can say directly in interview) Example    -> a real-life example that connects to the definition Then a table / diagram / code wherever the question needs it.

## SECTION A: SOFTWARE TESTING

### Q1. What is software testing, and why does it matter? Explain verification vs validation.

#### Software testing

**Definition:** The process of executing a program (or inspecting it) to find defects and check that it behaves as expected, before users find the problems themselves.
**Example:** Testing a food-delivery app's payment flow with a wrong card number BEFORE release, instead of a real customer losing money in production.

#### Verification vs Validation

**Verification:** "Are we building the product RIGHT?" - checking that the product matches its specification/design, usually without running the code (reviews, walkthroughs, static analysis).
**Validation:** "Are we building the RIGHT product?" - checking that the product actually satisfies the user's real need, usually by running/using it (actual testing, UAT).
**Example:** Verification = reviewing a login page's design doc to confirm it matches requirements. Validation = a real user trying to log in and confirming it actually solves their problem.

Interview one-liner: "Verification checks that we built the product
according to spec; validation checks that the spec itself was the right
thing to build - testing covers mostly validation, but both matter."

### Q2. Explain the levels of testing - unit, integration, system, and acceptance testing - with an example of each.

#### Unit testing

**Definition:** Testing the smallest piece of code (a function/method) in isolation from everything else.
**Example:** Testing a calculate_discount(price, percent) function with a few known inputs and expected outputs.

#### Integration testing

**Definition:** Testing how two or more units/modules work TOGETHER.
**Example:** Testing that the Order service correctly calls the Payment service and gets a valid response.

#### System testing

**Definition:** Testing the COMPLETE, integrated application as a whole, against the overall requirements.
**Example:** Testing the entire checkout flow - browse, add to cart, pay, get confirmation - end to end on the full app.

#### Acceptance testing (UAT)

**Definition:** Testing done by/for the CUSTOMER or business to confirm the system meets their real business need before go-live.
**Example:** The client's business team tries the new billing system for a week and signs off that it's ready.

```text
   Table:
   Level        | Tests what                  | Done by           | Example tool
   -------------+-------------------------------+--------------------+------------------
   Unit         | One function/class            | Developer          | pytest, JUnit
   Integration  | Modules/services together      | Developer/QA       | pytest, Postman
   System       | Whole application              | QA team            | Selenium, Cypress
   Acceptance   | Business requirement fit       | Client/business    | Manual UAT, BDD
                |                                 | user                | (Cucumber)
```

Interview one-liner: "Each level answers a different question - does
this function work (unit), do these modules talk correctly
(integration), does the whole app work (system), and does it actually
solve the business's problem (acceptance)."

### Q3. Explain the testing pyramid. Why does it have more unit tests than end-to-end tests?

#### Testing pyramid

**Definition:** A guideline for how many tests to write at each level - MANY fast unit tests at the bottom, FEWER integration tests in the middle, and the FEWEST slow end-to-end (E2E) tests at the top.

```text
   Diagram:
                /\
               /E2E\        <- few, slow, brittle, expensive to maintain
              /------\
             /Integra-\     <- some, medium speed
            /  tion    \
           /------------\
          /   Unit Tests  \  <- many, fast, cheap, pinpoint failures
         /------------------\
```

```text
   Why this shape (frequently asked):
   Reason                         | Unit tests            | E2E tests
   --------------------------------+-------------------------+---------------------------
   Speed                           | Milliseconds            | Seconds to minutes
   Cost to write/maintain          | Low                      | High (UI changes break them)
   Flakiness (false failures)      | Rare                     | Common (timing, network, UI)
   Pinpoints the exact bug         | Yes (one function)       | No (fails somewhere in a
                                   |                          | long user journey)
   Feedback speed in CI            | Instant                  | Slow (bottlenecks the pipeline)
```

**Example:** A team running 2,000 unit tests in 30 seconds on every commit,
but only 20 E2E tests (login, checkout, search) that run once before
release because each takes minutes and a flaky one blocks the whole team.

Interview one-liner: "We write many unit tests because they're fast,
cheap, and pinpoint the exact failure; we deliberately keep E2E tests
few because they're slow and brittle - the pyramid shape keeps CI fast
while still covering real user journeys at the top."

### Q4. Compare black-box, white-box, and grey-box testing.

#### Black-box testing

**Definition:** Testing without knowledge of the internal code - only inputs and expected outputs matter.
**Example:** Testing a login form by trying valid/invalid credentials, with no idea how the backend is coded.

#### White-box testing

**Definition:** Testing WITH knowledge of the internal code structure - the tester picks inputs to exercise specific lines/branches.
**Example:** A developer writing a unit test that specifically targets the "else" branch of a discount-calculation function.

#### Grey-box testing

**Definition:** A mix - the tester has PARTIAL knowledge of internals (e.g. database schema, API contracts) but tests mostly from the outside.
**Example:** A tester who knows the API's database structure crafts inputs likely to trigger a specific SQL edge case, but tests through the UI/API, not the code.

```text
   Table:
   Aspect          | Black-box          | White-box            | Grey-box
   -----------------+---------------------+-----------------------+---------------------
   Code knowledge   | None                | Full                  | Partial
   Done by          | QA/testers          | Developers             | QA with some dev insight
   Focus            | Functionality       | Logic/structure/paths | Both
   Example technique| Equivalence         | Branch/path coverage  | API + schema-aware
                    | partitioning, BVA   |                        | testing
```

Interview one-liner: "Black-box tests behaviour from the outside,
white-box tests internal logic paths with full code knowledge, and
grey-box sits in between - using some internal knowledge while still
testing mostly through the external interface."

### Q5. Explain equivalence partitioning and boundary value analysis. Work through an example for an age-validation field that accepts 18-60.

#### Equivalence partitioning (EP)

**Definition:** Dividing input data into groups ("partitions") that should behave the SAME way, then testing just ONE representative value from each group instead of every possible value.
**Example:** For an age field accepting 18-60, instead of testing all 43 valid ages, test one valid value and one from each invalid group.

#### Boundary value analysis (BVA)

**Definition:** Most bugs happen AT the edges of a range (off-by-one errors), so test the boundary values and the values just outside them, not just the middle.

Worked example - age field, valid range 18 to 60 (inclusive):

Partitions:
```text
   Partition            | Range        | Representative test value
   -----------------------+--------------+------------------------------
   Invalid - too low      | age < 18     | 10
   Valid                  | 18 <= age <= 60 | 35
   Invalid - too high     | age > 60     | 70
```

Boundary values to test (BVA) - the edges and one step outside each edge:
```text
   Test value | Expected result | Why it's tested
   -----------+------------------+----------------------------------------
   17         | Rejected         | Just below the lower boundary
   18         | Accepted         | Exactly the lower boundary
   19         | Accepted         | Just above the lower boundary
   59         | Accepted         | Just below the upper boundary
   60         | Accepted         | Exactly the upper boundary
   61         | Rejected         | Just above the upper boundary
```

Why this combination matters: EP keeps the total number of test cases
small and manageable (3 partitions instead of 43+ values); BVA then adds
the handful of values most likely to expose an off-by-one bug (e.g. code
that wrongly uses "age < 18" validation so 18 itself gets rejected).

Interview one-liner: "Equivalence partitioning keeps the test suite small
by picking one value per behaviourally-equal group, and boundary value
analysis adds the edge values on top, because off-by-one bugs live at
boundaries, not in the middle of a valid range."

### Q6. Differentiate smoke testing, sanity testing, and regression testing.

#### Smoke testing

**Definition:** A quick, shallow check that the CRITICAL features work at all, right after a new build - "is this build even worth testing further?"
**Example:** After deploying a new build, check that the app launches, login works, and the homepage loads - nothing deep.

#### Sanity testing

**Definition:** A quick, focused check that a SPECIFIC bug fix or small change works correctly and didn't obviously break the related area - narrower than smoke testing.
**Example:** After fixing a "forgot password" bug, just test the forgot- password flow and the pages right around it.

#### Regression testing

**Definition:** Re-running EXISTING tests after a code change to make sure nothing that used to work has broken.
**Example:** After adding a new discount feature, re-run the full checkout test suite to confirm the existing payment flow still works.

```text
   Table:
   Aspect     | Smoke               | Sanity                  | Regression
   -----------+----------------------+---------------------------+---------------------------
   Depth      | Shallow, broad        | Shallow, narrow           | Deep, broad
   When       | After every new build | After a small fix/change | After any code change
   Scope      | Whole app, critical   | Just the changed area     | Whole app or affected
              | paths only             |                           | modules
   Scripted?  | Can be                | Usually unscripted/manual | Usually automated
```

Interview one-liner: "Smoke testing asks 'is this build stable enough to
test at all', sanity testing asks 'did THIS specific fix work without
obviously breaking its neighbours', and regression testing asks 'did
this change break anything that used to work' - they get progressively
deeper and broader."

### Q7. Explain Test-Driven Development (TDD) - the red-green-refactor cycle - with a small code example.

#### TDD

**Definition:** Writing the TEST for a piece of behaviour BEFORE writing the code that implements it, then writing just enough code to pass the test, then cleaning it up.
**Example:** Before writing a discount function, first write a test that asserts calculate_discount(100, 10) == 90, watch it fail, then write the function to make it pass.

The cycle: RED    -> write a failing test (the behaviour doesn't exist yet) GREEN  -> write the MINIMUM code to make the test pass REFACTOR -> clean up the code (and/or the test) while keeping it green

# RED - write the failing test first
def test_calculate_discount(): assert calculate_discount(100, 10) == 90

def calculate_discount(price, percent): pass                       # not implemented yet -> test fails (RED)

# GREEN - minimum code to pass
def calculate_discount(price, percent): return price - (price * percent / 100)   # test now passes (GREEN)

# REFACTOR - clean up, add validation, keep tests green
def calculate_discount(price: float, percent: float) -> float: if not 0 <= percent <= 100: raise ValueError("percent must be between 0 and 100") return price * (1 - percent / 100)

Why it helps: forces you to think about the API and expected behaviour
before implementation, and leaves a regression-test suite as a natural
by-product of development.

Interview one-liner: "TDD means red (write a failing test), green (write
just enough code to pass it), refactor (clean up while staying green) -
it forces a testable design and gives you a regression suite for free as
you build."

### Q8. Explain mocking, stubbing, and fakes in unit testing, with a short code example.

#### Why we need test doubles at all

**Definition:** A "test double" replaces a real dependency (database, payment API, email service) in a unit test, so the test is fast, reliable, and doesn't actually call external systems.
**Example:** Testing an order-confirmation function without actually sending a real email every time the test runs.

#### Stub

**Definition:** A fake object that returns CANNED, pre-programmed answers - it doesn't care how it was called, just what to return.
**Example:** A stub payment gateway that always returns "success", regardless of input, just to let the rest of the flow run.

#### Mock

**Definition:** A fake object that also VERIFIES it was called correctly - how many times, with what arguments.
**Example:** A mock email service that asserts send_email() was called exactly once, with the correct recipient address.

#### Fake

**Definition:** A lightweight, WORKING implementation that behaves like the real thing but is simpler (e.g. an in-memory database instead of a real one).
**Example:** An in-memory dictionary-based "fake" user repository instead of connecting to a real PostgreSQL database.

```text
   Table:
   Type   | Returns canned data | Verifies calls | Has real logic   | Example
   -------+-----------------------+-----------------+-------------------+---------------------------
   Stub   | Yes                   | No              | No                | Fixed "success" response
   Mock   | Yes                   | Yes             | No                | Verifies send_email() called once
   Fake   | No (computes it)      | No              | Yes (simplified) | In-memory DB instead of real DB
```

# Python example using unittest.mock
from unittest.mock import Mock

def notify_user(email_service, user_email): email_service.send(user_email, "Order confirmed") return True

def test_notify_user_sends_email(): mock_email_service = Mock()                      # a mock notify_user(mock_email_service, "a@test.com") mock_email_service.send.assert_called_once_with(  # verifies the call "a@test.com", "Order confirmed" )

Interview one-liner: "A stub just returns canned data, a mock also
verifies HOW it was called, and a fake is a simplified but genuinely
working substitute like an in-memory database - all three exist to keep
unit tests fast and independent of real external systems."

### Q9. Explain code coverage (statement, branch, path coverage). What are its limitations - why doesn't 100% coverage mean no bugs?

#### Code coverage

**Definition:** A metric showing what PERCENTAGE of the source code is actually executed when the test suite runs.

**Statement coverage:** % of individual lines/statements executed at least once.
**Branch coverage:** % of true/false branches (if/else) executed - both outcomes of every decision.
**Path coverage:** % of all possible distinct execution PATHS through the code (combinations of branches) - the strictest and often impractical for complex code.

**Example:** for `if x > 0: a() else: b()` - a test calling it once with
x=5 gives 100% STATEMENT coverage of this snippet (every line ran) but
only 50% BRANCH coverage (the else/b() branch never ran).

#### Why 100% coverage does NOT mean no bugs (frequently asked)

```text
   Reason                                      | Example
   ----------------------------------------------+---------------------------------------
   Coverage only shows code RAN, not that the    | A test calls add(2,2) and just checks
   ASSERTIONS were correct                       | "no exception thrown" - never checks
                                                  | the function actually returned 4
   Doesn't test MISSING code (a requirement      | A validation rule that was never
   that was never implemented at all)            | coded has nothing to "cover"
   Doesn't catch wrong VALUES/logic in a line     | A line "return a + b" covered 100%,
   that still executes without crashing          | but the requirement needed "a * b"
   Doesn't cover unusual input COMBINATIONS       | Coverage counts lines, not every
   (that's path coverage's job, rarely 100%)      | combination of inputs that reach them
   Doesn't test integration between components    | Each unit may be 100% covered yet
                                                  | still fail when wired together
```

Interview one-liner: "Coverage tells you what code RAN during tests, not
whether the tests actually checked the right thing - 100% statement
coverage with weak assertions, or a missing requirement that was never
coded at all, can both hide real bugs."

### Q10. Explain the defect (bug) life cycle.

#### Defect life cycle

**Definition:** The standard sequence of states a reported bug moves through, from being found to being resolved and confirmed closed.

Flow:

```text
     New --> Assigned --> In Progress --> Fixed --> Retest
                                                       |
                                     Verified -------- +------- Reopened
                     (if test passes)                  (if test still fails)
                        |
                     Closed
```

States explained:
```text
   State       | Meaning
   -------------+------------------------------------------------------------
   New          | Bug reported by tester/user, not yet looked at
   Assigned     | A developer is assigned to investigate/fix it
   In Progress  | Developer is actively working on the fix
   Fixed        | Developer believes it's fixed, code is merged
   Retest       | QA re-runs the originally failing test case against the fix
   Verified     | Retest passed - the fix actually works
   Reopened     | Retest FAILED - back to "Assigned" for the developer
   Closed       | Verified and confirmed done, no further action needed
   (Other common states: Duplicate, Not a bug/Rejected, Deferred - won't
   fix this release.)
```

**Example:** A tester finds "discount not applied for coupon XY" (New) ->
assigned to a backend developer (Assigned) -> developer finds and fixes
the coupon logic (Fixed) -> QA retests with the same coupon (Retest) ->
it now works (Verified) -> ticket closed (Closed).

Interview one-liner: "A defect moves from New through Assigned, Fixed,
and Retest to Verified/Closed - the key safety step is that retest must
PASS before closing; if it fails, it goes back to Reopened, not straight
to closed."

### Q11. How does test automation fit into a CI/CD pipeline?

#### Test automation

**Definition:** Running test cases automatically via scripts/tools instead of a human clicking through the app every time.
**Example:** A Selenium script that logs in, adds an item to cart, and checks out - run automatically on every code push.

Where tests run in a typical pipeline:

```text
     git push --> Build --> Unit tests (fast, every commit)
                               |
                          (pass) --> Integration tests (every commit/PR)
                               |
                          (pass) --> Deploy to staging --> E2E/UAT tests
                               |                              (slower, maybe
                          (pass)                               nightly or
                               |                               pre-release)
                          Deploy to production
```

Why automation matters for CI/CD (frequently asked): CI/CD means
shipping many times a day - manual testing cannot keep up with that
pace. Automated tests give fast, repeatable, objective pass/fail
feedback on every single commit, which is what makes frequent, safe
deployment possible at all. A failing automated test should BLOCK the
pipeline (fail the build) before the change reaches production.

# Minimal pipeline snippet (GitHub Actions)
name: CI
on: [push]
jobs: test: runs-on: ubuntu-latest steps:
- uses: actions/checkout@v4
- run: pip install -r requirements.txt
- run: pytest --cov=app --cov-fail-under=80   # fails build if # coverage drops # below 80%

Interview one-liner: "Automated tests at each stage - unit and
integration on every commit, E2E before release - give fast, repeatable
feedback and can block a pipeline automatically, which is the only way
to ship safely at CI/CD speed; manual testing alone can't keep that pace."

### Q12. Compare non-functional testing types: performance/load testing, stress testing, and security testing.

#### Performance / load testing

**Definition:** Checking how the system behaves under an EXPECTED amount of concurrent load (normal or peak traffic).
**Example:** Simulating 1,000 concurrent users during a flash sale to check response times stay under 2 seconds.

#### Stress testing

**Definition:** Pushing load BEYOND expected limits to find the breaking point and see HOW the system fails (gracefully or badly).
**Example:** Simulating 50,000 concurrent users (far beyond normal) to see if the system degrades gracefully or crashes entirely.

#### Security testing

**Definition:** Checking the system for vulnerabilities (SQL injection, XSS, broken authentication, exposed secrets) that an attacker could exploit.
**Example:** Trying `' OR '1'='1` in a login field to check for SQL injection, or scanning dependencies for known CVEs.

Table:
```text
   Type         | Goal                                  | Example tool
   --------------+----------------------------------------+---------------------------
   Load testing  | Confirm expected load is handled well  | JMeter, Locust, k6
   Stress testing| Find the breaking point and failure mode| JMeter, Gatling (higher load)
   Security      | Find exploitable vulnerabilities        | OWASP ZAP, Burp Suite,
   testing       |                                          | Snyk/dependency scanners
```

Interview one-liner: "Load testing confirms the system handles EXPECTED
traffic within SLAs, stress testing finds where and how it breaks BEYOND
that, and security testing looks for ways an attacker could exploit it -
all three are non-functional because they're not about 'does the
feature work', but 'does it still work well and safely under pressure
or attack'."

## SECTION B: SITE RELIABILITY ENGINEERING (SRE)

### Q13. What is SRE (Google's definition)? How is it different from traditional Ops and from DevOps?

#### SRE (Site Reliability Engineering)

**Definition:** An engineering discipline (started at Google) that applies SOFTWARE ENGINEERING practices - automation, code review, data-driven decisions - to operations and reliability problems, famously described as "what happens when you ask a software engineer to design an operations function."
**Example:** Instead of manually restarting a crashed service every night, an SRE writes an auto-healing script and a monitor that pages only when auto-healing fails.

```text
   Table:
   Aspect            | Traditional Ops            | DevOps                     | SRE
   -------------------+-----------------------------+------------------------------+------------------------------
   Core idea          | Keep systems running,        | Culture: break down Dev/Ops| A specific IMPLEMENTATION of
                      | mostly manual/reactive       | silos, shared ownership     | DevOps principles, with
                      |                               |                             | concrete practices (SLOs,
                      |                               |                             | error budgets, toil limits)
   How reliability    | Tribal knowledge, manual     | Varies by team              | Measured via SLIs/SLOs, with
   is managed         | runbooks                      |                             | an error budget driving decisions
   Toil                | Often accepted as "the job"  | Reduced via automation     | Explicitly measured and capped
                      |                               |                             | (e.g. < 50% of an SRE's time)
   Relationship to Dev | Separate team, thrown over   | Shared pipeline/ownership  | SREs can push back on
                      | the wall                      |                             | releases if error budget is
                      |                               |                             | exhausted
```

Interview one-liner: "DevOps is the cultural philosophy that Dev and Ops
should work together; SRE is Google's concrete, measurable way of
actually doing that - treating reliability as a software engineering
problem with SLOs, error budgets, and a hard cap on manual toil."

### Q14. Explain SLI, SLO, and SLA - the exact relationship between the three, with a concrete numeric example.

#### SLI (Service Level Indicator)

**Definition:** An actual MEASURED metric of some aspect of the service - the raw number.
**Example:** "99.95% of requests in the last 28 days completed in under 300ms" - this is a measurement, a fact.

#### SLO (Service Level Objective)

**Definition:** An internal TARGET/goal for an SLI that the team commits to meet - "how good do we want/need to be?"
**Example:** "99.9% of requests should complete in under 300ms, measured over a rolling 28 days" - this is a goal, set deliberately a bit stricter than the SLA to leave safety margin.

#### SLA (Service Level Agreement)

**Definition:** An external, often CONTRACTUAL promise to customers, with penalties/credits if missed - usually a looser target than the internal SLO.
**Example:** "We contractually guarantee 99.5% uptime, or you get a service credit" - set looser than the 99.9% SLO so the team has room to miss the SLO occasionally without breaking a paying customer's contract.

```text
   How they relate (concrete example - API latency):
   Term | Value                                          | Who it's for
   -----+--------------------------------------------------+------------------
   SLI  | "99.93% of requests were under 300ms this month"| Internal measurement (the fact)
   SLO  | "Target: >= 99.9% of requests under 300ms"      | Internal goal (the team's target)
   SLA  | "Promise: >= 99.5% of requests under 300ms,     | External/contractual (customer-
        | or customer gets a refund"                       | facing, with consequences)
```

Relationship: SLI is the MEASUREMENT, SLO is the internal TARGET for
that measurement, and SLA is the external PROMISE (built around the
SLO, usually looser) with real business consequences if missed. In the
example above: measured 99.93% (SLI) >= internal target 99.9% (SLO) ->
SLO met -> automatically also keeps the looser 99.5% SLA promise safe.

Interview one-liner: "SLI is what you actually measure, SLO is the
internal target you set for that measurement, and SLA is the external,
usually contractual promise built with some safety margin below the
SLO - miss the SLO and you're at risk, miss the SLA and you may owe the
customer something."

### Q15. Explain error budgets - what they are and how they balance reliability against feature velocity, with a worked numeric example.

#### Error budget

**Definition:** The amount of UNRELIABILITY allowed within an SLO, over a time window - i.e. 100% minus the SLO, turned into a concrete, spendable budget. As long as the budget isn't exhausted, the team is free to take risks (ship fast); once it's spent, the team must prioritize reliability.
**Example:** A video-streaming service with error budget left ships a risky new recommendation algorithm; once the budget runs out from a bad incident, they freeze feature releases and fix stability instead.

Worked example: SLO = 99.9% availability per 30-day month. Error budget = 100% - 99.9% = 0.1% of the month may be "down"/failing. Minutes in 30 days = 30 x 24 x 60 = 43,200 minutes. Allowed downtime (error budget) = 43,200 x 0.001 = 43.2 minutes/month.

Example spend during the month: Incident 1 (database failover): 15 minutes of elevated errors. Incident 2 (bad deploy, rolled back): 20 minutes of elevated errors. Total spent so far = 35 minutes out of the 43.2-minute budget. Remaining budget = 8.2 minutes for the rest of the month.

What happens at zero budget (frequently asked): once the error budget is
exhausted, SRE practice says the team should STOP shipping new, risky
features and focus entirely on reliability work (fixing root causes,
adding tests/monitoring) until the budget starts to recover in the next
window. This gives a concrete, DATA-DRIVEN way to resolve the usual
"ship fast vs be careful" argument between product and engineering,
instead of an endless subjective debate.

Interview one-liner: "An error budget is just 100% minus the SLO, turned
into literal allowed-downtime minutes - while budget remains, the team
ships fast and takes risks; once it's spent, feature work pauses for
reliability work, which turns the reliability-vs-speed argument into a
number instead of an opinion."

### Q16. Explain the four golden signals of monitoring.

#### The four golden signals (Google SRE book)

**Definition:** The four metrics considered the MINIMUM necessary to understand whether a service is healthy, from the user's perspective.

**Latency:** How long requests take to be served. (Important: measure successful and failed request latency SEPARATELY - a fast error is not "good latency".)
**Example:** p99 checkout latency = 1.2 seconds.
**Traffic:** How much demand is being placed on the system.
**Example:** requests per second, or concurrent active users.
**Errors:** The rate of requests that FAIL (explicit errors, wrong content, or policy-defined failures like latency over a threshold).
**Example:** 2% of checkout requests returned HTTP 500 in the
last 5 minutes.
Saturation: How "full" the system is - how close to its capacity limit (CPU, memory, disk, queue depth, connection pool).
**Example:** database connection pool at 95% utilization -
close to exhaustion, a warning sign before errors even
appear.

Why these four (not more): they directly map to what users FEEL (is it
slow? is it broken?) and what predicts future trouble (saturation often
rises BEFORE errors and latency do, giving early warning).

Interview one-liner: "Latency, traffic, errors, and saturation are the
four golden signals because together they answer 'is the service slow,
under load, failing, or about to run out of capacity' - which covers
both what users feel right now and what predicts trouble before it hits
them."

### Q17. What is "toil" in SRE, and why do SRE teams try to minimize it?

#### Toil

**Definition:** Manual, repetitive, tactical operational work that is AUTOMATABLE, has no lasting value, and scales linearly with service growth (more users/servers = more of the same manual work).
**Example:** Manually restarting a service every time it crashes, manually provisioning a new server for every new customer, manually copy-pasting data between systems every night.

Why it's bad (frequently asked): toil doesn't scale - if every new
customer needs 10 minutes of manual server setup, then 10x customers
needs 10x the manual hours, forever. Google's SRE guideline caps toil at
roughly 50% of an SRE's time; the rest MUST go to engineering work
(automation, better monitoring, architecture) that actually reduces
future toil.

Example fix: instead of an engineer manually provisioning a new tenant's
resources each time (toil), write a script/Terraform module that does it
automatically on request - one-time engineering effort removes
recurring manual work permanently.

Table:
```text
   Toil example                          | Engineering fix (removes the toil)
   ----------------------------------------+---------------------------------------
   Manually restarting a crashed service   | Auto-healing / Kubernetes liveness probes
   Manually provisioning new environments  | Infrastructure as Code (Terraform)
   Manually checking logs for an error      | Automated alerting on error-rate metrics
   Manually running the same deploy steps  | CI/CD pipeline automation
```

Interview one-liner: "Toil is manual, repetitive ops work that grows
linearly with scale and has no lasting value - SRE caps how much of it a
team can absorb, forcing the rest of the time into automation that
permanently removes that toil instead of just doing it faster by hand."

### Q18. Explain on-call practices and incident management basics - severity levels and escalation.

#### On-call

**Definition:** A rotating responsibility where an engineer is "on duty" to respond to alerts/pages for a defined period (e.g. a week), even outside normal hours.
**Example:** An engineer carries a pager (or phone alert) for one week; if a production alert fires at 2 AM, they're the one who responds first.

#### Incident severity levels (common convention)

```text
   Severity | Meaning                                   | Example                     | Response time
   ---------+---------------------------------------------+-------------------------------+---------------
   SEV1     | Complete outage / major business impact     | Entire site down, payments    | Immediate,
            |                                               | failing for all users         | all-hands
   SEV2     | Significant feature broken, partial impact   | Search is down but checkout    | Within
            |                                               | still works                    | minutes
   SEV3     | Minor issue, workaround exists                | One non-critical report is     | Within hours
            |                                               | slow                           |
   SEV4     | Cosmetic/low impact                           | A typo on a settings page      | Next business
            |                                               |                                | day
```

#### Escalation

**Definition:** If the first on-call responder can't resolve or acknowledge an alert within a set time, it automatically escalates to a secondary responder, then a manager/incident commander.
**Example:** Primary on-call doesn't acknowledge a SEV1 page within 5 minutes -> automatically pages the secondary on-call and notifies the engineering manager.

Typical incident flow: Alert fires (golden-signal threshold breached) ->
on-call acknowledges -> triage severity -> mitigate (stop the bleeding,
e.g. rollback/failover) -> resolve -> postmortem (see Q19).

Interview one-liner: "On-call is the rotation of who responds first;
severity levels decide how urgently and how widely to respond, and
escalation policies make sure an unacknowledged critical alert doesn't
silently sit unanswered - the goal is always to mitigate (stop user
impact) fast, even before the root cause is fully understood."

### Q19. What is a blameless postmortem, and why does "blameless" matter for incident culture?

#### Postmortem (incident review)

**Definition:** A written analysis done after an incident - timeline, root cause, impact, and action items - so the SAME failure doesn't repeat.
**Example:** After a 40-minute outage from a bad config push, the team writes up exactly what happened, minute by minute, and what will prevent it next time.

#### Blameless

**Definition:** The postmortem focuses on SYSTEM and PROCESS failures (what allowed the mistake to cause an outage), not on blaming the individual who made the mistake.
**Example:** Instead of "Raj pushed a bad config and caused the outage", a blameless postmortem asks "why did our system allow a single unreviewed config push to take down production?" and fixes THAT (e.g. requiring review + staged rollout for configs).

Why "blameless" matters (frequently asked): if engineers fear punishment
for mistakes, they start HIDING or downplaying incidents and near-misses
instead of reporting them honestly - which means the organisation loses
the very information it needs to actually prevent repeats. A blameless
culture encourages full, honest disclosure, because the goal is fixing
the SYSTEM, not punishing a person (anyone could have made that same
mistake given the same gaps).

Typical postmortem contents: incident summary, timeline (detection,
escalation, mitigation, resolution), root cause, customer impact, what
went well, what went poorly, and concrete action items with owners and
deadlines.

Interview one-liner: "A blameless postmortem asks what in the SYSTEM let
a human mistake turn into an outage, not who to blame - because a
culture that punishes mistakes just teaches people to hide them, which
is the opposite of what you need to actually prevent repeat incidents."

### Q20. Explain capacity planning and load testing from an SRE perspective.

#### Capacity planning

**Definition:** Forecasting future resource needs (servers, bandwidth, database capacity) ahead of demand, so the system doesn't run out of capacity when it matters most.
**Example:** An e-commerce SRE team forecasts 5x normal traffic for an annual sale, based on last year's growth, and provisions extra capacity (or confirms auto-scaling limits are high enough) WEEKS in advance, not the night before.

SRE's angle on load testing (building on Q12's definition): SRE uses
load/stress testing specifically to validate capacity planning
assumptions and find the SATURATION point (golden signal) before real
users do - e.g. confirming the database connection pool and
auto-scaling policy can actually absorb the forecasted peak, and
discovering the exact point where latency/errors start climbing.

Typical SRE capacity checklist:
- What is the expected peak load (traffic signal), and when?
- At what load does saturation (CPU/connections/queue) start to climb?
- Does auto-scaling react fast enough, or does scaling lag the spike?
- Is there a hard limit anywhere (DB connections, third-party API rate limit) that auto-scaling compute alone can't fix?
- What is the rollback/mitigation plan if the real peak exceeds the forecast?

Interview one-liner: "Capacity planning forecasts demand ahead of time
so the system isn't caught out; load testing is how SRE actually
verifies that forecast against reality, specifically hunting for the
saturation point and any hard bottleneck that more compute alone can't
fix, before a real traffic spike finds it first."

### Q21. Explain chaos engineering - deliberately injecting failure to test resilience - with a real example.

#### Chaos engineering

**Definition:** Deliberately injecting controlled failures into a PRODUCTION (or production-like) system to verify it actually survives them the way it's assumed to, before a real, unplanned failure proves otherwise.
**Example:** Netflix's Chaos Monkey randomly terminates production instances during business hours, forcing every team to build services that survive an instance dying at any time - because Chaos Monkey proves it will happen eventually anyway, randomly or not.

Why do it on PURPOSE in production (frequently asked): assumptions like
"if one instance dies, the load balancer will route around it" or "if
the primary database fails, the replica takes over automatically" are
often UNTESTED in real conditions - staging environments rarely have
real traffic/data patterns. Chaos engineering finds the gap between
"what we assume will happen" and "what actually happens" while the
team is watching and ready to respond, rather than finding it during an
unplanned 3 AM outage.

Common chaos experiments: killing a random instance/pod, injecting
network latency between two services, simulating a dependency timing
out, simulating an entire Availability Zone failure, filling up disk
space.

Interview one-liner: "Chaos engineering intentionally breaks things in a
controlled way - like Chaos Monkey randomly killing instances - to prove
the system's failover assumptions actually hold, because it's far
better to discover a broken assumption during a planned experiment than
during a real, unplanned outage."

### Q22. What is a runbook/playbook, and why does SRE rely on them for incident response?

#### Runbook (playbook)

**Definition:** A documented, step-by-step procedure for diagnosing and resolving a SPECIFIC, previously-seen type of incident/alert, written so any on-call engineer (not just the original author) can follow it under pressure.
**Example:** A runbook for the alert "Database replica lag > 60s" that lists: which dashboard to check first, likely causes, the exact commands to check replication status, and when to escalate versus when it's safe to wait.

Why it matters (frequently asked): during a real incident at 3 AM, an
on-call engineer is stressed, may not be the expert on this specific
system, and needs to move FAST. A good runbook turns "figure this out
from scratch under pressure" into "follow these known steps" -
reducing both the time to resolve (MTTR) and the chance of a tired
engineer making things worse by guessing.

Good runbook contents: what the alert means, how to confirm user impact,
immediate mitigation steps (stop the bleeding first, root-cause later),
relevant dashboard/log links, and clear escalation criteria.

Caution: runbooks go stale as systems change - SRE teams review/update
them regularly, and a good postmortem (Q19) often creates or updates a
runbook as one of its action items.

Interview one-liner: "A runbook turns incident response into a
checklist instead of a cold investigation, so any on-call engineer -
not just the original system owner - can mitigate a known failure
quickly under pressure; it's one of the most common action items coming
out of a postmortem."

### Q23. Explain canary releases and progressive rollouts from a reliability risk-reduction angle.

#### Canary release

**Definition:** Releasing a new version to a SMALL subset of real traffic first, watching the golden signals closely, and only then rolling it out further - named after canaries used to detect dangerous gas in mines before it harmed miners.
**Example:** A new checkout version is sent to 1% of real users; if error rate and latency stay normal for 30 minutes, it's rolled out to 10%, then 50%, then 100%.

#### Progressive rollout

**Definition:** Gradually increasing the percentage of traffic/users on the new version in stages, with automated or manual checks between each stage, instead of switching everyone at once.

Why this reduces reliability risk (frequently asked - connects to error
budgets): if a bad release is caught at the 1% stage, it only affects
1% of users for a few minutes, and only spends a tiny slice of the
error budget (Q15) - compared to a full "deploy to 100%" release that
could instantly exhaust the entire month's error budget in one bad
change. Canary stages are usually gated on the SAME golden signals (Q16)
SRE already monitors, so a spike in errors/latency can trigger an
automatic rollback before the rollout proceeds further.

```text
   Flow:
     Deploy to 1% --> monitor golden signals --> OK? --> 10% --> monitor
     --> OK? --> 50% --> monitor --> OK? --> 100%
                    |
              NOT OK at any stage --> automatic rollback, investigate
```

Interview one-liner: "A canary release limits the BLAST RADIUS of a bad
change to a small slice of traffic first, and progressive rollout keeps
expanding only while the golden signals stay healthy - this is directly
what keeps a single bad deploy from blowing through an entire month's
error budget in one shot."

### Q24. Explain the reliability vs velocity trade-off, and how error budgets resolve it in practice.

#### The trade-off

**Definition:** Shipping new features FASTER (velocity) generally increases the RISK of outages, while being maximally careful/slow maximizes reliability but stalls the business - these two goals pull in opposite directions, and someone has to decide where to sit between them.
**Example:** Product wants to ship a risky new recommendation engine this week; the reliability team wants more testing time - without a shared number, this becomes a purely political argument.

#### How the error budget resolves it (ties Q15 back in)

**Definition:** The error budget converts "how much risk is acceptable" from an opinion into a NUMBER both sides already agreed to (the SLO) - as long as budget remains, product/dev teams are free to ship fast and take risks; once it's spent, SHIPPING ITSELF is paused for reliability work, automatically, without a new argument each time.
**Example:** Budget remaining this month -> ship the new recommendation engine today. Budget already exhausted from two bad incidents this month -> that same feature is held, and the team spends the week on root-causing and fixing stability instead, by policy, not by debate.

Why this is better than either extreme: pure "ship as fast as possible"
ignores reliability until users are hurt; pure "test everything
forever" means the business never ships anything. The error budget lets
teams move fast MOST of the time (when budget allows) while
automatically forcing a slow-down exactly when real evidence (actual
incidents) shows reliability has already been compromised.

Interview one-liner: "Velocity and reliability trade off against each
other, and the error budget turns that trade-off from an ongoing
political argument into a pre-agreed number - spend it on speed when
it's available, and when it runs out, reliability work takes priority
automatically, by policy rather than by a fresh debate every time."

## FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ T.1** -- In a real sprint planning meeting, how does an error budget actually decide whether the team ships new features or focuses on reliability work?

#### The real mechanism (not just theory)

**Definition:** Before sprint planning, the team checks the CURRENT error budget status (e.g. on a dashboard) for the SLO's rolling window - this single number becomes an input to planning, exactly like velocity or capacity is.
**Simple:** If the budget-remaining dashboard is green, plan feature work as normal; if it's red/near zero, the sprint's top priority becomes reliability work, and that's a pre-agreed policy, not a debate in the room.

Worked walk-through (continuing Q15's numbers - 99.9% SLO, 43.2 minutes/
month budget):

```text
   Scenario at sprint planning                      | Decision
   ----------------------------------------------------+-------------------------------------
   28.0 of 43.2 minutes spent, 15.2 remaining          | Budget healthy -> plan the new
   (65% used, 10 days left in the window)              | feature as usual
   40.0 of 43.2 minutes spent, 3.2 remaining            | Budget nearly gone -> only LOW-RISK
   (93% used, 10 days left)                             | changes allowed; delay risky features
   43.2+ minutes spent (budget exhausted) before        | Feature freeze - sprint is 100%
   the window ends                                      | reliability work (postmortem action
                                                         | items, monitoring gaps, flaky tests)
   until the rolling window naturally recovers budget   | (28-30 days later as old incidents
                                                         | roll out of the window)
```

What actually gets reprioritized during a freeze: postmortem action
items from recent incidents (Q19), flaky test fixes, monitoring/alerting
gaps, and any known fragile component - exactly the work that will
reduce the NEXT incident's likelihood, rather than adding more surface
area for new ones.

Interview one-liner: "The error-budget-remaining number is checked at
planning time like any other constraint - green means ship features as
normal, and once it's near zero the team's own pre-agreed policy pauses
risky feature work and reprioritizes the sprint onto reliability fixes,
so the decision is already made before the meeting even starts."

**FAQ T.2** -- Walk through the full defect life cycle for a bug found by an automated regression test running in CI - from detection to closure.

#### Full walk-through

**Definition:** Connects Q10 (defect life cycle) and Q11 (CI automation) - an automated test failure in CI is just a faster, earlier entry point into the same defect life cycle a manually found bug would go through.

Step-by-step:
1. Developer pushes code; CI pipeline runs the regression suite.
2. A regression test FAILS (e.g. `test_checkout_applies_discount`) -> the pipeline build is marked RED and (per Q11) blocks merging to main/deploying further.
3. A bug ticket is auto-created or manually filed: state = New. The CI failure log/stack trace is attached automatically - no manual bug-report writing needed.
4. Ticket is Assigned to the developer who owns that code (often automatically, based on git blame / code ownership).
5. Developer reproduces it locally by re-running the same failing test, moves to In Progress, fixes the root cause.
6. Developer pushes the fix; CI re-runs the SAME regression test automatically as part of the next pipeline run - this is the Retest step, and it's automatic, not a separate manual QA task.
7. If the test now passes: Verified -> ticket Closed, pipeline turns GREEN, merge/deploy is unblocked. If it still fails: Reopened automatically (CI shows red again) -> back to step 5.
8. (Good practice) The fix ideally also ADDS a new, more specific test case covering the exact scenario that slipped through, so this exact bug can never silently regress again.

# Example CI gate enforcing this (conceptual)
# pipeline fails the build (and blocks merge) if any test fails:
pytest tests/ --maxfail=1 --disable-warnings
# exit code != 0 -> CI marks build RED -> PR cannot be merged

Why this is faster/safer than a manually found bug: the "Retest" step
that normally requires a human QA engineer to manually re-execute a test
case happens automatically on every push, so the loop from fix to
verified closure can be minutes, not days - and the same test keeps
guarding against a silent regression forever after.

Interview one-liner: "A CI-caught regression follows the exact same
New -> Assigned -> Fixed -> Retest -> Verified/Reopened -> Closed life
cycle as any bug, except CI automates both the detection and the
retest steps - the same test that caught it also verifies the fix and
keeps guarding against it regressing again in the future."

**FAQ T.3** -- What combined testing + SRE checklist would you put in place for a brand-new microservice before its FIRST production release?

#### Why both disciplines matter together here

**Definition:** Testing answers "does it work correctly before release"; SRE answers "will it stay reliable, observable, and recoverable after release" - a first production release needs both checked, not just one.
**Simple:** Testing is the pre-release quality gate; SRE readiness is what happens the moment real traffic and real failures start hitting it.

```text
   Combined pre-launch checklist:
   Area                        | What to have in place                                | From
   ------------------------------+---------------------------------------------------------+---------
   Unit + integration tests     | Core logic covered, run automatically in CI (Q1, Q2, Q11)| Testing
   Equivalence/boundary cases   | Edge cases of input validation explicitly tested (Q5)    | Testing
   Regression suite in CI       | Blocks merge/deploy on failure (Q11)                      | Testing
   Load/stress test done        | Verified it survives expected AND beyond-expected load   | Testing +
                                 | (Q12, Q20)                                                | SRE
   SLI/SLO defined               | Concrete latency/error/availability targets agreed       | SRE (Q14)
                                 | BEFORE launch, not after an incident                       |
   Golden-signal dashboards      | Latency, traffic, errors, saturation all visible from    | SRE (Q16)
                                 | day one                                                   |
   Alerting configured           | Pages fire on SLO-threatening conditions, with a          | SRE (Q18)
                                 | documented on-call rotation                               |
   Runbook written               | At least for the most likely failure modes, before       | SRE (Q22)
                                 | the first on-call page ever fires                         |
   Canary/progressive rollout    | First release itself goes out gradually (1% -> 10% ->    | SRE (Q23)
   plan                          | 100%), not a big-bang launch                              |
   Rollback plan tested          | Confirmed (not assumed) that reverting is fast and safe  | Testing +
                                 |                                                            | SRE
   Security testing done         | Basic vulnerability/dependency scan before internet       | Testing (Q12)
                                 | exposure                                                   |
```

Interview one-liner: "Before a first production release I want the
testing side proving the service is CORRECT - unit, integration,
regression, load tests all green in CI - and the SRE side proving it's
OPERABLE - SLOs, dashboards, alerting, a runbook, and a canary rollout
plan - because a feature that's functionally perfect but unmonitored, or
well-monitored but untested, both fail in production, just in different
ways."

**FAQ T.4** -- Compare testing's "quality gate before release" mindset with SRE's "error budget after release" mindset. How do they complement each other rather than compete?

#### The two mindsets

**Testing's mindset:** Try to catch as many defects as possible BEFORE release, by blocking a release until quality bars are met (tests pass, coverage threshold met, security scan clean) - a gate.
**SRE's mindset:** Accept that NOT every failure can be caught before release (unknown unknowns, real-world load, hardware failures, third-party outages), so measure and budget for the unreliability that gets through anyway - an ongoing ledger, not a one-time gate.

Why neither one alone is enough (frequently asked):
```text
   Testing alone                                   | SRE alone
   --------------------------------------------------+----------------------------------------------
   A perfect test suite still can't simulate every   | Without quality gates, more low-quality
   real production condition (real user load         | changes reach production, burning the
   patterns, a flaky third-party API, a hardware     | error budget faster and more often than
   failure) - some failures ONLY show up live        | necessary - wasting budget on preventable bugs
   A 100%-passing test suite can still ship a         | SRE practices (SLOs, error budgets, chaos
   feature that is simply the WRONG feature, or       | engineering) exist precisely BECAUSE testing
   one that's correct but can't handle real scale     | alone was proven insufficient at Google's scale
```

How they complement each other in one pipeline:
1. Testing's quality gates (CI tests, coverage, security scan) catch what CAN be caught before release - reducing how often the error budget gets spent on preventable, "should have been caught" bugs.
2. Canary/progressive rollout (Q23) is the bridge between the two - it's still pre-full-release risk control, but it uses SRE's live golden-signal monitoring instead of a static test suite.
3. SRE's error budget then absorbs and measures whatever gets through anyway (real-world load spikes, dependency outages, rare edge cases testing missed), and feeds back into prioritization (FAQ T.1) and into writing new test cases/runbooks after the postmortem (Q19)
- directly strengthening the next release's quality gate.

The feedback loop: Testing gate -> fewer easy bugs ship -> error budget
spent only on genuinely hard-to-predict issues -> postmortems from those
incidents -> new tests/runbooks added -> stronger gate next time.

Interview one-liner: "Testing tries to stop defects before release; SRE
assumes some will get through anyway and manages that remaining risk
with a measurable budget after release - they complement each other
because every postmortem from an error-budget-spending incident should
produce a new test or check that strengthens the next release's quality
gate, closing the loop between the two mindsets."
