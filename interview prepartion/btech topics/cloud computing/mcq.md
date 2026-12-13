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

**B — $1.15.** Duration in seconds: `2 × 3600 = 7,200 s`. Cost: `4 vCPUs × 7,200 s × $0.00004 = $1.152 ≈ $1.15`.

</details>

**2.** Resource pooling / oversubscription. A provider oversubscribes physical cores to virtual CPUs at a 4:1 ratio. A host has 32 physical cores. How many vCPUs can be allocated across all VMs on this host?

A. 32
B. 64
C. 128
D. 256

<details>
<summary>Answer</summary>

**C — 128.** `32 physical cores × 4 (oversubscription ratio) = 128 vCPUs`. This is exactly what "resource pooling" means in practice: the provider pools physical capacity and allocates it to tenants at a ratio higher than 1:1, betting that not every vCPU is maxed out simultaneously.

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

**B — 30.** Usable RAM: `128 − 8 = 120 GB`. VMs: `120 / 4 = 30`.

</details>

**4.** Container density by memory. A container host has 64 GB RAM; the OS and container runtime consume 2 GB overhead. Each container needs 512 MB (0.5 GB). How many containers can run?

A. 110
B. 120
C. 124
D. 128

<details>
<summary>Answer</summary>

**C — 124.** Usable RAM: `64 − 2 = 62 GB`. Containers: `62 / 0.5 = 124`. (Notice containers pack roughly 4× denser here than the VM example in MCQ 3, for a similar host size — this gap is exactly why containers are favored for high-density workloads.)

</details>

**5.** Hypervisor overhead and even split. A Type-1 hypervisor host has 300 GB RAM. The admin reserves 10% for hypervisor overhead, and the remaining RAM is split evenly across 30 VMs. How much RAM does each VM get?

A. 8 GB
B. 9 GB
C. 10 GB
D. 27 GB

<details>
<summary>Answer</summary>

**B — 9 GB.** Reserved: `10% × 300 = 30 GB`. Remaining: `300 − 30 = 270 GB`. Per VM: `270 / 30 = 9 GB`.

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

**A — S1.** Requests cycle `S1, S2, S3, S1, S2, S3, S1, ...`. Request #7's server `= ((7 − 1) mod 3) + 1`-th server in the list `= (6 mod 3) + 1 = 0 + 1 =` 1st server `= S1`.

</details>

**7.** Weighted round-robin distribution. Servers `S1 : S2 : S3` have weights `3 : 2 : 1` (total weight 6). Across 12 incoming requests distributed proportionally to weight, how many does each server receive?

A. S1=4, S2=4, S3=4
B. S1=6, S2=4, S3=2
C. S1=6, S2=3, S3=3
D. S1=5, S2=4, S3=3

<details>
<summary>Answer</summary>

**B — S1=6, S2=4, S3=2.** Each server's share `= (its weight / total weight) × total requests`. `S1: (3/6)×12=6`; `S2: (2/6)×12=4`; `S3: (1/6)×12=2`. Check: `6+4+2=12`. ✓

</details>

**8.** Horizontal scaling — minimum server count. Each server sustains 200 requests/second. Peak load is 1,500 requests/second. What is the minimum number of servers needed to handle peak load?

A. 6
B. 7
C. 8
D. 10

<details>
<summary>Answer</summary>

**C — 8.** `⌈1500 / 200⌉ = ⌈7.5⌉ = 8`. Seven servers would only cover `7 × 200 = 1,400` req/s — short of the 1,500 req/s peak — so an 8th server is required even though it runs under-utilized.

</details>

**9.** Vertical scaling — linear throughput assumption. A single 4-vCPU server handles 2,000 req/s. It is vertically scaled up to 16 vCPUs (4× the compute). Assuming throughput scales linearly with vCPU count, what is the new capacity?

A. 4,000 req/s
B. 6,000 req/s
C. 8,000 req/s
D. 16,000 req/s

<details>
<summary>Answer</summary>

**C — 8,000 req/s.** `2,000 req/s × 4 (vCPU multiplier) = 8,000 req/s`. (In practice, vertical scaling rarely stays perfectly linear due to contention and single-node bottlenecks — this question isolates the idealized arithmetic the "linear scaling" assumption implies.)

