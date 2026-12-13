# Cloud Computing — MCQ Quiz (Numerical)

> Open this file in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so the answers stay hidden until you click **Answer**.
>
> **A note on scope:** Cloud computing isn't a classical university exam subject with decades of citable past papers the way Data Structures or DBMS is, so there's no verified "UGC NET 2015 Q.17"-style archive to draw numerical questions from. Every question below is an **original**, exam-style numerical problem built around the quantities that actually show up in cloud system design and technical interviews — SLA "nines" math, CIDR subnetting, pricing/billing, load-balancing traces, and DORA/reliability metrics. Modules 1, 2, and 7 are largely conceptual (NIST characteristics, hypervisor/container theory, IAM policy semantics) and get thinner numerical coverage as a result — flagged explicitly below rather than padded with filler arithmetic.

---

## Module 1: Cloud Computing Foundations

> **Coverage note:** the NIST 5 characteristics, IaaS/PaaS/SaaS, and deployment models (public/private/hybrid/community) are definitional distinctions with no numeric angle — except "measured service" (pay-per-use billing), which the two questions below cover.

**1.** Measured-service billing. A compute service bills per-second at $0.00004 per vCPU-second. A workload uses 4 vCPUs continuously for 2 hours. What is the total cost?

A. $0.72
B. $1.15
C. $1.44
D. $2.88

<details>
<summary>Answer</summary>

**B — $1.15.** Measured-service billing charges only for actual resource-seconds consumed, so cost scales directly with usage rather than a flat rate.

Formula: `Cost = vCPUs × duration (s) × price per vCPU-second`

| Step | Calculation | Result |
|---|---|---|
| Duration in seconds | 2 h × 3,600 s/h | 7,200 s |
| Total vCPU-seconds | 4 vCPUs × 7,200 s | 28,800 vCPU-s |
| Cost | 28,800 × $0.00004 | $1.152 |

Final answer: **$1.15** (rounded).

</details>

**2.** Resource pooling / oversubscription. A provider oversubscribes physical cores to virtual CPUs at a 4:1 ratio. A host has 32 physical cores. How many vCPUs can be allocated across all VMs on this host?

A. 32
B. 64
C. 128
D. 256

<details>
<summary>Answer</summary>

**C — 128.** Resource pooling lets a provider allocate more virtual capacity than physical capacity exists, betting that tenants rarely peak simultaneously.

Formula: `vCPUs allocatable = physical cores × oversubscription ratio`

Step 1: 32 physical cores → Step 2: × 4 (ratio) → Result: 128 vCPUs.

Final answer: **128 vCPUs** — exactly what "resource pooling" means in practice.

</details>

---

## Module 2: Virtualization and Containers

> **Coverage note:** Type 1 vs. Type 2 hypervisor distinctions and "what problem Docker/Kubernetes solves" are conceptual. Density/overhead calculations are where this module supports real numerical questions.

**3.** VM density by memory. A hypervisor host has 128 GB RAM, reserving 8 GB for its own overhead. Each VM requires 4 GB. How many VMs can the host run?

A. 28
B. 30
C. 32
D. 34

<details>
<summary>Answer</summary>

**B — 30.** VM density depends on how much RAM remains after hypervisor overhead is subtracted from total host memory.

Formula: `VMs = (Total RAM − Overhead) / RAM per VM`

| Step | Calculation | Result |
|---|---|---|
| Usable RAM | 128 GB − 8 GB | 120 GB |
| VM count | 120 GB / 4 GB per VM | 30 |

Final answer: **30 VMs**.

</details>

**4.** Container density by memory. A container host has 64 GB RAM; the OS and container runtime consume 2 GB overhead. Each container needs 512 MB (0.5 GB). How many containers can run?

A. 110
B. 120
C. 124
D. 128

<details>
<summary>Answer</summary>

**C — 124.** Container density follows the same usable-memory logic as VM density, but containers carry far less per-instance overhead, so far more fit on the same host.

Formula: `Containers = (Total RAM − Overhead) / RAM per container`

| Step | Calculation | Result |
|---|---|---|
| Usable RAM | 64 GB − 2 GB | 62 GB |
| Container count | 62 GB / 0.5 GB per container | 124 |

Final answer: **124 containers** (roughly 4× denser than the VM example in MCQ 3 on a similar-size host — exactly why containers are favored for high-density workloads).

</details>

**5.** Hypervisor overhead and even split. A Type-1 hypervisor host has 300 GB RAM. The admin reserves 10% for hypervisor overhead, and the remaining RAM is split evenly across 30 VMs. How much RAM does each VM get?

A. 8 GB
B. 9 GB
C. 10 GB
D. 27 GB

<details>
<summary>Answer</summary>

**B — 9 GB.** Hypervisor overhead must be carved out of total memory before the remainder is split evenly among guest VMs.

Formula: `RAM per VM = (Total RAM − Reserved overhead) / Number of VMs`

| Step | Calculation | Result |
|---|---|---|
| Reserved overhead | 10% × 300 GB | 30 GB |
| Remaining RAM | 300 GB − 30 GB | 270 GB |
| RAM per VM | 270 GB / 30 VMs | 9 GB |

Final answer: **9 GB per VM**.

</details>

---

## Module 3: Scalability and Elasticity

**6.** Round-robin trace. A load balancer cycles through 3 servers `S1, S2, S3` in strict round-robin order starting with `S1`. Which server handles request #7?

A. S1
B. S2
C. S3
D. Impossible to determine

<details>
<summary>Answer</summary>

**A — S1.** Round robin assigns requests to servers in a fixed repeating order, so the server for a given request number depends only on its position modulo the number of servers.

Formula: `Server index = ((request number − 1) mod N) + 1`

Step 1: (7 − 1) mod 3 = 6 mod 3 = 0 → Step 2: 0 + 1 = 1st server → Result: S1.

Final answer: **S1**.

</details>

**7.** Weighted round-robin distribution. Servers `S1 : S2 : S3` have weights `3 : 2 : 1` (total weight 6). Across 12 incoming requests distributed proportionally to weight, how many does each server receive?

A. S1=4, S2=4, S3=4
B. S1=6, S2=4, S3=2
C. S1=6, S2=3, S3=3
D. S1=5, S2=4, S3=3

<details>
<summary>Answer</summary>

**B — S1=6, S2=4, S3=2.** Weighted round robin distributes requests proportionally to each server's configured weight rather than evenly.

Formula: `Requests to server = (server weight / total weight) × total requests`

| Server | Weight | Share | Requests |
|---|---|---|---|
| S1 | 3 | 3/6 | 6 |
| S2 | 2 | 2/6 | 4 |
| S3 | 1 | 1/6 | 2 |

Final answer: **S1=6, S2=4, S3=2** (sums to 12, checks out).

</details>

