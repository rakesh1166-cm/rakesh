# Distributed Systems — MCQ Quiz (Numerical)

> Open this file in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so the answers stay hidden until you click **Answer**.
>
> As with the other subjects in this set, these are **original**, exam-style numerical questions (not drawn from citable past papers), built around the calculations that actually define distributed-systems theory: Lamport/vector clock traces, quorum arithmetic (`R + W > N`), consensus majority sizes (Paxos/Raft/BFT), 2PC/3PC message counts, consistent-hashing key movement, and Amdahl's/Gustafson's Law. Modules 1, 5, and 12 are more conceptual by nature (architectural trade-offs, consistency semantics, security concepts) and get lighter numerical coverage as a result, flagged explicitly rather than padded.

---

## Module 1: Foundations of Distributed Systems

> **Coverage note:** "what makes a system distributed" and the transparency/scalability goals are definitional. Partial failure probability and connection topology are where real numbers show up.

**1.** Partial failure probability. A system has 10 independent nodes, each with a 2% probability of failing independently within a given hour. What is the probability that **at least one** node fails in that hour?

A. 2%
B. 10%
C. 18.3%
D. 20%

<details>
<summary>Answer</summary>

**C — 18.3%.** This models the compounding effect of independent per-node risk: in a system of many components, the probability that *something* fails is far higher than any single component's own failure rate — exactly why distributed systems must treat partial failure as the normal case, not the exception.

Formula: `P(at least one fails) = 1 − P(all survive) = 1 − (1 − p)ⁿ`

Step 1 → P(one node survives) = 1 − 0.02 = 0.98
Step 2 → P(all 10 survive) = 0.98¹⁰ ≈ 0.8171
Step 3 → P(at least one fails) = 1 − 0.8171 ≈ 0.1829

**Final answer: 18.3% (option C).**

</details>

**2.** Topology connection count. A centralized architecture has 1 server and 20 clients (20 connections total). A fully-connected peer-to-peer mesh of those same 20 nodes instead requires how many direct connections (unordered pairs)?

A. 20
B. 190
C. 200
D. 380

<details>
<summary>Answer</summary>

**B — 190.** A centralized star topology grows connections linearly (`O(n)`), since every client only needs a link to the one server. A full P2P mesh instead needs a direct link between *every pair* of nodes, which grows combinatorially (`O(n²)`) — this is exactly why pure mesh topologies don't scale past a modest node count without an overlay/routing structure (DHTs, superpeers, etc.).

Formula: `C(n, 2) = n(n−1) / 2`

Step 1 → n = 20, n−1 = 19
Step 2 → 20 × 19 = 380
Step 3 → 380 / 2 = 190

**Final answer: 190 connections (option B).**

</details>

---

## Module 2: Communication

**3.** RPC latency budget. An RPC call has a 40 ms network round-trip plus 5 ms serialization overhead on each side (client-side serialize + server-side deserialize = 5 ms; server-side serialize + client-side deserialize = 5 ms more). What is the total RPC latency?

A. 40 ms
B. 45 ms
C. 50 ms
D. 55 ms

<details>
<summary>Answer</summary>

**C — 50 ms.** RPC latency is never just the network transit time — marshalling the call into bytes and unmarshalling it back on both ends adds real, additive overhead on top of the wire time.

Formula: `Total latency = network RTT + (de)serialization overhead (both directions)`

| Component | Time |
|---|---|
| Network round-trip | 40 ms |
| Serialize/deserialize, request direction | 5 ms |
| Serialize/deserialize, response direction | 5 ms |
| **Total** | **50 ms** |

**Final answer: 50 ms (option C).**

</details>

**4.** Synchronous RPC throughput. A service handles synchronous RPC calls at 50 ms average latency each, one call per worker thread at a time. With 20 worker threads, what is the theoretical maximum throughput?

A. 50 req/s
B. 100 req/s
C. 400 req/s
D. 1,000 req/s

<details>
<summary>Answer</summary>

**C — 400 req/s.** Little's Law ties together steady-state throughput, concurrency, and latency: each worker thread can hold exactly one in-flight synchronous call, so the system's maximum throughput is simply how many full latency-cycles all threads can complete per second together.

Formula: `Throughput = Concurrency / Latency`

Step 1 → Concurrency = 20 threads
Step 2 → Latency = 0.05 s per call
Step 3 → Throughput = 20 / 0.05 = 400 req/s

**Final answer: 400 req/s (option C).**

</details>

**5.** Publish-subscribe fan-out. A topic has 1 publisher and 50 subscribers. The publisher sends 1 message. How many total message deliveries occur?

A. 1
B. 25
C. 50
D. 100

<details>
<summary>Answer</summary>

**C — 50.** The pub-sub pattern decouples one producer from many consumers; the broker must fan the message out so that *every* subscriber independently receives its own copy — delivery cost scales with subscriber count, not with how many times the publisher calls `send`.

Formula: `Total deliveries = messages published × subscriber count`

Step 1 → 1 message × 50 subscribers = 50 deliveries

**Final answer: 50 deliveries (option C).**

</details>

---

## Module 3: Time, Clocks, and Event Ordering

**6.** Lamport timestamp on message receipt. Process P2's logical clock is at `5` just before receiving message `m`, which carries a Lamport timestamp of `2` from the sender. Using the rule `LC_receive = max(LC_local, LC_message) + 1`, what is P2's clock immediately after receiving `m`?

A. 3
B. 5
C. 6
D. 7

<details>
<summary>Answer</summary>

**C — 6.** Lamport clocks give a logical ordering consistent with causality: on receiving a message, a process must advance *past* both its own prior progress and whatever the sender had reached, so the receive event is guaranteed to be ordered strictly after the send event.

Formula: `LC_receive = max(LC_local, LC_message) + 1`