</details>

**10.** Auto-scaling trigger evaluation. An auto-scaling policy scales out when **average** CPU exceeds 70% over a 5-minute window, sampled once per minute. The 5 samples are `65%, 72%, 78%, 69%, 74%`. What is the average, and does it trigger a scale-out?

A. 69.2% — no
B. 71.6% — yes
C. 71.6% — no
D. 74% — yes

<details>
<summary>Answer</summary>

**B — 71.6%, yes.** Average `= (65+72+78+69+74)/5 = 358/5 = 71.6%`. Since `71.6% > 70%`, the policy triggers scale-out — even though 2 of the 5 individual samples (`65%`, `69%`) were below the threshold; it's the **window average** that's evaluated, not any single sample.

</details>

**11.** Auto-scaling instance count. 4 instances currently handle a total load of 3,200 req/s (800 req/s each). Load increases to 5,600 req/s, and the policy maintains ~800 req/s per instance. How many total instances are needed after scale-out, and how many new instances are added?

A. 6 total, 2 added
B. 7 total, 3 added
C. 7 total, 4 added
D. 8 total, 4 added

<details>
<summary>Answer</summary>

**B — 7 total, 3 added.** Total instances needed: `5,600 / 800 = 7`. New instances added: `7 − 4 = 3`.

</details>

**12.** Least-connections load balancing. Three servers `S1, S2, S3` currently have `5, 3, 8` active connections respectively. Under a "least connections" algorithm, which server receives the next new request?

A. S1
B. S2
C. S3
D. Chosen randomly among all three

<details>
<summary>Answer</summary>

**B — S2.** "Least connections" always routes to whichever server currently has the **fewest** active connections — here, `S2` with 3, versus `S1`'s 5 and `S3`'s 8.

</details>

**13.** Capacity planning with N+1 redundancy. Each server handles 500 req/s; peak load is 2,000 req/s. The team provisions using an N+1 redundancy policy (one spare server beyond the bare minimum needed for peak). How many servers are provisioned in total?

A. 4
B. 5
C. 6
D. 8

<details>
<summary>Answer</summary>

**B — 5.** Minimum for peak load: `⌈2,000 / 500⌉ = 4`. N+1 redundancy adds one spare: `4 + 1 = 5`.

</details>

**14.** Vertical vs. horizontal scaling — cost per unit of capacity. Vertical: upgrading one instance from 8 to 32 vCPU raises its hourly cost from $0.40 to $1.60 (4×) and its throughput from 800 to 3,200 req/s (4×). Horizontal: running 4 instances of the original 8-vCPU type ($0.40/hr each, $1.60/hr total) gives the same combined 3,200 req/s. Compare the **cost per unit of req/s capacity** for both approaches.

A. Vertical scaling is cheaper per unit of capacity
B. Horizontal scaling is cheaper per unit of capacity
C. Both approaches cost exactly the same per unit of capacity
D. Cannot be determined from the given information

<details>
<summary>Answer</summary>

**C — identical.** Vertical: `$1.60/hr ÷ 3,200 req/s = $0.0005` per req/s. Horizontal: `$1.60/hr ÷ 3,200 req/s = $0.0005` per req/s. Both give the **same** cost-efficiency here — a reminder that scaling direction, by itself, isn't automatically cheaper; the actual deciding factors are things like per-instance overhead, licensing costs, and operational complexity, not raw unit economics.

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

**C — 43.2 minutes.** Allowed downtime `= (1 − availability) × total minutes = 0.001 × 43,200 = 43.2` minutes — the commonly cited "~43 minutes a month" for three-nines SLAs.

</details>

**16.** Four-nines annual downtime. What is the maximum annual downtime, in hours, for a 99.99% ("four nines") SLA? Assume a 365-day year (`525,600` minutes).

A. 0.09 hours
B. 0.88 hours
C. 4.38 hours
D. 8.76 hours

<details>
<summary>Answer</summary>

**B — 0.88 hours.** Downtime `= 0.0001 × 525,600 = 52.56` minutes `= 52.56 / 60 ≈ 0.876 ≈ 0.88` hours. (Option D, 8.76 hours, is the correct figure for **three** nines (99.9%), not four — a common mix-up between adjacent "nines" tiers.)

</details>