**8.** Horizontal scaling — minimum server count. Each server sustains 200 requests/second. Peak load is 1,500 requests/second. What is the minimum number of servers needed to handle peak load?

A. 6
B. 7
C. 8
D. 10

<details>
<summary>Answer</summary>

**C — 8.** Horizontal capacity planning requires rounding up to the next whole server, since a fractional server can't be provisioned.

Formula: `Servers needed = ⌈Peak load / Per-server capacity⌉`

Step 1: 1,500 / 200 = 7.5 → Step 2: round up → Result: 8 servers.

Final answer: **8 servers** (7 servers would only cover 1,400 req/s, short of the 1,500 req/s peak).

</details>

**9.** Vertical scaling — linear throughput assumption. A single 4-vCPU server handles 2,000 req/s. It is vertically scaled up to 16 vCPUs (4× the compute). Assuming throughput scales linearly with vCPU count, what is the new capacity?

A. 4,000 req/s
B. 6,000 req/s
C. 8,000 req/s
D. 16,000 req/s

<details>
<summary>Answer</summary>

**C — 8,000 req/s.** Under the idealized assumption of linear scaling, throughput scales directly with added compute capacity.

Formula: `New capacity = Original capacity × scaling factor`

Step 1: scaling factor = 16 vCPU / 4 vCPU = 4× → Step 2: 2,000 req/s × 4 → Result: 8,000 req/s.

Final answer: **8,000 req/s** (in practice, vertical scaling rarely stays perfectly linear due to contention and single-node bottlenecks — this isolates the idealized "linear scaling" arithmetic).

</details>

**10.** Auto-scaling trigger evaluation. An auto-scaling policy scales out when **average** CPU exceeds 70% over a 5-minute window, sampled once per minute. The 5 samples are `65%, 72%, 78%, 69%, 74%`. What is the average, and does it trigger a scale-out?

A. 69.2% — no
B. 71.6% — yes
C. 71.6% — no
D. 74% — yes

<details>
<summary>Answer</summary>

**B — 71.6%, yes.** Auto-scaling policies typically evaluate the average over a sliding window rather than reacting to any single sample, smoothing out brief spikes or dips.

Formula: `Average = Sum of samples / Number of samples`

| Sample | CPU % |
|---|---|
| 1 | 65 |
| 2 | 72 |
| 3 | 78 |
| 4 | 69 |
| 5 | 74 |
| **Sum** | **358** |

Average = 358 / 5 = 71.6%.

Final answer: **71.6%, which exceeds the 70% threshold → triggers scale-out** (even though 2 of the 5 individual samples, 65% and 69%, were below threshold; it's the window average that's evaluated, not any single sample).

</details>

**11.** Auto-scaling instance count. 4 instances currently handle a total load of 3,200 req/s (800 req/s each). Load increases to 5,600 req/s, and the policy maintains ~800 req/s per instance. How many total instances are needed after scale-out, and how many new instances are added?

A. 6 total, 2 added
B. 7 total, 3 added
C. 7 total, 4 added
D. 8 total, 4 added

<details>
<summary>Answer</summary>

**B — 7 total, 3 added.** Auto-scaling sizes the fleet to keep per-instance load at a target level, so needed instance count scales with total load.

Formula: `Instances needed = Total load / Target load per instance`

Step 1: 5,600 / 800 = 7 total instances → Step 2: 7 − 4 existing = 3 new instances.

Final answer: **7 total instances, 3 added**.

</details>

**12.** Least-connections load balancing. Three servers `S1, S2, S3` currently have `5, 3, 8` active connections respectively. Under a "least connections" algorithm, which server receives the next new request?

A. S1
B. S2
C. S3
D. Chosen randomly among all three

<details>
<summary>Answer</summary>

**B — S2.** "Least connections" load balancing always routes the next request to whichever backend currently holds the fewest active connections, aiming for even real-time load.

| Server | Active connections |
|---|---|
| S1 | 5 |
| S2 | 3 |
| S3 | 8 |

Final answer: **S2** (fewest connections, at 3).

</details>

**13.** Capacity planning with N+1 redundancy. Each server handles 500 req/s; peak load is 2,000 req/s. The team provisions using an N+1 redundancy policy (one spare server beyond the bare minimum needed for peak). How many servers are provisioned in total?

A. 4
B. 5
C. 6
D. 8

<details>
<summary>Answer</summary>

**B — 5.** N+1 redundancy provisions one spare server beyond the bare minimum needed for peak load, so a single server failure doesn't cause an outage.

Formula: `Total servers = ⌈Peak load / Per-server capacity⌉ + 1`

Step 1: ⌈2,000 / 500⌉ = 4 (minimum for peak) → Step 2: 4 + 1 spare → Result: 5.

Final answer: **5 servers**.

</details>

**14.** Vertical vs. horizontal scaling — cost per unit of capacity. Vertical: upgrading one instance from 8 to 32 vCPU raises its hourly cost from $0.40 to $1.60 (4×) and its throughput from 800 to 3,200 req/s (4×). Horizontal: running 4 instances of the original 8-vCPU type ($0.40/hr each, $1.60/hr total) gives the same combined 3,200 req/s. Compare the **cost per unit of req/s capacity** for both approaches.

A. Vertical scaling is cheaper per unit of capacity
B. Horizontal scaling is cheaper per unit of capacity
C. Both approaches cost exactly the same per unit of capacity
D. Cannot be determined from the given information

<details>
<summary>Answer</summary>

**C — identical.** Cost-efficiency compares total cost against total delivered capacity; scaling direction alone (vertical vs. horizontal) doesn't inherently change that ratio when the underlying price-per-resource is linear.

Formula: `Cost per req/s = Hourly cost / Throughput (req/s)`

| Approach | Hourly cost | Throughput | Cost per req/s |
|---|---|---|---|
| Vertical (1× 32-vCPU) | $1.60 | 3,200 req/s | $0.0005 |
| Horizontal (4× 8-vCPU) | $1.60 | 3,200 req/s | $0.0005 |