Step 1 → max(5, 2) = 5
Step 2 → 5 + 1 = 6

**Final answer: 6 (option C).**

</details>

**7.** Clock drift accumulation. A clock drifts at 10 parts per million (ppm) — it gains 10 microseconds for every second of real time. After running unsynchronized for 24 hours, how much total drift has accumulated?

A. 0.086 s
B. 0.864 s
C. 8.64 s
D. 86.4 s

<details>
<summary>Answer</summary>

**B — 0.864 s.** Clock drift is why distributed systems can't rely on local clocks staying accurate indefinitely without periodic resynchronization (e.g., NTP): a tiny per-second drift rate compounds linearly over a long unsynchronized interval into a drift large enough to break ordering assumptions.

Formula: `Drift = elapsed_seconds × drift_rate`

| Step | Calculation | Result |
|---|---|---|
| Elapsed time | 24 × 3600 | 86,400 s |
| Accumulated drift | 86,400 × (10 × 10⁻⁶) | 0.864 s |

**Final answer: 0.864 s (option B).**

</details>

**8.** Vector clock — concurrent events. Two events carry vector clocks (for processes P1, P2, P3): `VCₐ = [3, 1, 2]` and `VC_b = [2, 1, 3]`. Are these events causally ordered, or concurrent?

A. a happened-before b
B. b happened-before a
C. Concurrent (neither dominates)
D. Identical events

<details>
<summary>Answer</summary>

**C — concurrent.** Vector clocks encode each process's causal history. `a` happens-before `b` only if *every* component of `VCₐ` is ≤ the corresponding component of `VC_b` (with at least one strictly less); if the components disagree in direction, neither event could have causally influenced the other.

Formula: `a → b  iff  ∀i: VCₐ[i] ≤ VC_b[i], with at least one strict inequality`

| Process | VCₐ | VC_b | Comparison |
|---|---|---|---|
| P1 | 3 | 2 | VCₐ > VC_b |
| P2 | 1 | 1 | equal |
| P3 | 2 | 3 | VCₐ < VC_b |

P1 favors `a`, P3 favors `b` — neither vector dominates the other.

**Final answer: concurrent, neither dominates (option C).**

</details>

**9.** Vector clock — determining happened-before. `VCₐ = [2, 3, 1]`, `VC_b = [4, 5, 2]`. What is the causal relationship?

A. a happened-before b
B. b happened-before a
C. Concurrent
D. Identical events

<details>
<summary>Answer</summary>

**A — a happened-before b.** As in MCQ 8, the happened-before test requires every component of one vector to be ≤ the other's, with at least one strictly less — here every single component satisfies that, so a genuine causal chain can be inferred.

Formula: `a → b  iff  ∀i: VCₐ[i] ≤ VC_b[i], with at least one strict inequality`

| Process | VCₐ | VC_b | Comparison |
|---|---|---|---|
| P1 | 2 | 4 | VCₐ < VC_b |
| P2 | 3 | 5 | VCₐ < VC_b |
| P3 | 1 | 2 | VCₐ < VC_b |

All three components are strictly less in `VCₐ`, so the dominance is total.

**Final answer: a happened-before b (option A).**

</details>

**10.** NTP clock offset calculation. A client sends a request at local time `T1 = 100 ms`; the server receives it at `T2 = 150 ms` (server clock); the server replies at `T3 = 152 ms` (server clock); the client receives the reply at `T4 = 205 ms` (local clock). Using NTP's standard offset formula, `offset = ((T2−T1) + (T3−T4)) / 2`, what is the computed offset?

A. −1.5 ms
B. 1.5 ms
C. −3 ms
D. 3 ms

<details>
<summary>Answer</summary>

**A — −1.5 ms.** NTP estimates the offset between a client's clock and a server's clock by assuming the network delay is symmetric in both directions, then averaging the two one-way clock differences observed in the round trip.

Formula: `offset = ((T2 − T1) + (T3 − T4)) / 2`

| Term | Calculation | Value |
|---|---|---|
| T2 − T1 | 150 − 100 | 50 |
| T3 − T4 | 152 − 205 | −53 |
| offset | (50 + (−53)) / 2 | −1.5 ms |

**Final answer: −1.5 ms (option A).**

</details>

**11.** NTP round-trip delay. Using the same timestamps, NTP's round-trip delay formula is `delay = (T4−T1) − (T3−T2)`. What is the delay?

A. 100 ms
B. 101 ms
C. 103 ms
D. 105 ms

<details>
<summary>Answer</summary>

**C — 103 ms.** The round-trip delay formula isolates pure network transit time by taking the client's total elapsed time and subtracting out however long the server spent processing the request before replying.

Formula: `delay = (T4 − T1) − (T3 − T2)`

| Term | Calculation | Value |
|---|---|---|
| T4 − T1 | 205 − 100 | 105 |
| T3 − T2 | 152 − 150 | 2 |
| delay | 105 − 2 | 103 ms |

**Final answer: 103 ms (option C).**

</details>

---

## Module 4: Coordination and Mutual Exclusion

**12.** Bully algorithm — outcome. 5 processes have IDs `1–5`. Process 2 detects that coordinator (process 5) has failed and initiates an election, sending "election" messages to all processes with **higher** IDs (`3, 4, 5`). Process 5 is genuinely down and never responds; processes 3 and 4 are alive and respond, each then running their own higher-ID election rounds. Who ultimately becomes coordinator?

A. Process 3
B. Process 4
C. Process 2 (the initiator)
D. Process 5 (despite being down)

<details>
<summary>Answer</summary>

**B — Process 4.** The Bully algorithm's core guarantee is that it always converges on the **highest-ID alive** process, via cascading election rounds: any process that hears from a higher-ID peer backs off and lets that peer take over the election.