**17.** Series availability (dependent components). A request path depends on 3 independent components in series, each with 99.9% availability. What is the overall path availability?

A. 99.90%
B. 99.70%
C. 99.73%
D. 99.00%

<details>
<summary>Answer</summary>

**B — 99.70%.** For components in series, overall availability is the **product** of the individual availabilities (the path is only up if every component is up): `0.999³ = 0.997002999 ≈ 99.70%`. Chaining dependent components always **reduces** overall availability below any single component's own number — the more components in series, the lower it goes.

</details>

**18.** Parallel (redundant) availability. Two redundant servers each have 95% availability, and the system is down only if **both** are down simultaneously (independent failures). What is the overall system availability?

A. 95.00%
B. 97.50%
C. 99.75%
D. 90.25%

<details>
<summary>Answer</summary>

**C — 99.75%.** `P(both down) = 0.05 × 0.05 = 0.0025`. System availability `= 1 − 0.0025 = 0.9975 = 99.75%`. This is the mirror image of MCQ 17: putting components in **parallel** (redundancy) *raises* availability above any single component's own number, exactly opposite to chaining them in series.

</details>

**19.** RPO scenario. Backups run every 4 hours (the stated RPO target). A failure occurs 3 hours after the most recent backup. How much data (in hours' worth) is lost, and does this meet the 4-hour RPO?

A. 3 hours lost — meets RPO
B. 4 hours lost — meets RPO
C. 3 hours lost — violates RPO
D. 1 hour lost — meets RPO

<details>
<summary>Answer</summary>

**A — 3 hours lost, meets RPO.** Data loss equals the time elapsed since the last backup: `3 hours`. Since `3 ≤ 4` (the RPO target), this incident stays within the promised recovery point objective — though a failure occurring 3 hours and 59 minutes after a backup would come much closer to violating it, which is exactly why RPO is a **worst-case** budget, not an average.

</details>

**20.** RTO overshoot. A disaster recovery plan sets an RTO of 2 hours. After an outage begins, the system is fully restored after 2 hours 45 minutes. By how much did actual recovery exceed the RTO target?

A. 15 minutes
B. 30 minutes
C. 45 minutes
D. 60 minutes

<details>
<summary>Answer</summary>

**C — 45 minutes.** `2h 45m − 2h 00m = 45` minutes over target.

</details>

**21.** SLA breach — excess downtime. A contract promises 99.95% monthly uptime. Actual uptime was 99.80% for a 30-day month (43,200 minutes). How many minutes of downtime occurred **beyond** what the SLA promised?

A. 21.6 minutes
B. 64.8 minutes
C. 86.4 minutes
D. 108.0 minutes

<details>
<summary>Answer</summary>

**B — 64.8 minutes.** SLA-allowed downtime: `(1 − 0.9995) × 43,200 = 0.0005 × 43,200 = 21.6` min. Actual downtime: `(1 − 0.9980) × 43,200 = 0.0020 × 43,200 = 86.4` min. Excess over the promise: `86.4 − 21.6 = 64.8` minutes — this is the figure an SLA-credit calculation would actually be based on, not the raw 86.4 minutes of total downtime.

</details>

**22.** CAP theorem trade-off during a partition. During a 10-minute network partition, a CP (Consistency + Partition tolerance) system blocks all writes on the minority side for the entire partition. The minority side normally handles 30% of total write traffic. How many minutes of write-downtime does the minority side experience?

A. 3 minutes
B. 7 minutes
C. 10 minutes
D. 30 minutes

<details>
<summary>Answer</summary>

**C — 10 minutes.** The minority side is blocked for the **entire duration of the partition**, regardless of what fraction of total traffic it normally handles — the 30% figure describes how much *traffic* is affected, not how long the *outage* lasts. This is a deliberate trap: multiplying `10 × 0.30 = 3` (option A) misapplies a traffic-share percentage to a time duration, which is a common error when reasoning about CAP trade-offs numerically.

</details>

**23.** Composite multi-tier availability. A 3-tier system: web tier at 99.9% availability, app tier with 2 redundant instances (each 98%, system up if **at least one** is up), and DB tier at 99.99%. What is the overall system availability (web × effective-app × DB), rounded to 2 decimal places?

A. 99.85%
B. 99.89%
C. 99.96%
D. 99.99%

<details>
<summary>Answer</summary>

**A — 99.85%.** App tier (parallel/redundant, as in MCQ 18): `1 − (0.02 × 0.02) = 1 − 0.0004 = 0.9996 = 99.96%`. Overall (series across tiers, as in MCQ 17): `0.999 × 0.9996 × 0.9999 ≈ 0.99850 = 99.85%`. The redundant app tier (99.96%) is actually the **most** available tier here, slightly *below* the DB tier (99.99%) but above the web tier (99.9%) — yet the overall system still ends up below all three individual tiers, since series composition always multiplies availabilities down.

</details>

**24.** Error-budget remaining. An SLO targets 99.9% availability over a 30-day month (43,200 minutes, so a 43.2-minute error budget — see MCQ 15). The service has already used 30 minutes of downtime this month. How many minutes of error budget remain before the SLO is breached?

A. 10.2 minutes
B. 13.2 minutes
C. 16.8 minutes
D. 30.0 minutes

<details>
<summary>Answer</summary>

**B — 13.2 minutes.** Total budget: `43.2` minutes. Remaining: `43.2 − 30 = 13.2` minutes.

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

**B — $2.50.** GB-seconds per invocation: `0.5 GB × 0.3 s = 0.15` GB-s. Total GB-seconds: `1,000,000 × 0.15 = 150,000` GB-s. Cost: `150,000 × $0.0000166667 ≈ $2.50`.

</details>

**26.** FaaS request charges added. Using the same 1,000,000 monthly invocations and a request price of $0.20 per million requests, plus the $2.50 compute cost from MCQ 25, what is the total monthly cost?

A. $2.50
B. $2.70
C. $2.90
D. $4.50

<details>
<summary>Answer</summary>

**B — $2.70.** Request cost: `(1,000,000 / 1,000,000) × $0.20 = $0.20`. Total: `$2.50 (compute) + $0.20 (requests) = $2.70`.

</details>

**27.** Concurrency-limited throughput. A serverless platform caps concurrent executions at 1,000. Each invocation takes 200 ms. What is the theoretical maximum sustained throughput (invocations/second) before new requests start queueing or being throttled?

A. 200 invocations/s
B. 1,000 invocations/s
C. 5,000 invocations/s
D. 50,000 invocations/s

<details>
<summary>Answer</summary>

**C — 5,000 invocations/s.** Max throughput `= concurrency limit / duration per invocation = 1,000 / 0.2 s = 5,000` invocations/s. (This is Little's Law in disguise: `concurrency = throughput × latency`, rearranged to solve for throughput.)

</details>

**28.** Cold-start overhead in a burst. A function has a 400 ms cold start on its first invocation after being idle; subsequent "warm" invocations take 50 ms each. In a burst of 20 invocations where only the very first is cold (the rest arrive while the function stays warm), what is the total execution time for all 20?

A. 1.00 s
B. 1.35 s
C. 1.50 s
D. 2.00 s

<details>
<summary>Answer</summary>

**B — 1.35 s.** `1 cold invocation (400 ms) + 19 warm invocations (19 × 50 ms = 950 ms) = 1,350 ms = 1.35 s`.

</details>

**29.** Serverless vs. always-on cost comparison. An always-on VM costs $0.05/hour continuously (`730` hours/month ≈ $36.50/month). A serverless function handling the same workload totals 150,000 GB-seconds/month (≈ $2.50 compute, per MCQ 25) plus negligible request cost. Approximately how many times cheaper is serverless here?

A. ~5×
B. ~10×
C. ~14.6×
D. ~20×

<details>
<summary>Answer</summary>

**C — ~14.6×.** `$36.50 / $2.50 ≈ 14.6`. (This comparison only favors serverless because the workload is **intermittent/bursty** relative to its real compute needs — for a workload that keeps a VM busy nearly 100% of the time, the always-on VM is typically the cheaper option instead.)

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

**B — $47.10.** `2,048 GB × $0.023/GB = $47.104 ≈ $47.10`.

</details>

**31.** "11 nines" durability — expected object loss. A storage service advertises 99.999999999% (11 nines) durability. Out of 1,000,000 objects stored for a year, what is the **expected** number of objects lost (rounded to the nearest whole number)?

A. 0
B. 1
C. 10
D. 100

<details>
<summary>Answer</summary>

**A — 0.** Loss probability per object: `1 − 0.99999999999 = 0.00000000001 = 10⁻¹¹`. Expected lost objects: `1,000,000 × 10⁻¹¹ = 10⁻⁵ = 0.00001`, which rounds to **0**. This is exactly what "11 nines" is meant to convey in practice: you'd need roughly **10 billion** objects stored for a year before expecting to lose even a single one, on average.

</details>

**32.** CDN cache hit ratio and average latency. A CDN has an 80% cache hit ratio. A cache hit is served in 20 ms; a cache miss (fetched from origin) takes 200 ms. What is the average response latency across many requests?

A. 36 ms
B. 56 ms
C. 76 ms
D. 164 ms

<details>
<summary>Answer</summary>

**B — 56 ms.** Weighted average: `(0.80 × 20) + (0.20 × 200) = 16 + 40 = 56` ms.

</details>

**33.** Block storage IOPS-to-throughput conversion. A block storage volume is provisioned for 3,000 IOPS at 4 KB per operation. Assuming `1 MB = 1,000 KB` for this calculation, what is the maximum throughput in MB/s?

A. 3 MB/s
B. 12 MB/s
C. 24 MB/s
D. 48 MB/s

<details>
<summary>Answer</summary>

**B — 12 MB/s.** `3,000 IOPS × 4 KB = 12,000 KB/s = 12 MB/s` (using the stated `1 MB = 1,000 KB` simplification).

</details>

**34.** CDN latency reduction percentage. Without a CDN, average latency to the origin server is 250 ms. With CDN edge caching, average latency drops to 60 ms. What percentage reduction in latency does the CDN provide?

A. 24%
B. 60%
C. 76%
D. 96%

<details>
<summary>Answer</summary>

**C — 76%.** Reduction `= (250 − 60) / 250 = 190 / 250 = 0.76 = 76%`.

</details>

**35.** Replication storage overhead. A 500 GB file is stored with 3× replication for durability. How much total storage capacity is consumed?

A. 500 GB
B. 1,000 GB
C. 1,500 GB
D. 2,000 GB

<details>
<summary>Answer</summary>

**C — 1,500 GB.** `500 GB × 3 replicas = 1,500 GB` total consumed — the file's logical size stays 500 GB, but the physical storage billed/consumed is 3× that.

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

**B — 25 vCPUs/tenant; 20 tenants.** Per-tenant cap: `5% × 500 = 25` vCPUs. Tenants at full quota simultaneously: `500 / 25 = 20`.

</details>

**37.** 12-factor config — connection pool sizing. A 12-factor app's config specifies a database connection pool of 20 connections per instance. An auto-scaled deployment runs 15 instances at peak. What is the maximum total number of database connections that could be open simultaneously at peak?

A. 150
B. 225
C. 300
D. 450

<details>
<summary>Answer</summary>

**C — 300.** `20 connections/instance × 15 instances = 300`. This is exactly the kind of number a "max connections" setting on the database server needs to account for — under-provisioning it relative to `instances × pool size` is a common cause of connection-exhaustion incidents during auto-scaling events.

</details>

**38.** IAM policy union — effective permission count. A role has 3 managed policies attached, granting 40, 25, and 15 distinct permissions respectively. The first two policies share exactly 10 overlapping permissions; there is no other overlap. How many distinct effective permissions does the role have in total?

A. 65
B. 70
C. 80
D. 90

<details>
<summary>Answer</summary>

**B — 70.** Simple sum would double-count the shared permissions: `40 + 25 + 15 = 80`, then subtract the 10 counted twice (once in each of the first two policies): `80 − 10 = 70`.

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

**B — $350.40.** On-demand annual cost: `8,760 × $0.10 = $876.00`. Reserved annual cost: `8,760 × $0.06 = $525.60`. Savings: `$876.00 − $525.60 = $350.40`.

</details>

**40.** Spot instance savings. Spot pricing is $0.03/hr versus $0.10/hr on-demand (a 70% discount). A batch job needs 100 instance-hours of compute. How much is saved using spot instead of on-demand (ignoring interruption/retry costs)?

A. $3
B. $7
C. $10
D. $13

<details>
<summary>Answer</summary>

**B — $7.** On-demand: `100 × $0.10 = $10`. Spot: `100 × $0.03 = $3`. Savings: `$10 − $3 = $7`.

</details>

**41.** Reserved-vs-on-demand break-even point. A reserved instance costs a $200 upfront fee plus $0.04/hr. On-demand costs $0.10/hr with no upfront fee. After how many hours of usage does the reserved option become cheaper overall?

A. 2,000 hours
B. 3,000 hours
C. 3,333 hours
D. 5,000 hours

<details>
<summary>Answer</summary>

**C — 3,333 hours.** Set the two costs equal: `200 + 0.04h = 0.10h` → `200 = 0.06h` → `h = 200 / 0.06 ≈ 3,333.3` hours. Below this usage level, on-demand is cheaper; above it, the reserved instance's upfront fee has paid for itself.

</details>

**42.** CapEx vs. OpEx total cost of ownership. An on-prem server (CapEx) costs $24,000 upfront and lasts 4 years with negligible ongoing operating cost. A cloud equivalent (OpEx) costs $550/month. Over the same 4 years (48 months), which is cheaper, and by how much?

A. Cloud is cheaper, by $2,400
B. On-prem is cheaper, by $2,400
C. They cost exactly the same
D. On-prem is cheaper, by $4,400

<details>
<summary>Answer</summary>

**B — on-prem is cheaper, by $2,400.** Cloud total: `$550 × 48 = $26,400`. On-prem total: `$24,000`. Difference: `$26,400 − $24,000 = $2,400`, in on-prem's favor — for this specific usage pattern (full utilization, no scaling flexibility needed). This is exactly why "lift-and-shift to the cloud" isn't automatically cheaper: the TCO comparison depends entirely on the utilization and flexibility the workload actually needs.

</details>

**43.** Migration timeline with parallel teams. A company migrates 20 applications: 15 via "rehost" (lift-and-shift, 2 weeks each) and 5 via "refactor" (8 weeks each). Independent teams work on all applications in parallel (unlimited team capacity). What is the total project timeline, in weeks?

A. 2 weeks
B. 8 weeks
C. 10 weeks
D. 70 weeks

<details>
<summary>Answer</summary>

**B — 8 weeks.** When work happens fully in **parallel**, total project time is the **maximum** of the individual track durations, not their sum: `max(2 weeks, 8 weeks) = 8 weeks`. Summing all the per-app durations (`15×2 + 5×8 = 30+40 = 70` weeks, option D) would only be correct if the teams worked **sequentially** on one application at a time — the opposite of the "parallel, unlimited teams" assumption stated here.

</details>

**44.** Multi-cloud egress cost comparison. Provider A charges $0.012/GB for data egress; Provider B charges $0.09/GB. A workload transfers 500 GB/month out of the cloud. What is the monthly cost difference between the two providers for this egress traffic?

A. $6
B. $39
C. $45
D. $51

<details>
<summary>Answer</summary>

**B — $39.** Provider A: `500 × $0.012 = $6`. Provider B: `500 × $0.09 = $45`. Difference: `$45 − $6 = $39`.

</details>

**45.** Reserved-instance savings percentage. A 1-year reserved instance costs $2,000 upfront, covering capacity equivalent to running on-demand at $0.30/hr for the full year (`8,760 hrs × $0.30 = $2,628` on-demand-equivalent cost). What percentage savings does the reserved instance provide over full-year on-demand usage?

A. 19%
B. 24%
C. 30%
D. 76%

<details>
<summary>Answer</summary>

**B — 24%.** Savings: `$2,628 − $2,000 = $628`. Percentage: `$628 / $2,628 ≈ 0.2390 ≈ 24%`.

</details>

**46.** Low-utilization reserved vs. on-demand. On-demand pricing is $0.10/hr. A workload only runs 6 hours/day, 20 business days/month (idle the rest of the time). A reserved option instead costs a flat $100/month for unlimited use. At this usage level, which is cheaper, and by how much per month?

A. On-demand is cheaper, by $88
B. Reserved is cheaper, by $88
C. They cost the same
D. Reserved is cheaper, by $12

<details>
<summary>Answer</summary>

**A — on-demand is cheaper, by $88.** On-demand monthly cost: `6 × 20 × $0.10 = $12`. Reserved: flat `$100`. Difference: `$100 − $12 = $88`, in on-demand's favor. **Lesson:** reserved/flat pricing only pays off at **high utilization** — at low, bursty usage (as here), pay-as-you-go on-demand pricing wins decisively (compare with MCQ 39 and 41, where high/continuous utilization instead favored reserved pricing).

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

**C — 65,536.** Total addresses `= 2^(32 − prefix) = 2^(32−16) = 2^16 = 65,536`.

</details>

**48.** Usable hosts in a cloud subnet. A subnet is `10.0.1.0/24`. Cloud providers (AWS-style) typically reserve 5 addresses per subnet (network address, VPC router, DNS, a future-use reservation, and the broadcast address). How many usable host addresses remain?

A. 254
B. 251
C. 256
D. 250

<details>
<summary>Answer</summary>

**B — 251.** Total addresses: `2^(32−24) = 256`. Usable: `256 − 5 = 251` (the cloud-specific 5-address reservation, rather than the traditional on-prem convention of reserving only 2 — see MCQ 50).

</details>

**49.** Subnetting a VPC. How many `/24` subnets can be carved out of a `/16` VPC CIDR block?

A. 16
B. 64
C. 256
D. 1,024

<details>
<summary>Answer</summary>

**C — 256.** Number of subnets `= 2^(new prefix − old prefix) = 2^(24−16) = 2^8 = 256`.

</details>

**50.** Standard (non-cloud) subnet sizing. A `/26` subnet — what is its total address count, and its usable host count under the traditional convention (reserve only the network address and the broadcast address, 2 total)?

A. 64 total, 62 usable
B. 62 total, 60 usable
C. 64 total, 64 usable
D. 32 total, 30 usable

<details>
<summary>Answer</summary>

**A — 64 total, 62 usable.** Total: `2^(32−26) = 2^6 = 64`. Usable: `64 − 2 = 62` (traditional 2-address reservation — contrast with the cloud-specific 5-address reservation in MCQ 48).

</details>

**51.** Subnet splitting ratio. Splitting a `/20` CIDR block into equally sized `/24` subnets — how many `/24` subnets result?

A. 4
B. 8
C. 16
D. 32

<details>
<summary>Answer</summary>

**C — 16.** `2^(24−20) = 2^4 = 16`.

</details>

**52.** Smallest sufficient subnet. A workload needs at least 500 usable host addresses in a single subnet, using the standard 2-reserved-address convention. What is the smallest (most address-efficient) standard CIDR block that provides at least 500 usable addresses?

A. /22
B. /23
C. /24
D. /25

<details>
<summary>Answer</summary>

**B — /23.** `/24` gives `256 − 2 = 254` usable — not enough. `/23` gives `2^(32−23) − 2 = 512 − 2 = 510` usable — just enough (and the smallest block, i.e., the highest prefix number / least address waste, that still satisfies the requirement). `/22` (`1,022` usable) also satisfies the requirement but wastes far more address space than necessary.

</details>

**53.** Ephemeral port range size. A stateless network ACL must allow outbound return traffic on the full ephemeral port range `1024–65535` (inclusive). How many distinct port numbers does that range cover?

A. 64,511
B. 64,512
C. 64,513
D. 65,535

<details>
<summary>Answer</summary>

**B — 64,512.** Count of an inclusive integer range `[a, b]` is `b − a + 1`: `65,535 − 1,024 + 1 = 64,512`.

</details>

**54.** Combined subnet footprint within a VPC. A `/16` VPC contains 3 subnets: a `/24` public subnet, a `/24` private subnet, and a `/23` database subnet. How many total IP addresses (not usable — just total) do these 3 subnets consume combined, and what percentage of the full `/16` address space does that represent?

A. 1,024 addresses; 1.56%
B. 1,024 addresses; 6.25%
C. 768 addresses; 1.56%
D. 1,024 addresses; 3.125%

<details>
<summary>Answer</summary>

**A — 1,024 addresses; 1.56%.** Addresses consumed: `256 (/24) + 256 (/24) + 512 (/23) = 1,024`. `/16` total: `65,536`. Percentage: `1,024 / 65,536 = 1/64 = 0.015625 ≈ 1.56%`.

</details>

**55.** Two-level round robin (AZ then instance). A load balancer round-robins across 2 Availability Zones, then within each AZ round-robins across its 4 backend instances. For 32 incoming requests evenly distributed, how many requests does each individual backend instance receive?

A. 2
B. 4
C. 8
D. 16

<details>
<summary>Answer</summary>

**B — 4.** AZ level: `32 / 2 AZs = 16` requests per AZ. Instance level: `16 / 4 instances = 4` requests per instance.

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

**C — 180 minutes.** Per run: `3 + 7 + 2 = 12` min. For 15 runs: `15 × 12 = 180` min (= 3 hours).

</details>

**57.** Parallelizing pipeline stages. Originally, build (3 min) → test (7 min) → lint (4 min) → deploy (2 min) run fully sequentially. The team changes test and lint to run in **parallel** instead (deploy still waits for both to finish). What is the time saved per run?

A. 2 minutes
B. 4 minutes
C. 7 minutes
D. 11 minutes

<details>
<summary>Answer</summary>

**B — 4 minutes.** Original (sequential): `3 + 7 + 4 + 2 = 16` min. New (test ∥ lint): `3 + max(7, 4) + 2 = 3 + 7 + 2 = 12` min. Savings: `16 − 12 = 4` min — the lint stage's 4 minutes become "free" since it finishes well within the 7 minutes test already takes.

</details>

**58.** DORA deployment frequency. A team deploys to production 45 times over a 30-day month. What is their average deployment frequency (deployments/day), and does this qualify as "elite" performance under DORA metrics (elite ≈ multiple deploys per day, i.e., average ≥ 1/day)?

A. 1.5/day — yes, elite
B. 0.67/day — no
C. 1.5/day — no
D. 1/day — yes, elite

<details>
<summary>Answer</summary>

**A — 1.5/day, yes.** `45 deployments / 30 days = 1.5` deployments/day, which exceeds the `≥ 1/day` elite threshold.

</details>

**59.** MTTR and MTBF. Over a 90-day period (`2,160` hours total), a service experienced 3 incidents with combined downtime of 4.5 hours. What are the Mean Time To Recovery (MTTR) per incident and the Mean Time Between Failures (MTBF), using `MTBF = (total elapsed time − total downtime) / number of failures`?

A. MTTR = 1.5 hr; MTBF = 718.5 hr
B. MTTR = 1.5 hr; MTBF = 720 hr
C. MTTR = 4.5 hr; MTBF = 720 hr
D. MTTR = 1.5 hr; MTBF = 2,160 hr

<details>
<summary>Answer</summary>

**A — MTTR = 1.5 hr; MTBF = 718.5 hr.** MTTR: `4.5 hr total downtime / 3 incidents = 1.5 hr/incident`. MTBF (using the stated formula, which nets out downtime from the elapsed period): `(2,160 − 4.5) / 3 = 2,155.5 / 3 = 718.5` hr. (A simplified textbook version that ignores the small downtime correction would instead give `2,160 / 3 = 720` hr, option B — close, but not exact under the formula as stated; always check which convention a given question is using.)

</details>

**60.** Log storage cost at steady state. A service generates 50 GB of logs per day. A retention policy keeps logs for 30 days, and storage costs $0.03/GB/month. Once the system has reached steady state (always holding a full 30 days' worth of logs), approximately what is the monthly storage cost?

A. $45
B. $90
C. $135
D. $1.50

<details>
<summary>Answer</summary>

**A — $45.** Steady-state volume held: `50 GB/day × 30 days = 1,500 GB`. Cost: `1,500 × $0.03 = $45`.

</details>

**61.** Alert precision. A monitoring system fires 200 alerts in a week, of which 170 are later confirmed to be false positives. What is the alert precision (fraction of fired alerts that were true positives)?

A. 15%
B. 30%
C. 70%
D. 85%

<details>
<summary>Answer</summary>

**A — 15%.** True positives: `200 − 170 = 30`. Precision: `30 / 200 = 15%`. This is a realistic illustration of "alert fatigue": at 15% precision, an on-call engineer is wrong (chasing a false alarm) roughly 5 times out of 6.

</details>