Final answer: **Both cost $0.0005 per req/s — identical** (a reminder that scaling direction, by itself, isn't automatically cheaper; the actual deciding factors are per-instance overhead, licensing costs, and operational complexity, not raw unit economics).

</details>

---

## Module 4: Availability, Fault Tolerance, and Consistency

**15.** SLA downtime budget. An SLA guarantees 99.9% uptime. Assuming a 30-day month (`30 × 24 × 60 = 43,200` minutes), what is the maximum allowed downtime per month?

A. 4.3 minutes
B. 8.6 minutes
C. 43.2 minutes
D. 86.4 minutes

<details>
<summary>Answer</summary>

**C — 43.2 minutes.** An SLA's "allowed downtime" is simply the complement of its uptime percentage, applied across the full period length.

Formula: `Allowed downtime = (1 − availability) × total minutes in period`

Step 1: 1 − 0.999 = 0.001 → Step 2: 0.001 × 43,200 min → Result: 43.2 minutes.

Final answer: **43.2 minutes/month** — the commonly cited "~43 minutes a month" for three-nines SLAs.

</details>

**16.** Four-nines annual downtime. What is the maximum annual downtime, in hours, for a 99.99% ("four nines") SLA? Assume a 365-day year (`525,600` minutes).

A. 0.09 hours
B. 0.88 hours
C. 4.38 hours
D. 8.76 hours

<details>
<summary>Answer</summary>

**B — 0.88 hours.** Each additional "nine" in an SLA cuts the allowed downtime by roughly 10×, since downtime is simply the uptime shortfall applied across the period.

Formula: `Downtime = (1 − availability) × total minutes in year`

Step 1: 1 − 0.9999 = 0.0001 → Step 2: 0.0001 × 525,600 min = 52.56 min → Step 3: 52.56 / 60 ≈ 0.876 hr.

Final answer: **≈0.88 hours/year** (Option D, 8.76 hours, is the three-nines (99.9%) figure instead — a common mix-up between adjacent "nines" tiers).

</details>

**17.** Series availability (dependent components). A request path depends on 3 independent components in series, each with 99.9% availability. What is the overall path availability?

A. 99.90%
B. 99.70%
C. 99.73%
D. 99.00%

<details>
<summary>Answer</summary>

**B — 99.70%.** For components arranged in series (all dependent), the path is only "up" if every single component is up simultaneously, so overall availability is the product of the individual availabilities.

Formula: `A_series = A1 × A2 × A3`

Step 1: 0.999 × 0.999 = 0.998001 → Step 2: × 0.999 = 0.997002999.

Final answer: **≈99.70%** — chaining dependent components always reduces overall availability below any single component's own number; the more components in series, the lower it goes.

</details>

**18.** Parallel (redundant) availability. Two redundant servers each have 95% availability, and the system is down only if **both** are down simultaneously (independent failures). What is the overall system availability?

A. 95.00%
B. 97.50%
C. 99.75%
D. 90.25%

<details>
<summary>Answer</summary>

**C — 99.75%.** For redundant (parallel) components, the system is down only if *all* of them fail simultaneously, so failure probabilities multiply rather than availabilities.

Formula: `A_parallel = 1 − P(all down) = 1 − (1 − A1)(1 − A2)`

Step 1: P(both down) = 0.05 × 0.05 = 0.0025 → Step 2: 1 − 0.0025 = 0.9975.

Final answer: **99.75%** — the mirror image of MCQ 17: parallel redundancy raises availability above either component alone, exactly opposite to chaining them in series.

</details>

**19.** RPO scenario. Backups run every 4 hours (the stated RPO target). A failure occurs 3 hours after the most recent backup. How much data (in hours' worth) is lost, and does this meet the 4-hour RPO?

A. 3 hours lost — meets RPO
B. 4 hours lost — meets RPO
C. 3 hours lost — violates RPO
D. 1 hour lost — meets RPO

<details>
<summary>Answer</summary>

**A — 3 hours lost, meets RPO.** Recovery Point Objective (RPO) bounds how much data loss is tolerable, measured as elapsed time since the last successful backup at the moment of failure.

Formula: `Data loss = Time elapsed since last backup`

Step 1: failure occurs 3 h after last backup → Step 2: compare to RPO target of 4 h → 3 h ≤ 4 h.

Final answer: **3 hours lost, within the 4-hour RPO** — though a failure at 3h59m would come much closer to violating it, which is exactly why RPO is a worst-case budget, not an average.

</details>

**20.** RTO overshoot. A disaster recovery plan sets an RTO of 2 hours. After an outage begins, the system is fully restored after 2 hours 45 minutes. By how much did actual recovery exceed the RTO target?

A. 15 minutes
B. 30 minutes
C. 45 minutes
D. 60 minutes

<details>
<summary>Answer</summary>

**C — 45 minutes.** Recovery Time Objective (RTO) overshoot is simply the gap between actual recovery time and the promised target.

Formula: `Overshoot = Actual recovery time − RTO target`

Step 1: 2h 45m − 2h 00m → Result: 45 minutes.

Final answer: **45 minutes over target**.

</details>

**21.** SLA breach — excess downtime. A contract promises 99.95% monthly uptime. Actual uptime was 99.80% for a 30-day month (43,200 minutes). How many minutes of downtime occurred **beyond** what the SLA promised?

A. 21.6 minutes
B. 64.8 minutes
C. 86.4 minutes
D. 108.0 minutes

<details>
<summary>Answer</summary>

**B — 64.8 minutes.** An SLA credit is typically based on downtime *beyond* what was contractually promised, not on total downtime, so both the allowed and actual downtime must be computed first.

Formula: `Excess downtime = Actual downtime − SLA-allowed downtime`, where `downtime = (1 − availability) × total minutes`

| Quantity | Calculation | Result |
|---|---|---|
| SLA-allowed downtime | (1 − 0.9995) × 43,200 | 21.6 min |
| Actual downtime | (1 − 0.9980) × 43,200 | 86.4 min |
| Excess over promise | 86.4 − 21.6 | 64.8 min |

Final answer: **64.8 minutes** — the figure an SLA-credit calculation would actually use, not the raw 86.4-minute total.

</details>

**22.** CAP theorem trade-off during a partition. During a 10-minute network partition, a CP (Consistency + Partition tolerance) system blocks all writes on the minority side for the entire partition. The minority side normally handles 30% of total write traffic. How many minutes of write-downtime does the minority side experience?

A. 3 minutes
B. 7 minutes
C. 10 minutes
D. 30 minutes

<details>
<summary>Answer</summary>

**C — 10 minutes.** Under CAP theorem, a CP system sacrifices availability during a partition: the minority side is blocked for writes for the partition's *entire* duration, regardless of how much traffic it normally handles.

Formula: `Minority write-downtime = full partition duration (independent of traffic share)`

Step 1: partition lasts 10 minutes → Step 2: minority side blocked for all 10 minutes (the 30% figure describes affected traffic volume, not outage duration).

Final answer: **10 minutes** — multiplying 10 × 0.30 = 3 (option A) misapplies a traffic-share percentage to a time duration, a common error when reasoning about CAP trade-offs numerically.

</details>

**23.** Composite multi-tier availability. A 3-tier system: web tier at 99.9% availability, app tier with 2 redundant instances (each 98%, system up if **at least one** is up), and DB tier at 99.99%. What is the overall system availability (web × effective-app × DB), rounded to 2 decimal places?

A. 99.85%
B. 99.89%
C. 99.96%
D. 99.99%

<details>
<summary>Answer</summary>

**A — 99.85%.** This combines both composition rules seen earlier: redundant instances within a tier combine in parallel (MCQ 18), while independent tiers chain in series (MCQ 17).

Formula: `A_app = 1 − (1 − A)²` then `A_system = A_web × A_app × A_db`

| Tier | Calculation | Availability |
|---|---|---|
| Web | given | 99.90% |
| App (2× redundant) | 1 − (0.02 × 0.02) = 1 − 0.0004 | 99.96% |
| DB | given | 99.99% |
| **Overall (series)** | 0.999 × 0.9996 × 0.9999 | **≈99.85%** |

Final answer: **≈99.85%** — the app tier (99.96%) sits above the web tier but below the DB tier, yet the overall system still ends up below all three individual tiers, since series composition always multiplies availabilities down.

</details>

**24.** Error-budget remaining. An SLO targets 99.9% availability over a 30-day month (43,200 minutes, so a 43.2-minute error budget — see MCQ 15). The service has already used 30 minutes of downtime this month. How many minutes of error budget remain before the SLO is breached?

A. 10.2 minutes
B. 13.2 minutes
C. 16.8 minutes
D. 30.0 minutes

<details>
<summary>Answer</summary>

**B — 13.2 minutes.** An error budget is the total allowed downtime under an SLO; as incidents consume downtime, the remaining budget shrinks until it reaches zero (breach).

Formula: `Remaining budget = Total budget − Downtime already used`

Step 1: total budget = 43.2 min (from MCQ 15) → Step 2: 43.2 − 30 → Result: 13.2 min.

Final answer: **13.2 minutes remaining**.

</details>

---

## Module 5: Serverless Computing

**25.** FaaS compute billing (GB-seconds). A function is billed at $0.0000166667 per GB-second. It's configured with 512 MB (0.5 GB) memory and runs for 300 ms (0.3 s) per invocation, invoked 1,000,000 times in a month. What is the monthly **compute** cost (ignoring request charges)?

A. $1.25
B. $2.50
C. $5.00
D. $7.50

<details>
<summary>Answer</summary>

**B — $2.50.** FaaS compute billing is metered in GB-seconds — memory allocated multiplied by execution duration — then multiplied by invocation count and unit price.

Formula: `Cost = memory (GB) × duration (s) × invocations × price per GB-s`

| Step | Calculation | Result |
|---|---|---|
| GB-seconds per invocation | 0.5 GB × 0.3 s | 0.15 GB-s |
| Total GB-seconds | 1,000,000 × 0.15 | 150,000 GB-s |
| Compute cost | 150,000 × $0.0000166667 | ≈$2.50 |

Final answer: **≈$2.50**.

</details>

**26.** FaaS request charges added. Using the same 1,000,000 monthly invocations and a request price of $0.20 per million requests, plus the $2.50 compute cost from MCQ 25, what is the total monthly cost?

A. $2.50
B. $2.70
C. $2.90
D. $4.50

<details>
<summary>Answer</summary>

**B — $2.70.** FaaS billing typically has two components — compute (GB-seconds) and a flat per-request charge — both of which must be summed for the true total cost.

Formula: `Total cost = Compute cost + (Invocations / 1,000,000) × price per million requests`

| Component | Calculation | Cost |
|---|---|---|
| Compute (from MCQ 25) | — | $2.50 |
| Requests | (1,000,000/1,000,000) × $0.20 | $0.20 |
| **Total** | $2.50 + $0.20 | **$2.70** |

Final answer: **$2.70/month**.

</details>

**27.** Concurrency-limited throughput. A serverless platform caps concurrent executions at 1,000. Each invocation takes 200 ms. What is the theoretical maximum sustained throughput (invocations/second) before new requests start queueing or being throttled?

A. 200 invocations/s
B. 1,000 invocations/s
C. 5,000 invocations/s
D. 50,000 invocations/s

<details>
<summary>Answer</summary>

**C — 5,000 invocations/s.** This is Little's Law (`concurrency = throughput × latency`) rearranged: a hard concurrency ceiling, combined with how long each invocation holds a slot, caps sustained throughput.

Formula: `Max throughput = Concurrency limit / Duration per invocation`

Step 1: duration = 200 ms = 0.2 s → Step 2: 1,000 / 0.2 → Result: 5,000 invocations/s.

Final answer: **5,000 invocations/s**.

</details>

**28.** Cold-start overhead in a burst. A function has a 400 ms cold start on its first invocation after being idle; subsequent "warm" invocations take 50 ms each. In a burst of 20 invocations where only the very first is cold (the rest arrive while the function stays warm), what is the total execution time for all 20?

A. 1.00 s
B. 1.35 s
C. 1.50 s
D. 2.00 s

<details>
<summary>Answer</summary>

**B — 1.35 s.** Cold starts add one-time latency only to the first invocation after idle; once "warm," subsequent invocations in the same burst run much faster.

Formula: `Total time = 1 cold invocation + (N − 1) warm invocations`

| Invocation type | Count | Time each | Subtotal |
|---|---|---|---|
| Cold | 1 | 400 ms | 400 ms |
| Warm | 19 | 50 ms | 950 ms |
| **Total** | 20 | — | **1,350 ms** |

Final answer: **1.35 s**.

</details>

**29.** Serverless vs. always-on cost comparison. An always-on VM costs $0.05/hour continuously (`730` hours/month ≈ $36.50/month). A serverless function handling the same workload totals 150,000 GB-seconds/month (≈ $2.50 compute, per MCQ 25) plus negligible request cost. Approximately how many times cheaper is serverless here?

A. ~5×
B. ~10×
C. ~14.6×
D. ~20×

<details>
<summary>Answer</summary>

**C — ~14.6×.** Comparing serverless to always-on infrastructure requires comparing their actual monthly costs for the same workload, not sticker rates per hour.

Formula: `Cost ratio = Always-on monthly cost / Serverless monthly cost`

Step 1: always-on = $0.05/hr × 730 hr ≈ $36.50/month → Step 2: serverless ≈ $2.50/month (from MCQ 25) → Step 3: $36.50 / $2.50 ≈ 14.6.

Final answer: **≈14.6× cheaper** — this only holds because the workload is intermittent/bursty relative to its real compute needs; a workload that keeps a VM busy nearly 100% of the time typically favors the always-on VM instead.

</details>

---

## Module 6: Cloud Storage and Content Delivery

**30.** Object storage monthly cost. Object storage costs $0.023/GB/month. Storing 2 TB (2,048 GB), what is the monthly cost?

A. $23.00
B. $47.10
C. $94.21
D. $20.48

<details>
<summary>Answer</summary>

**B — $47.10.** Object storage billing is simply a flat per-GB-month rate applied to the total stored volume.

Formula: `Cost = Storage volume (GB) × price per GB/month`

Step 1: 2 TB = 2,048 GB → Step 2: 2,048 × $0.023 → Result: $47.104.

Final answer: **≈$47.10/month**.

</details>

**31.** "11 nines" durability — expected object loss. A storage service advertises 99.999999999% (11 nines) durability. Out of 1,000,000 objects stored for a year, what is the **expected** number of objects lost (rounded to the nearest whole number)?

A. 0
B. 1
C. 10
D. 100

<details>
<summary>Answer</summary>

**A — 0.** "Durability" (unlike availability) measures the probability that stored data survives over time; "11 nines" implies an astronomically small per-object loss probability.

Formula: `Expected lost objects = Total objects × (1 − durability)`

Step 1: loss probability = 1 − 0.99999999999 = 10⁻¹¹ → Step 2: 1,000,000 × 10⁻¹¹ = 0.00001 → Step 3: rounds to 0.

Final answer: **0 expected losses** — you'd need roughly 10 billion objects stored for a year before expecting to lose even a single one, on average.

</details>

**32.** CDN cache hit ratio and average latency. A CDN has an 80% cache hit ratio. A cache hit is served in 20 ms; a cache miss (fetched from origin) takes 200 ms. What is the average response latency across many requests?

A. 36 ms
B. 56 ms
C. 76 ms
D. 164 ms

<details>
<summary>Answer</summary>

**B — 56 ms.** Average CDN latency is a traffic-weighted blend of fast cache-hit responses and slow cache-miss (origin fetch) responses, weighted by the hit ratio.

Formula: `Average latency = (hit ratio × hit latency) + (miss ratio × miss latency)`

| Outcome | Probability | Latency | Contribution |
|---|---|---|---|
| Cache hit | 0.80 | 20 ms | 16 ms |
| Cache miss | 0.20 | 200 ms | 40 ms |
| **Total** | — | — | **56 ms** |

Final answer: **56 ms**.

</details>

**33.** Block storage IOPS-to-throughput conversion. A block storage volume is provisioned for 3,000 IOPS at 4 KB per operation. Assuming `1 MB = 1,000 KB` for this calculation, what is the maximum throughput in MB/s?

A. 3 MB/s
B. 12 MB/s
C. 24 MB/s
D. 48 MB/s

<details>
<summary>Answer</summary>

**B — 12 MB/s.** IOPS and per-operation size together determine sustained throughput — more operations per second, or larger operations, both raise throughput.

Formula: `Throughput = IOPS × size per operation`

Step 1: 3,000 IOPS × 4 KB = 12,000 KB/s → Step 2: convert using 1 MB = 1,000 KB → Result: 12 MB/s.

Final answer: **12 MB/s**.

</details>

**34.** CDN latency reduction percentage. Without a CDN, average latency to the origin server is 250 ms. With CDN edge caching, average latency drops to 60 ms. What percentage reduction in latency does the CDN provide?

A. 24%
B. 60%
C. 76%
D. 96%

<details>
<summary>Answer</summary>

**C — 76%.** Percentage latency reduction measures how much of the original latency was eliminated, relative to the original baseline.

Formula: `Reduction % = (Original latency − New latency) / Original latency`

Step 1: 250 − 60 = 190 ms saved → Step 2: 190 / 250 = 0.76.

Final answer: **76% reduction**.

</details>

**35.** Replication storage overhead. A 500 GB file is stored with 3× replication for durability. How much total storage capacity is consumed?

A. 500 GB
B. 1,000 GB
C. 1,500 GB
D. 2,000 GB

<details>
<summary>Answer</summary>

**C — 1,500 GB.** Replication for durability stores multiple full copies of data, so physical storage consumed scales directly with the replication factor, even though the logical (user-visible) size stays constant.

Formula: `Total storage consumed = Logical size × replication factor`

Step 1: 500 GB × 3 replicas → Result: 1,500 GB.

Final answer: **1,500 GB total consumed** — the file's logical size stays 500 GB, but the physical storage billed/consumed is 3× that.

</details>

---

## Module 7: Cloud Security and Cloud-Native Design

> **Coverage note:** IAM policy evaluation logic (explicit deny overrides allow) and the shared-responsibility model are rule-based/conceptual, not numeric. Multi-tenancy quotas and 12-factor config do support genuine numerical questions.

**36.** Multi-tenancy quota math. A multi-tenant cluster has 500 vCPUs total. Each tenant is capped at a 5% quota. What is the maximum vCPUs a single tenant can use, and how many tenants could theoretically run at full quota simultaneously without exceeding total capacity?

A. 20 vCPUs/tenant; 20 tenants
B. 25 vCPUs/tenant; 20 tenants
C. 25 vCPUs/tenant; 25 tenants
D. 20 vCPUs/tenant; 25 tenants

<details>
<summary>Answer</summary>

**B — 25 vCPUs/tenant; 20 tenants.** Multi-tenancy quotas cap each tenant's share of a shared resource pool as a percentage, which also implicitly caps how many tenants can run at full quota simultaneously.

Formula: `Per-tenant cap = quota % × total capacity`; `Max simultaneous full-quota tenants = total capacity / per-tenant cap`

| Step | Calculation | Result |
|---|---|---|
| Per-tenant cap | 5% × 500 vCPUs | 25 vCPUs |
| Tenants at full quota | 500 / 25 | 20 |

Final answer: **25 vCPUs/tenant; 20 tenants**.

</details>

**37.** 12-factor config — connection pool sizing. A 12-factor app's config specifies a database connection pool of 20 connections per instance. An auto-scaled deployment runs 15 instances at peak. What is the maximum total number of database connections that could be open simultaneously at peak?

A. 150
B. 225
C. 300
D. 450

<details>
<summary>Answer</summary>

**C — 300.** 12-factor apps externalize config like connection-pool size per instance; at auto-scaled peak, the aggregate demand on the database is the per-instance setting multiplied by the instance count.

Formula: `Max total connections = Connections per instance × instance count`

Step 1: 20 connections/instance × 15 instances → Result: 300.

Final answer: **300 connections** — under-provisioning a database's max-connections setting relative to this product is a common cause of connection-exhaustion incidents during auto-scaling.

</details>

**38.** IAM policy union — effective permission count. A role has 3 managed policies attached, granting 40, 25, and 15 distinct permissions respectively. The first two policies share exactly 10 overlapping permissions; there is no other overlap. How many distinct effective permissions does the role have in total?

A. 65
B. 70
C. 80
D. 90

<details>
<summary>Answer</summary>

**B — 70.** Counting distinct permissions across overlapping policies requires inclusion-exclusion: a naive sum double-counts permissions granted by more than one policy.

Formula: `Distinct total = Sum of individual policy counts − Overlap counted twice`

| Step | Calculation | Result |
|---|---|---|
| Naive sum | 40 + 25 + 15 | 80 |
| Minus double-counted overlap | 80 − 10 | 70 |

Final answer: **70 distinct effective permissions**.

</details>

---

## Module 8: Cost Models and Migration Strategies

**39.** Reserved vs. on-demand annual savings. On-demand costs $0.10/hr; a 1-year reserved instance costs an effective $0.06/hr. Running continuously for a year (`8,760` hours), what are the savings from using reserved pricing?

A. $300.40
B. $350.40
C. $400.40
D. $525.60

<details>
<summary>Answer</summary>

**B — $350.40.** Reserved pricing trades a lower hourly rate for a commitment; savings are the difference in total annual spend between on-demand and reserved rates.

Formula: `Savings = (On-demand rate − Reserved rate) × hours in period`

| Pricing | Rate | Annual cost (× 8,760 hr) |
|---|---|---|
| On-demand | $0.10/hr | $876.00 |
| Reserved | $0.06/hr | $525.60 |
| **Savings** | — | **$350.40** |

Final answer: **$350.40/year saved**.

</details>

**40.** Spot instance savings. Spot pricing is $0.03/hr versus $0.10/hr on-demand (a 70% discount). A batch job needs 100 instance-hours of compute. How much is saved using spot instead of on-demand (ignoring interruption/retry costs)?

A. $3
B. $7
C. $10
D. $13

<details>
<summary>Answer</summary>

**B — $7.** Spot instances offer steep discounts over on-demand pricing in exchange for possible interruption; savings scale with the rate difference and total hours used.

Formula: `Savings = (On-demand rate − Spot rate) × instance-hours`

| Pricing | Rate | Cost (× 100 hr) |
|---|---|---|
| On-demand | $0.10/hr | $10 |
| Spot | $0.03/hr | $3 |
| **Savings** | — | **$7** |

Final answer: **$7 saved** (ignoring interruption/retry costs).

</details>

**41.** Reserved-vs-on-demand break-even point. A reserved instance costs a $200 upfront fee plus $0.04/hr. On-demand costs $0.10/hr with no upfront fee. After how many hours of usage does the reserved option become cheaper overall?

A. 2,000 hours
B. 3,000 hours
C. 3,333 hours
D. 5,000 hours

<details>
<summary>Answer</summary>

**C — 3,333 hours.** A break-even point is where two cost structures — one with upfront plus a lower variable cost, one with no upfront but a higher variable cost — produce equal total cost; beyond that point, the lower-variable-cost option wins.

Formula: `Upfront + rate1 × h = rate2 × h`, solved for `h`

Step 1: 200 + 0.04h = 0.10h → Step 2: 200 = 0.06h → Step 3: h = 200 / 0.06 ≈ 3,333.3.

Final answer: **≈3,333 hours** — below this, on-demand is cheaper; above it, the reserved instance's upfront fee has paid for itself.

</details>

**42.** CapEx vs. OpEx total cost of ownership. An on-prem server (CapEx) costs $24,000 upfront and lasts 4 years with negligible ongoing operating cost. A cloud equivalent (OpEx) costs $550/month. Over the same 4 years (48 months), which is cheaper, and by how much?

A. Cloud is cheaper, by $2,400
B. On-prem is cheaper, by $2,400
C. They cost exactly the same
D. On-prem is cheaper, by $4,400

<details>
<summary>Answer</summary>

**B — on-prem is cheaper, by $2,400.** Comparing CapEx (one upfront payment) to OpEx (recurring monthly charge) requires normalizing both to the same total time horizon.

Formula: `Cloud total = monthly rate × months`; compare to CapEx total

| Option | Calculation | Total (4 yr / 48 mo) |
|---|---|---|
| Cloud (OpEx) | $550 × 48 | $26,400 |
| On-prem (CapEx) | upfront | $24,000 |
| **Difference** | $26,400 − $24,000 | **$2,400 (on-prem cheaper)** |

Final answer: **On-prem cheaper by $2,400**, for this specific usage pattern (full utilization, no scaling flexibility needed) — exactly why "lift-and-shift to the cloud" isn't automatically cheaper; the TCO comparison depends entirely on the utilization and flexibility the workload actually needs.

</details>

**43.** Migration timeline with parallel teams. A company migrates 20 applications: 15 via "rehost" (lift-and-shift, 2 weeks each) and 5 via "refactor" (8 weeks each). Independent teams work on all applications in parallel (unlimited team capacity). What is the total project timeline, in weeks?

A. 2 weeks
B. 8 weeks
C. 10 weeks
D. 70 weeks

<details>
<summary>Answer</summary>

**B — 8 weeks.** When independent work streams run fully in parallel with unlimited capacity, total project duration is bounded by the longest track, not the sum of all tracks.

Formula: `Total timeline = max(track durations)`, not sum

Step 1: rehost track = 2 weeks → Step 2: refactor track = 8 weeks → Step 3: max(2, 8) = 8.

Final answer: **8 weeks** — summing all per-app durations (`15×2 + 5×8 = 70` weeks, option D) would only be correct if teams worked sequentially on one application at a time, the opposite of the "parallel, unlimited teams" assumption stated here.

</details>

**44.** Multi-cloud egress cost comparison. Provider A charges $0.012/GB for data egress; Provider B charges $0.09/GB. A workload transfers 500 GB/month out of the cloud. What is the monthly cost difference between the two providers for this egress traffic?

A. $6
B. $39
C. $45
D. $51

<details>
<summary>Answer</summary>

**B — $39.** Egress cost comparisons multiply the per-GB rate by the data volume transferred, then compare totals across providers.

Formula: `Monthly cost = Egress volume (GB) × price per GB`

| Provider | Rate | Cost (× 500 GB) |
|---|---|---|
| A | $0.012/GB | $6 |
| B | $0.09/GB | $45 |
| **Difference** | — | **$39** |

Final answer: **$39/month difference**.

</details>

**45.** Reserved-instance savings percentage. A 1-year reserved instance costs $2,000 upfront, covering capacity equivalent to running on-demand at $0.30/hr for the full year (`8,760 hrs × $0.30 = $2,628` on-demand-equivalent cost). What percentage savings does the reserved instance provide over full-year on-demand usage?

A. 19%
B. 24%
C. 30%
D. 76%

<details>
<summary>Answer</summary>

**B — 24%.** Reserved-instance savings percentage expresses the upfront-commitment discount as a fraction of the equivalent on-demand cost it replaces.

Formula: `Savings % = (On-demand-equivalent cost − Reserved cost) / On-demand-equivalent cost`

Step 1: savings = $2,628 − $2,000 = $628 → Step 2: $628 / $2,628 ≈ 0.239.

Final answer: **≈24% savings**.

</details>

**46.** Low-utilization reserved vs. on-demand. On-demand pricing is $0.10/hr. A workload only runs 6 hours/day, 20 business days/month (idle the rest of the time). A reserved option instead costs a flat $100/month for unlimited use. At this usage level, which is cheaper, and by how much per month?

A. On-demand is cheaper, by $88
B. Reserved is cheaper, by $88
C. They cost the same
D. Reserved is cheaper, by $12

<details>
<summary>Answer</summary>

**A — on-demand is cheaper, by $88.** Flat/reserved pricing only beats pay-as-you-go when utilization is high enough to make the flat fee worthwhile; at low, bursty usage, metered on-demand pricing wins.

Formula: `On-demand cost = hourly rate × hours/day × days/month`; compare to flat reserved fee

| Option | Calculation | Monthly cost |
|---|---|---|
| On-demand | $0.10 × 6 hr × 20 days | $12 |
| Reserved (flat) | — | $100 |
| **Difference** | $100 − $12 | **$88 (on-demand cheaper)** |

Final answer: **On-demand cheaper by $88/month** (compare with MCQ 39 and 41, where high/continuous utilization instead favored reserved pricing).

</details>

---

## Module 9: Cloud Networking

**47.** VPC CIDR address count. A VPC uses CIDR block `10.0.0.0/16`. How many total IP addresses does this block contain?

A. 256
B. 4,096
C. 65,536
D. 16,777,216

<details>
<summary>Answer</summary>

**C — 65,536.** CIDR notation's prefix length determines how many bits are reserved for the network portion, leaving the rest for host addressing; total addresses double with each bit freed up.

Formula: `Total addresses = 2^(32 − prefix length)`

Step 1: 32 − 16 = 16 → Step 2: 2^16 → Result: 65,536.

Final answer: **65,536 addresses**.

</details>

**48.** Usable hosts in a cloud subnet. A subnet is `10.0.1.0/24`. Cloud providers (AWS-style) typically reserve 5 addresses per subnet (network address, VPC router, DNS, a future-use reservation, and the broadcast address). How many usable host addresses remain?

A. 254
B. 251
C. 256
D. 250

<details>
<summary>Answer</summary>

**B — 251.** Cloud providers reserve a fixed number of addresses per subnet for infrastructure purposes (network address, router, DNS, reserved, broadcast), reducing the usable pool below the raw CIDR total.

Formula: `Usable hosts = Total addresses − Reserved addresses`

| Step | Calculation | Result |
|---|---|---|
| Total addresses | 2^(32−24) | 256 |
| Cloud reservation | − 5 | — |
| Usable | 256 − 5 | 251 |

Final answer: **251 usable addresses** (cloud providers reserve 5, vs. the traditional on-prem convention of reserving only 2 — see MCQ 50).

</details>

**49.** Subnetting a VPC. How many `/24` subnets can be carved out of a `/16` VPC CIDR block?

A. 16
B. 64
C. 256
D. 1,024

<details>
<summary>Answer</summary>

**C — 256.** Subnetting a larger CIDR block into smaller equal-size blocks multiplies the subnet count by a power of 2 equal to the difference in prefix lengths.

Formula: `Number of subnets = 2^(new prefix − old prefix)`

Step 1: 24 − 16 = 8 → Step 2: 2^8 → Result: 256.

Final answer: **256 subnets**.

</details>

**50.** Standard (non-cloud) subnet sizing. A `/26` subnet — what is its total address count, and its usable host count under the traditional convention (reserve only the network address and the broadcast address, 2 total)?

A. 64 total, 62 usable
B. 62 total, 60 usable
C. 64 total, 64 usable
D. 32 total, 30 usable

<details>
<summary>Answer</summary>

**A — 64 total, 62 usable.** The traditional (non-cloud) subnetting convention reserves only the network address and broadcast address, leaving the rest usable — a smaller reservation than cloud providers typically apply.

Formula: `Total = 2^(32 − prefix)`; `Usable = Total − 2`

| Step | Calculation | Result |
|---|---|---|
| Total addresses | 2^(32−26) | 64 |
| Usable addresses | 64 − 2 | 62 |

Final answer: **64 total, 62 usable** (contrast with the cloud-specific 5-address reservation in MCQ 48).

</details>

**51.** Subnet splitting ratio. Splitting a `/20` CIDR block into equally sized `/24` subnets — how many `/24` subnets result?

A. 4
B. 8
C. 16
D. 32

<details>
<summary>Answer</summary>

**C — 16.** Splitting a CIDR block into smaller equal-size subnets produces a subnet count that's a power of 2, based on how many additional prefix bits are used.

Formula: `Number of subnets = 2^(new prefix − old prefix)`

Step 1: 24 − 20 = 4 → Step 2: 2^4 → Result: 16.

Final answer: **16 subnets**.

</details>

**52.** Smallest sufficient subnet. A workload needs at least 500 usable host addresses in a single subnet, using the standard 2-reserved-address convention. What is the smallest (most address-efficient) standard CIDR block that provides at least 500 usable addresses?

A. /22
B. /23
C. /24
D. /25

<details>
<summary>Answer</summary>

**B — /23.** Choosing the smallest sufficient subnet means finding the highest prefix number (smallest block) whose usable-address count still meets the requirement, minimizing wasted address space.

Formula: `Usable = 2^(32 − prefix) − 2`

| Prefix | Total | Usable | Meets 500? |
|---|---|---|---|
| /24 | 256 | 254 | No |
| /23 | 512 | 510 | Yes (smallest that fits) |
| /22 | 1,024 | 1,022 | Yes, but wastes more space |

Final answer: **/23** — 510 usable addresses, just enough, with the least address waste among the options that satisfy the requirement.

</details>

**53.** Ephemeral port range size. A stateless network ACL must allow outbound return traffic on the full ephemeral port range `1024–65535` (inclusive). How many distinct port numbers does that range cover?

A. 64,511
B. 64,512
C. 64,513
D. 65,535

<details>
<summary>Answer</summary>

**B — 64,512.** Counting an inclusive integer range of port numbers requires adding 1 after subtracting the endpoints, since both bounds are included.

Formula: `Count = upper bound − lower bound + 1`

Step 1: 65,535 − 1,024 = 64,511 → Step 2: + 1 → Result: 64,512.

Final answer: **64,512 ports**.

</details>

**54.** Combined subnet footprint within a VPC. A `/16` VPC contains 3 subnets: a `/24` public subnet, a `/24` private subnet, and a `/23` database subnet. How many total IP addresses (not usable — just total) do these 3 subnets consume combined, and what percentage of the full `/16` address space does that represent?

A. 1,024 addresses; 1.56%
B. 1,024 addresses; 6.25%
C. 768 addresses; 1.56%
D. 1,024 addresses; 3.125%

<details>
<summary>Answer</summary>

**A — 1,024 addresses; 1.56%.** Combined subnet footprint sums each subnet's total address count, then expresses that as a fraction of the parent VPC's total address space.

Formula: `% of VPC = (Sum of subnet address counts) / (VPC total addresses)`

| Subnet | Prefix | Addresses |
|---|---|---|
| Public | /24 | 256 |
| Private | /24 | 256 |
| Database | /23 | 512 |
| **Total consumed** | — | **1,024** |

VPC total (`/16`) = 65,536. Percentage = 1,024 / 65,536 = 1/64 ≈ 1.56%.

Final answer: **1,024 addresses; ≈1.56% of the VPC**.

</details>

**55.** Two-level round robin (AZ then instance). A load balancer round-robins across 2 Availability Zones, then within each AZ round-robins across its 4 backend instances. For 32 incoming requests evenly distributed, how many requests does each individual backend instance receive?

A. 2
B. 4
C. 8
D. 16

<details>
<summary>Answer</summary>

**B — 4.** Two-level round robin divides traffic evenly first across top-level groups (AZs), then evenly again within each group across its members (instances).

Formula: `Requests per instance = Total requests / (AZs × instances per AZ)`

| Level | Calculation | Result |
|---|---|---|
| Per AZ | 32 requests / 2 AZs | 16 per AZ |
| Per instance | 16 / 4 instances | 4 per instance |

Final answer: **4 requests per instance**.

</details>

---

## Module 10: DevOps and Observability in the Cloud

**56.** Sequential CI/CD pipeline duration. A pipeline runs build (3 min), test (7 min), and deploy (2 min) sequentially per commit. 15 commits trigger the pipeline one after another with no overlap. What is the total time for all 15 runs?

A. 120 minutes
B. 150 minutes
C. 180 minutes
D. 210 minutes

<details>
<summary>Answer</summary>

**C — 180 minutes.** Sequential pipeline stages add up per run, and with no overlap between runs, total time across multiple runs is simply per-run time multiplied by run count.

Formula: `Total time = (stage durations summed) × number of runs`

| Step | Calculation | Result |
|---|---|---|
| Per-run duration | 3 + 7 + 2 | 12 min |
| Total for 15 runs | 12 × 15 | 180 min |

Final answer: **180 minutes (3 hours)**.

</details>

**57.** Parallelizing pipeline stages. Originally, build (3 min) → test (7 min) → lint (4 min) → deploy (2 min) run fully sequentially. The team changes test and lint to run in **parallel** instead (deploy still waits for both to finish). What is the time saved per run?

A. 2 minutes
B. 4 minutes
C. 7 minutes
D. 11 minutes

<details>
<summary>Answer</summary>

**B — 4 minutes.** Running independent stages in parallel reduces total pipeline duration from the sum of their durations to just the longest one among them, since the others finish "for free" within that time.

Formula: `Parallel-stage time = max(stage durations)`, not their sum

| Pipeline | Calculation | Duration |
|---|---|---|
| Original (sequential) | 3 + 7 + 4 + 2 | 16 min |
| New (test ∥ lint) | 3 + max(7,4) + 2 | 12 min |
| **Savings** | 16 − 12 | **4 min** |

Final answer: **4 minutes saved per run** — the lint stage's 4 minutes become "free" since it finishes well within the 7 minutes test already takes.

</details>

**58.** DORA deployment frequency. A team deploys to production 45 times over a 30-day month. What is their average deployment frequency (deployments/day), and does this qualify as "elite" performance under DORA metrics (elite ≈ multiple deploys per day, i.e., average ≥ 1/day)?

A. 1.5/day — yes, elite
B. 0.67/day — no
C. 1.5/day — no
D. 1/day — yes, elite

<details>
<summary>Answer</summary>

**A — 1.5/day, yes.** DORA's deployment frequency metric averages deployments over a period to classify delivery performance; "elite" performance requires averaging at least one deploy per day.

Formula: `Deployment frequency = Total deployments / Total days`

Step 1: 45 / 30 = 1.5 deployments/day → Step 2: compare to elite threshold of ≥1/day.

Final answer: **1.5/day — qualifies as elite** (exceeds the ≥1/day threshold).

</details>

**59.** MTTR and MTBF. Over a 90-day period (`2,160` hours total), a service experienced 3 incidents with combined downtime of 4.5 hours. What are the Mean Time To Recovery (MTTR) per incident and the Mean Time Between Failures (MTBF), using `MTBF = (total elapsed time − total downtime) / number of failures`?

A. MTTR = 1.5 hr; MTBF = 718.5 hr
B. MTTR = 1.5 hr; MTBF = 720 hr
C. MTTR = 4.5 hr; MTBF = 720 hr
D. MTTR = 1.5 hr; MTBF = 2,160 hr

<details>
<summary>Answer</summary>

**A — MTTR = 1.5 hr; MTBF = 718.5 hr.** MTTR measures average recovery time per incident; MTBF (as defined here) measures average uptime between failures, computed from elapsed time net of downtime.

Formula: `MTTR = Total downtime / Number of incidents`; `MTBF = (Total elapsed time − Total downtime) / Number of incidents`

| Metric | Calculation | Result |
|---|---|---|
| MTTR | 4.5 hr / 3 incidents | 1.5 hr |
| MTBF | (2,160 − 4.5) / 3 = 2,155.5 / 3 | 718.5 hr |

Final answer: **MTTR = 1.5 hr; MTBF = 718.5 hr** (a simplified version ignoring the downtime correction would give 720 hr instead, option B — close but not exact under the formula as stated; always check which convention a question uses).

</details>

**60.** Log storage cost at steady state. A service generates 50 GB of logs per day. A retention policy keeps logs for 30 days, and storage costs $0.03/GB/month. Once the system has reached steady state (always holding a full 30 days' worth of logs), approximately what is the monthly storage cost?

A. $45
B. $90
C. $135
D. $1.50

<details>
<summary>Answer</summary>

**A — $45.** At steady state, a fixed-retention log policy always holds exactly "daily volume × retention days" worth of data, and storage cost scales with that steady-state volume.

Formula: `Monthly cost = (Daily log volume × retention days) × price per GB/month`

Step 1: 50 GB/day × 30 days = 1,500 GB held → Step 2: 1,500 × $0.03 → Result: $45.

Final answer: **$45/month**.

</details>

**61.** Alert precision. A monitoring system fires 200 alerts in a week, of which 170 are later confirmed to be false positives. What is the alert precision (fraction of fired alerts that were true positives)?

A. 15%
B. 30%
C. 70%
D. 85%

<details>
<summary>Answer</summary>

**A — 15%.** Alert precision measures what fraction of fired alerts were real (true positive) issues versus noise (false positives) — a core signal of alert-system quality and on-call "alert fatigue."

Formula: `Precision = True positives / Total alerts fired`

Step 1: true positives = 200 − 170 = 30 → Step 2: 30 / 200 = 0.15.

Final answer: **15% precision** — an on-call engineer is wrong, chasing a false alarm, roughly 5 times out of 6 at this precision.

</details>