Step 1 → Process 2 messages 3, 4, 5 (all higher IDs)
Step 2 → 3 and 4 respond and take over; 5 never responds (down)
Step 3 → Process 4 runs its own election against 5 — no response, since 5 is down
Step 4 → Process 4 finds no higher-ID process alive, so it declares itself coordinator

**Final answer: Process 4 (option B).**

</details>

**13.** Bully algorithm — initial message count. In a Bully election among 6 processes (IDs `1–6`), process 1 initiates (having detected coordinator 6's failure) by messaging every process with a higher ID. How many election messages does process 1 send initially?

A. 4
B. 5
C. 6
D. 2

<details>
<summary>Answer</summary>

**B — 5.** The Bully algorithm's initial election step always fans out to every ID above the initiator, since any of those could potentially be the new (highest-ID) coordinator.

Formula: `Initial messages sent = (highest ID) − (initiator's ID)`

Step 1 → Higher IDs than 1, among 1–6: {2, 3, 4, 5, 6}
Step 2 → Count = 5 messages

**Final answer: 5 messages (option B).**

</details>

**14.** Ring algorithm — total message count. In the Ring election algorithm with `n = 8` processes, the election message makes one full pass around the ring (`8` hops to traverse all processes and return to the initiator) to determine the winner, then the coordinator-announcement message makes a second full pass (`8` more hops) to inform everyone. What is the total message count for the complete election?

A. 7
B. 8
C. 15
D. 16

<details>
<summary>Answer</summary>

**D — 16.** The Ring algorithm trades the Bully algorithm's fan-out messaging for two sequential full-ring passes: one to collect/compare IDs and determine the winner, and a second to propagate the result back around to everyone.

Formula: `Total messages = election pass (n) + announcement pass (n) = 2n`

| Pass | Hops |
|---|---|
| Election (determine winner) | 8 |
| Announcement (inform everyone) | 8 |
| **Total** | **16** |

**Final answer: 16 messages (option D).**

</details>

**15.** Ricart-Agrawala message complexity. The Ricart-Agrawala algorithm requires a process entering its critical section to send a request to all other `N−1` processes and receive a reply from each. For `N = 12` processes, how many total messages (requests + replies) does **one** critical-section entry require?

A. 11
B. 12
C. 22
D. 24

<details>
<summary>Answer</summary>

**C — 22.** Ricart-Agrawala achieves fully decentralized mutual exclusion (no single coordinator) by requiring every process to broadcast a request to, and collect a reply from, every other process — a direct `O(N)` messaging cost per critical-section entry.

Formula: `Total messages = 2 × (N − 1)`

| Message type | Count |
|---|---|
| Requests sent | 11 |
| Replies received | 11 |
| **Total** | **22** |

**Final answer: 22 messages (option C).**

</details>

**16.** Centralized vs. Ricart-Agrawala message savings. A centralized mutual-exclusion coordinator needs only 3 messages per critical-section entry (request, grant, release) regardless of `N`. Compared to Ricart-Agrawala's 22 messages for `N = 12` (MCQ 15), how many fewer messages does the centralized approach use?

A. 16
B. 19
C. 21
D. 22

<details>
<summary>Answer</summary>

**B — 19.** This is the classic centralization trade-off: a single coordinator keeps the message cost constant (`O(1)`) regardless of cluster size, but becomes a single point of failure and a potential bottleneck — exactly what Ricart-Agrawala's fully decentralized (but `O(N)`-message) design avoids.

Formula: `Savings = Ricart-Agrawala total − Centralized total`

Step 1 → 22 (Ricart-Agrawala, from MCQ 15) − 3 (centralized) = 19

**Final answer: 19 fewer messages (option B).**

</details>

---

## Module 5: Consistency Models and the CAP Theorem

> **Coverage note:** the CAP trade-off itself and session guarantees (read-your-writes, monotonic reads) are primarily conceptual; the two questions below are the genuinely numeric angle this module supports.

**17.** Eventual consistency convergence bound. A system guarantees all replicas converge within 5 seconds of a write. A write occurs at `t = 0`. At what is the **earliest** time a read from any replica is **guaranteed** to reflect that write?

A. t = 0 s
B. t = 3 s
C. t = 5 s
D. t = 10 s

<details>
<summary>Answer</summary>

**C — t = 5 s.** Eventual consistency makes no promise about *when* a given replica will have the new value, only an upper bound on *how long* convergence can take — so no guarantee holds before that bound is reached.

Formula: `Guaranteed-visible time = write time + convergence bound`

Step 1 → Write occurs at t = 0
Step 2 → Convergence bound = 5 s
Step 3 → Guaranteed time = 0 + 5 = 5 s (reads before this may or may not see the write — there's simply no guarantee either way)

**Final answer: t = 5 s (option C).**

</details>

**18.** Monotonic reads — version enforcement. A client with "monotonic reads" guarantees reads version `7` from replica A, then its next read is routed to replica B, which currently only has version `5` locally. Under a correct monotonic-reads implementation, what version must the client's second read actually return?

A. Version 5 (B's current local version)
B. Version 7 or newer (enforced, even if it means waiting or rerouting)
C. Version 6 (an average)
D. The read always fails in this situation

<details>
<summary>Answer</summary>

**B.** Monotonic reads is a **client-observed** session guarantee, not a replica-local property: the system must track what version each client has already seen and ensure it is never handed something older, regardless of which physical replica answers the request.

Reasoning, step by step:

Step 1 → Client's last observed version = 7 (from replica A)
Step 2 → Routed read lands on replica B, whose local version = 5 (stale relative to the client's history)
Step 3 → The system must not return B's stale version 5 — it must either delay the read until B replicates up to version 7+, or transparently reroute the read to a replica that already has version 7 or newer

**Final answer: version 7 or newer is enforced (option B).**

</details>

---

## Module 6: Replication and Quorum Systems

**19.** Minimum read quorum. A system has `N = 5` replicas. Using the quorum rule `R + W > N` for strong consistency, with write quorum `W = 3`, what is the minimum read quorum `R`?

A. 2
B. 3
C. 4
D. 5

<details>
<summary>Answer</summary>

**B — 3.** The quorum rule `R + W > N` guarantees that any read quorum and any write quorum must share at least one common replica — that overlap is what forces a read to always see the latest committed write.

Formula: `R > N − W`

Step 1 → N − W = 5 − 3 = 2
Step 2 → Smallest integer R satisfying R > 2 is R = 3

**Final answer: R = 3 (option B).**

</details>

**20.** Quorum availability during a partition — writes. `N = 5`, `W = 3`, `R = 3` (satisfying `R+W > N`, since `3+3=6>5`). A network partition splits the replicas into a group of 3 and a group of 2. Which group(s), if any, can still process **writes** (needing 3 reachable replicas)?

A. Only the group of 3
B. Only the group of 2
C. Both groups
D. Neither group

<details>
<summary>Answer</summary>

**A — only the group of 3.** A quorum-based system can only commit a write within a partition if that partition's side can muster the required quorum count of reachable replicas — this is what prevents two sides of a partition from both accepting conflicting writes.

Step 1 → Write quorum needed = 3
Step 2 → Group of 3 can reach exactly 3 replicas → meets quorum
Step 3 → Group of 2 can reach only 2 replicas → falls short of quorum

**Final answer: only the group of 3 can process writes (option A).**

</details>

**21.** Quorum availability during a partition — reads. Using the same `N=5, R=3, W=3` setup and partition (groups of 3 and 2), which group(s) can process **reads** (needing 3 reachable replicas)?

A. Only the group of 3
B. Only the group of 2
C. Both groups
D. Neither group

<details>
<summary>Answer</summary>

**A — only the group of 3.** Same mechanism as MCQ 20, applied to the read quorum: whichever side of the partition can't reach the required quorum count is locked out of serving requests, which is why this particular `R = W = 3` setup behaves like a CP system (consistent, but the minority side sacrifices availability) during a partition.

Step 1 → Read quorum needed = 3
Step 2 → Group of 3 can reach exactly 3 replicas → meets quorum
Step 3 → Group of 2 can reach only 2 replicas → falls short of quorum

**Final answer: only the group of 3 can process reads (option A).**

</details>

**22.** Read-optimized quorum trade-off. A system with `N = 7` replicas prioritizes fast reads, setting `R = 1`. What is the minimum `W` needed to still satisfy `R + W > N`?

A. 5
B. 6
C. 7
D. 4

<details>
<summary>Answer</summary>

**C — 7.** This is the fundamental read/write quorum trade-off: pushing `R` down to its cheapest possible value (reading from just one replica) forces `W` up to its most expensive value, since the overlap guarantee of `R + W > N` has to come from somewhere.

Formula: `W > N − R`

Step 1 → N − R = 7 − 1 = 6
Step 2 → Smallest integer W satisfying W > 6 is W = 7 (every replica must acknowledge the write)

**Final answer: W = 7 (option C).**

</details>

**23.** Replication factor storage cost. A distributed store with replication factor `RF = 3` holds 25 TB of unique (logical) data. How much total physical storage does this consume?

A. 25 TB
B. 50 TB
C. 75 TB
D. 100 TB

<details>
<summary>Answer</summary>

**C — 75 TB.** Replication trades raw storage cost for durability and availability — every logical byte is physically stored `RF` times across different nodes, so the storage footprint scales linearly with replication factor.

Formula: `Physical storage = Logical data × RF`

Step 1 → 25 TB × 3 = 75 TB

**Final answer: 75 TB (option C).**

</details>

**24.** Read-repair data transfer. During a read-repair, a coordinator finds that 1 of 3 replicas in the read quorum returned stale data, with a 200 MB difference from the correct value. How much data must be transferred to repair that one stale replica?

A. 67 MB
B. 100 MB
C. 200 MB
D. 600 MB

<details>
<summary>Answer</summary>

**C — 200 MB.** Read-repair is a targeted, incremental mechanism: it fixes only the specific replica(s) that are behind, and transfers only the delta needed to bring that replica up to date — it doesn't touch the replicas that were already correct.

Step 1 → Replicas already correct (2 of 3): no transfer needed
Step 2 → The 1 stale replica needs exactly its missing/changed data: 200 MB

**Final answer: 200 MB (option C).**

</details>

**25.** Guaranteed quorum overlap. With `N = 9` replicas, `W = 5`, `R = 5`, confirm `R+W>N` holds, and determine the **minimum guaranteed overlap** between any write quorum and any read quorum.

A. Always overlap by at least 1
B. Could fail to overlap entirely
C. Always overlap by at least 2
D. Overlap only guaranteed if R = W exactly

<details>
<summary>Answer</summary>

**A.** By the pigeonhole principle, any two subsets of a fixed-size set whose sizes sum to more than the set's total size are forced to intersect — this is exactly the mathematical guarantee behind quorum-based strong consistency.

Formula: `Minimum guaranteed overlap = R + W − N`

| Term | Value |
|---|---|
| R | 5 |
| W | 5 |
| R + W | 10 |
| N | 9 |
| Minimum overlap (R+W−N) | 1 |

Since `10 > 9`, the rule `R+W > N` holds, confirming an overlap of at least 1 replica — which is exactly what guarantees a read quorum always sees the most recent committed write.

**Final answer: always overlap by at least 1 (option A).**

</details>

---

## Module 7: Consensus Protocols

**26.** Paxos majority quorum. A Paxos cluster has 7 acceptors. What is the minimum number of "promise" responses a proposer needs (a majority)?

A. 3
B. 4
C. 5
D. 7

<details>
<summary>Answer</summary>

**B — 4.** Paxos safety relies on majority quorums: any two majority sets of acceptors out of the same pool must overlap by at least one acceptor, which is what prevents two different proposals from both being accepted without detection.

Formula: `Majority = ⌊N/2⌋ + 1`

Step 1 → ⌊7/2⌋ = 3
Step 2 → 3 + 1 = 4

**Final answer: 4 promises (option B).**

</details>

**27.** Paxos fault tolerance. With 7 acceptors (requiring a majority of 4, from MCQ 26), how many acceptor failures can the system tolerate while still being able to reach consensus?

A. 2
B. 3
C. 4
D. 6

<details>
<summary>Answer</summary>

**B — 3.** Fault tolerance in majority-quorum consensus is simply however many nodes can be lost while still leaving enough survivors to form a majority — this is why crash-fault-tolerant systems are typically sized as `N = 2f + 1` for a target tolerance `f`.

Formula: `Tolerable failures = N − Majority`, equivalently `f = (N−1)/2` when `N = 2f+1`

Step 1 → N − Majority = 7 − 4 = 3
Step 2 → Check: N = 2f+1 → 7 = 2(3)+1 ✓

**Final answer: 3 failures tolerated (option B).**

</details>

**28.** Raft leader election — minimum votes. A Raft cluster has 5 nodes. What is the minimum number of votes (including the candidate's own) needed to become leader?

A. 2
B. 3
C. 4
D. 5

<details>
<summary>Answer</summary>

**B — 3.** Raft leader election uses the same majority-quorum safety argument as Paxos: a candidate needs votes from more than half the cluster so that at most one candidate can win any given term.

Formula: `Majority = ⌊N/2⌋ + 1`

Step 1 → ⌊5/2⌋ = 2
Step 2 → 2 + 1 = 3

**Final answer: 3 votes (option B).**

</details>

**29.** Raft split-vote scenario. In a 6-node Raft cluster, an election splits votes `3–3` between two candidates. How many votes would either candidate have needed to win outright, and what happens given this split?

A. Needed 4 votes; split fails, a new election term begins
B. Needed 3 votes; the candidate with 3 wins
C. Needed 4 votes; tie broken by lowest node ID
D. Needed 3 votes; an automatic runoff occurs immediately

<details>
<summary>Answer</summary>

**A.** This exact scenario is why Raft deployments conventionally use an **odd** number of nodes: with an even-sized cluster, a clean vote split is structurally possible, and Raft's only remedy is to time out and retry with a new randomized election timeout — there's no tie-breaking shortcut.

Formula: `Majority = ⌊N/2⌋ + 1`

Step 1 → ⌊6/2⌋ = 3
Step 2 → 3 + 1 = 4 (votes needed to win)
Step 3 → Actual split is 3–3; neither candidate reaches 4

**Final answer: 4 votes needed; the split fails and a new term begins (option A).**

</details>

**30.** Byzantine Fault Tolerance — minimum cluster size. A BFT system must tolerate up to `f` Byzantine (arbitrarily faulty) nodes, requiring `N ≥ 3f + 1`. To tolerate `f = 3` Byzantine failures, what is the minimum `N`?

A. 7
B. 9
C. 10
D. 13

<details>
<summary>Answer</summary>

**C — 10.** Byzantine fault tolerance needs a stricter bound than simple crash-fault tolerance, because faulty nodes may actively lie or send conflicting information — `3f+1` nodes (rather than Paxos/Raft's `2f+1`) are needed so that honest nodes can always outvote and out-corroborate the faulty minority.

Formula: `N ≥ 3f + 1`

Step 1 → 3 × 3 = 9
Step 2 → 9 + 1 = 10

**Final answer: N = 10 (option C).**

</details>

**31.** BFT message complexity. A simplified BFT protocol requires each of `N` nodes to broadcast to all other `N−1` nodes during each of 2 communication phases (e.g., prepare and commit). For `N = 10`, approximately how many total messages are sent in one consensus round?

A. 90
B. 100
C. 180
D. 200

<details>
<summary>Answer</summary>

**C — 180.** This `O(N²)`-per-phase cost is exactly why classical BFT protocols (like PBFT) scale poorly to very large clusters compared to crash-fault-tolerant protocols like Raft, which don't need every node to broadcast to every other node.

Formula: `Total = phases × N × (N − 1)`

| Phase | Messages |
|---|---|
| Prepare | 10 × 9 = 90 |
| Commit | 10 × 9 = 90 |
| **Total (2 phases)** | **180** |

**Final answer: ≈180 messages (option C).**

</details>

---

## Module 8: Distributed Transactions

**32.** Two-Phase Commit message count. 2PC with 1 coordinator and 4 participants: Phase 1 — coordinator sends "prepare" to each of 4 (4 messages), each replies with a vote (4 messages). Phase 2 — coordinator sends "commit" to each of 4 (4 messages), each replies with an ack (4 messages). What is the total message count for one complete transaction?

A. 8
B. 12
C. 16
D. 20

<details>
<summary>Answer</summary>

**C — 16.** 2PC's atomicity guarantee (all participants commit or all abort) comes at the cost of two full request/reply rounds across every participant — each phase needs both an outbound message and a confirming reply from each participant before the coordinator can proceed.

Formula: `Total = (prepare + vote) + (commit + ack), each term = N participants`

| Step | Messages |
|---|---|
| Prepare request (Phase 1) | 4 |
| Vote reply (Phase 1) | 4 |
| Commit request (Phase 2) | 4 |
| Ack reply (Phase 2) | 4 |
| **Total** | **16** |

**Final answer: 16 messages (option C).**

</details>

**33.** 2PC vs. 3PC message count. Three-Phase Commit adds an extra "pre-commit" round on top of 2PC: coordinator sends pre-commit to all 4 participants (4 messages) and each acks (4 messages) — 8 more messages than 2PC's 16 (from MCQ 32). What is 3PC's total message count for the same 4-participant transaction?

A. 16
B. 20
C. 24
D. 32

<details>
<summary>Answer</summary>

**C — 24.** 3PC trades extra communication (one more full round) for eliminating 2PC's indefinite-blocking failure mode — participants gain a known intermediate state that lets them safely make progress even if the coordinator crashes mid-protocol.

Formula: `3PC total = 2PC total + pre-commit round (2 × N)`

| Step | Messages |
|---|---|
| 2PC total (from MCQ 32) | 16 |
| Pre-commit request | 4 |
| Pre-commit ack | 4 |
| **3PC total** | **24** |

**Final answer: 24 messages (option C).**

</details>

**34.** Saga compensating transactions. A Saga-based transaction has 5 sequential steps, each with its own compensating (rollback) action. Step 4 fails (before completing). How many compensating actions must run to undo the already-completed steps?

A. 2
B. 3
C. 4
D. 5

<details>
<summary>Answer</summary>

**B — 3.** Sagas trade distributed-transaction atomicity for a sequence of local commits plus compensations: when a step fails, only the steps that actually *completed* need to be rolled back via their compensating actions — a failed or never-run step has nothing to undo.

Step-by-step trace:

Step 1 → completed → needs compensation
Step 2 → completed → needs compensation
Step 3 → completed → needs compensation
Step 4 → failed before completing → nothing to undo
Step 5 → never ran → nothing to undo

**Final answer: 3 compensating actions (option B).**

</details>

**35.** 2PC timeout and retry overhead. A 2PC coordinator times out waiting for a vote from an unresponsive participant after 5 seconds, then retries the prepare message up to 2 more times (same 5-second timeout each) before giving up and aborting. What is the maximum total time spent before aborting?

A. 5 s
B. 10 s
C. 15 s
D. 20 s

<details>
<summary>Answer</summary>

**C — 15 s.** Retry-with-timeout logic multiplies worst-case latency by the number of attempts — this is the practical cost of trying to tolerate transient unresponsiveness before giving up and aborting a 2PC transaction.

Formula: `Max total time = total attempts × timeout per attempt`

Step 1 → Attempts = 1 initial + 2 retries = 3
Step 2 → 3 × 5 s = 15 s

**Final answer: 15 s (option C).**

</details>

---

## Module 9: Fault Tolerance and Failure Detection

**36.** Heartbeat-based failure detection time. A failure detector expects a heartbeat every 2 seconds and declares a node failed after 3 consecutive missed heartbeats. What is the minimum time before a genuinely failed node is detected?

A. 2 s
B. 4 s
C. 6 s
D. 8 s

<details>
<summary>Answer</summary>

**C — 6 s.** Heartbeat-based failure detectors always trade detection speed against false-positive risk: requiring several consecutive missed beats (rather than just one) filters out transient delays, at the cost of a proportionally longer detection time.

Formula: `Detection time = missed heartbeats required × heartbeat interval`

Step 1 → 3 missed heartbeats × 2 s interval = 6 s

**Final answer: 6 s (option C).**

</details>

**37.** Failure-detector false positives. A network has occasional message delays of up to 1.5 seconds. A failure detector uses a 1-second heartbeat interval and declares failure after just 1 missed heartbeat (1-second timeout). Given the network's delay characteristics, is this detector prone to false positives?

A. Yes — the network's worst-case delay (1.5 s) exceeds the timeout (1 s)
B. No — a 1-second timeout matched to a 1-second interval is always safe
C. Yes, but only once 2 heartbeats are missed
D. No — timeouts are unrelated to network delay

<details>
<summary>Answer</summary>

**A.** A failure detector's timeout must be set comfortably above the network's worst-case expected delay, not below or merely equal to it — otherwise a perfectly healthy but merely-delayed heartbeat looks indistinguishable from a genuine failure.

Reasoning, step by step:

Step 1 → Worst-case legitimate network delay = 1.5 s
Step 2 → Detector's timeout = 1 s (declares failure after just 1 missed beat)
Step 3 → Since 1.5 s > 1 s, a healthy heartbeat delayed only by normal network jitter can arrive *after* the detector has already declared failure

**Final answer: yes, prone to false positives, since the worst-case delay exceeds the timeout (option A).**

</details>

**38.** Checkpointing overhead. A job takes 100 minutes of pure computation, split into 5 checkpoint intervals of 20 minutes each; each checkpoint write adds 1 minute of overhead. What is the total wall-clock time for a successful, failure-free run including all checkpoint overhead?

A. 100 min
B. 101 min
C. 105 min
D. 110 min

<details>
<summary>Answer</summary>

**C — 105 min.** Checkpointing is insurance against failure: it adds a predictable, constant overhead on every run (even failure-free ones) in exchange for bounding how much computation would need to be redone if a failure does occur.

Formula: `Total time = pure computation + (number of checkpoints × overhead per checkpoint)`

Step 1 → 5 checkpoints × 1 min each = 5 min
Step 2 → 100 min (computation) + 5 min (overhead) = 105 min

**Final answer: 105 min (option C).**

</details>

**39.** Checkpoint recovery redo cost. Using the same job (checkpoints every 20 minutes of computation), a failure occurs at the 73-minute computation mark. The job restarts from the last completed checkpoint (at 60 minutes). How many minutes of computation must be redone?

A. 7
B. 13
C. 20
D. 33

<details>
<summary>Answer</summary>

**B — 13 min.** This is the payoff of checkpointing: recovery only needs to redo work done *since* the last completed checkpoint, not the entire job — so smaller checkpoint intervals mean less redo work at the cost of more frequent overhead (MCQ 38).

Formula: `Redo time = failure point − last completed checkpoint`

Step 1 → Checkpoints occur at 20, 40, 60, 80, 100 min; the next one (80 min) was never reached
Step 2 → Last completed checkpoint = 60 min
Step 3 → 73 − 60 = 13 min

**Final answer: 13 min (option B).**

</details>

---

## Module 10: Distributed Storage and Consistent Hashing

**40.** Consistent hashing — key movement on node addition. A consistent-hashing ring has 4 evenly-spaced nodes holding 1,000,000 keys total (~250,000/node). A 5th node is added at an evenly-spaced new position. Approximately how many keys need to move to the new node?

A. 0
B. 160,000
C. 200,000
D. 250,000

<details>
<summary>Answer</summary>

**C — ≈200,000.** Consistent hashing is designed so that adding (or removing) a node only reshuffles the share of keys that belong to that one node's new range on the ring — every other node's keys stay exactly where they were.

Formula: `Keys moved to new node ≈ total keys / new node count`

Step 1 → 1,000,000 / 5 = 200,000

**Final answer: ≈200,000 keys move, and the remaining ~800,000 keys stay put (option C).**

</details>

**41.** Consistent hashing vs. naive mod-N hashing. Using naive `hash(key) mod N` partitioning, changing `N` from 4 to 5 remaps nearly **all** keys (since almost no key's `mod` result survives the change). Compare this to consistent hashing's ~200,000 keys moved (MCQ 40), out of 1,000,000 total.

A. ~1,000,000 (≈100%) move under naive mod-N vs. ~200,000 (20%) under consistent hashing
B. ~250,000 move under naive mod-N vs. ~200,000 under consistent hashing
C. ~800,000 move under naive mod-N vs. ~200,000 under consistent hashing
D. Both approaches move the same ~200,000 keys

<details>
<summary>Answer</summary>

**A.** Naive `mod N` hashing has no structural guarantee that a key's assignment survives a change in `N` — changing the modulus essentially randomizes almost every key's target node. This massive gap (reshuffle nearly everything vs. reshuffle ~1/5) is the entire reason consistent hashing exists for dynamic clusters.

| Scheme | Keys moved (of 1,000,000) | Approx. % moved |
|---|---|---|
| Naive `mod N` | ~1,000,000 | ~100% |
| Consistent hashing | ~200,000 | ~20% |

**Final answer: ~100% moves under naive mod-N vs. ~20% under consistent hashing (option A).**

</details>

**42.** Virtual nodes and average load. A ring uses 100 virtual nodes per physical node, across 8 physical nodes (800 virtual nodes total), holding 1,000,000 keys. On average, how many keys does each **physical** node hold?

A. 100,000
B. 125,000
C. 150,000
D. 200,000

<details>
<summary>Answer</summary>

**B — 125,000.** Virtual nodes exist to improve *evenness* of distribution — smoothing out variance so no single physical node gets an unlucky oversized share — but they don't change the average load, which depends only on how many physical nodes are sharing the total key space.

Formula: `Average keys per physical node = total keys / physical node count`

Step 1 → 1,000,000 / 8 = 125,000

**Final answer: 125,000 keys per physical node (option B).**

</details>

**43.** Block replication storage (GFS/HDFS-style). A distributed file system uses 128 MB blocks with replication factor 3. A 1 GB file (1,024 MB) is stored. How many blocks does it split into, and how much total physical storage (including replication) does it consume?

A. 8 blocks; 3 GB
B. 8 blocks; 1 GB
C. 9 blocks; 3.375 GB
D. 8 blocks; 2 GB

<details>
<summary>Answer</summary>

**A.** Large files are split into fixed-size blocks for distribution across nodes, and then each block — not just the file as a whole — gets replicated independently, so total physical storage scales with both block count and replication factor.

Formula: `Blocks = file size / block size`; `Physical storage = blocks × block size × RF`

| Metric | Calculation | Result |
|---|---|---|
| Blocks | 1,024 MB / 128 MB | 8 (divides evenly) |
| Physical storage | 8 × 128 MB × 3 | 3,072 MB = 3 GB |

**Final answer: 8 blocks; 3 GB total physical storage (option A).**

</details>

**44.** Range-based sharding lookup. A table is range-sharded by `customer_id` into 10 shards, each covering an equal range of 100,000 IDs (shard 0: `0–99,999`, shard 1: `100,000–199,999`, etc.). Which shard holds a new customer with `ID = 350,750`?

A. shard 2
B. shard 3
C. shard 4
D. shard 5

<details>
<summary>Answer</summary>

**B — shard 3.** Range sharding assigns each shard a contiguous block of the key space; locating a given key is a simple integer-division lookup into which block it falls.

Formula: `Shard index = ⌊ID / range size⌋`

Step 1 → ⌊350,750 / 100,000⌋ = ⌊3.5075⌋ = 3
Step 2 → Shard 3 covers IDs 300,000–399,999, which contains 350,750

**Final answer: shard 3 (option B).**

</details>

---

## Module 11: Scalability, Load Balancing, and Distributed Computing

**45.** Amdahl's Law — maximum speedup. A program is 80% parallelizable (20% strictly sequential). Using Amdahl's Law, what is the maximum theoretical speedup with infinitely many processors?

A. 1.25×
B. 4×
C. 5×
D. 8×

<details>
<summary>Answer</summary>

**C — 5×.** Amdahl's Law captures a hard ceiling on parallel speedup for a *fixed-size* workload: no matter how many processors you throw at the parallelizable 80%, the strictly sequential 20% can never be sped up, so it alone caps the achievable speedup.

Formula: `Speedup_max = 1 / (1 − P)`

Step 1 → 1 − P = 1 − 0.8 = 0.2
Step 2 → 1 / 0.2 = 5

**Final answer: 5× maximum speedup (option C).**

</details>

**46.** Amdahl's Law — finite processors. Using the same 80%-parallelizable program, what is the speedup with exactly 10 processors? `Speedup = 1 / ((1−P) + P/N)`.

A. 2.86×
B. 3.57×
C. 4.00×
D. 5.00×

<details>
<summary>Answer</summary>

**B — 3.57×.** With a finite processor count, the parallel portion only shrinks to `P/N` rather than vanishing entirely, so the achievable speedup sits below the infinite-processor ceiling (5×, MCQ 45) — and notably, 10 processors already captures most of that ceiling, illustrating how quickly Amdahl's Law shows diminishing returns once the sequential fraction starts to dominate.

Formula: `Speedup = 1 / ((1 − P) + P/N)`

| Term | Calculation | Value |
|---|---|---|
| (1 − P) | 1 − 0.8 | 0.2 |
| P/N | 0.8 / 10 | 0.08 |
| Sum | 0.2 + 0.08 | 0.28 |
| Speedup | 1 / 0.28 | ≈3.57 |

**Final answer: ≈3.57× (option B).**

</details>

**47.** Gustafson's Law — scaled speedup. Using Gustafson's Law, `Scaled Speedup = N − (1−P)×(N−1)`, for the same 80%-parallelizable workload with `N = 10` processors, what is the scaled speedup?

A. 3.57×
B. 5×
C. 8.2×
D. 10×

<details>
<summary>Answer</summary>

**C — 8.2×.** Gustafson's Law reframes the question: instead of assuming a fixed problem size (as Amdahl's Law does), it assumes the problem **grows** to use the available processors — which is why it yields a far more optimistic number (8.2×) than Amdahl's Law (3.57×, MCQ 46) for the identical 80%/`N=10` inputs.

Formula: `Scaled Speedup = N − (1 − P) × (N − 1)`

| Term | Calculation | Value |
|---|---|---|
| (1 − P) | 1 − 0.8 | 0.2 |
| (N − 1) | 10 − 1 | 9 |
| (1−P)×(N−1) | 0.2 × 9 | 1.8 |
| Scaled Speedup | 10 − 1.8 | 8.2 |

**Final answer: 8.2× (option C).**

</details>

**48.** MapReduce task waves. A MapReduce job has 500 input splits, processed by a cluster with 50 mapper slots (1 split per slot at a time). How many "waves" of map tasks are needed?

A. 5
B. 10
C. 25
D. 50

<details>
<summary>Answer</summary>

**B — 10.** When a cluster has fewer task slots than input splits, the job runs in successive "waves" — each wave fully occupies all available slots before the next batch of splits can start.

Formula: `Waves = input splits / mapper slots`

Step 1 → 500 / 50 = 10

**Final answer: 10 waves (option B).**

</details>

**49.** Horizontal scaling for increased load. A service currently handles 10,000 req/s across 4 equal nodes. Load increases to 25,000 req/s, and each node's max capacity is 3,000 req/s. What is the minimum number of nodes needed?

A. 7
B. 8
C. 9
D. 10

<details>
<summary>Answer</summary>

**C — 9.** Horizontal scaling sizing always rounds **up**: a fractional node can't actually be provisioned, so capacity planning takes the ceiling of required capacity divided by per-node capacity.

Formula: `Nodes needed = ⌈load / per-node capacity⌉`

Step 1 → 25,000 / 3,000 ≈ 8.33
Step 2 → ⌈8.33⌉ = 9

**Final answer: 9 nodes (option C).**

</details>

---

## Module 12: Security in Distributed Systems

> **Coverage note:** TLS handshakes and auth/authz schemes are mostly protocol/conceptual knowledge. Replay-attack timing windows and Sybil-attack economics are where this module supports genuine numerical questions.

**50.** Replay attack timestamp window. A system rejects any request whose timestamp is more than 30 seconds old (to prevent replay attacks). A legitimate request sent at `t=0` is delayed in transit, arriving at `t=35` seconds. Is it accepted, and by how much does it exceed the window if not?

A. Rejected — exceeds the window by 5 s
B. Accepted — 5 s of margin remaining
C. Rejected — exceeds the window by 35 s
D. Accepted — exactly at the limit

<details>
<summary>Answer</summary>

**A.** Timestamp-window replay protection is a blunt instrument: it can't distinguish a genuinely delayed legitimate request from a replayed one, so any request — malicious or not — that arrives after the window closes is rejected outright.

Formula: `Excess = arrival time − window limit`

Step 1 → Arrival time = 35 s, window limit = 30 s
Step 2 → 35 − 30 = 5 s

**Final answer: rejected, exceeding the window by 5 s (option A).**

</details>

**51.** Sybil attack economics. A P2P network requires $50 of proof-of-work to create a new identity (Sybil resistance). An attacker wants fake identities to make up 60% of a network that currently has 1,000 real nodes. If `X` is the number of fake nodes needed so that `X / (1,000 + X) = 0.60`, approximately how many fake nodes are needed, and what is the total attack cost?

A. 1,500 fake nodes; $75,000
B. 600 fake nodes; $30,000
C. 1,000 fake nodes; $50,000
D. 1,500 fake nodes; $60,000

<details>
<summary>Answer</summary>

**A.** Proof-of-work-based identity costs are exactly the point of Sybil resistance: they turn a Sybil attack from "free" (just spin up more processes) into a large, quantifiable dollar cost that scales with how dominant the attacker wants to become.

Formula: `X / (1,000 + X) = 0.60`, then `Cost = X × $50`

Step 1 → X = 0.6 × (1,000 + X)
Step 2 → X = 600 + 0.6X
Step 3 → 0.4X = 600
Step 4 → X = 1,500
Step 5 → Cost = 1,500 × $50 = $75,000

Check: 1,500 / (1,000 + 1,500) = 1,500 / 2,500 = 0.60 ✓

**Final answer: 1,500 fake nodes; $75,000 total cost (option A).**

</details>
