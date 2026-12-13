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

**C — 18.3%.** `P(at least one fails) = 1 − P(none fail) = 1 − 0.98¹⁰ ≈ 1 − 0.8171 ≈ 0.1829 = 18.3%`. This compounding effect — independent per-node risk becoming a much larger *system-wide* probability of partial failure — is precisely why distributed systems must be designed to tolerate partial failure as the normal case, not the exception.

</details>

**2.** Topology connection count. A centralized architecture has 1 server and 20 clients (20 connections total). A fully-connected peer-to-peer mesh of those same 20 nodes instead requires how many direct connections (unordered pairs)?

A. 20
B. 190
C. 200
D. 380

<details>
<summary>Answer</summary>

**B — 190.** `C(20,2) = 20×19/2 = 190`. This `O(n²)` connection growth is exactly why pure P2P mesh topologies don't scale past a modest node count without an overlay/routing structure (DHTs, superpeers, etc.).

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

**C — 50 ms.** `40 (network) + 5 + 5 (both-direction serialization overhead) = 50` ms.

</details>

**4.** Synchronous RPC throughput. A service handles synchronous RPC calls at 50 ms average latency each, one call per worker thread at a time. With 20 worker threads, what is the theoretical maximum throughput?

A. 50 req/s
B. 100 req/s
C. 400 req/s
D. 1,000 req/s

<details>
<summary>Answer</summary>

**C — 400 req/s.** `threads / latency = 20 / 0.05 s = 400` req/s (Little's Law: `throughput = concurrency / latency`).

</details>

**5.** Publish-subscribe fan-out. A topic has 1 publisher and 50 subscribers. The publisher sends 1 message. How many total message deliveries occur?

A. 1
B. 25
C. 50
D. 100

<details>
<summary>Answer</summary>

**C — 50.** Each of the 50 subscribers receives its own copy: `1 message × 50 subscribers = 50` deliveries.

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

**C — 6.** `max(5, 2) + 1 = 5 + 1 = 6`.

</details>

**7.** Clock drift accumulation. A clock drifts at 10 parts per million (ppm) — it gains 10 microseconds for every second of real time. After running unsynchronized for 24 hours, how much total drift has accumulated?

A. 0.086 s
B. 0.864 s
C. 8.64 s
D. 86.4 s

<details>
<summary>Answer</summary>

**B — 0.864 s.** `24 × 3600 = 86,400` s elapsed. Drift: `86,400 × 10×10⁻⁶ = 0.864` s.

</details>

**8.** Vector clock — concurrent events. Two events carry vector clocks (for processes P1, P2, P3): `VCₐ = [3, 1, 2]` and `VC_b = [2, 1, 3]`. Are these events causally ordered, or concurrent?

A. a happened-before b
B. b happened-before a
C. Concurrent (neither dominates)
D. Identical events

<details>
<summary>Answer</summary>

**C — concurrent.** For `a` to happen-before `b`, **every** component of `VCₐ` must be `≤` the corresponding component of `VC_b` (with at least one strictly less). Here, `3 > 2` on P1's component but `2 < 3` on P3's component — neither vector dominates the other, so the events are **concurrent** (no causal relationship can be inferred).

</details>

**9.** Vector clock — determining happened-before. `VCₐ = [2, 3, 1]`, `VC_b = [4, 5, 2]`. What is the causal relationship?

A. a happened-before b
B. b happened-before a
C. Concurrent
D. Identical events

<details>
<summary>Answer</summary>

**A — a happened-before b.** Every component of `VCₐ` is `≤` the corresponding component of `VC_b` (`2≤4, 3≤5, 1≤2`), with every component strictly less — so `a` causally precedes `b`.

</details>

**10.** NTP clock offset calculation. A client sends a request at local time `T1 = 100 ms`; the server receives it at `T2 = 150 ms` (server clock); the server replies at `T3 = 152 ms` (server clock); the client receives the reply at `T4 = 205 ms` (local clock). Using NTP's standard offset formula, `offset = ((T2−T1) + (T3−T4)) / 2`, what is the computed offset?

A. −1.5 ms
B. 1.5 ms
C. −3 ms
D. 3 ms

<details>
<summary>Answer</summary>

**A — −1.5 ms.** `(T2−T1) = 150−100 = 50`. `(T3−T4) = 152−205 = −53`. `(50 + (−53)) / 2 = −3/2 = −1.5` ms.

</details>

**11.** NTP round-trip delay. Using the same timestamps, NTP's round-trip delay formula is `delay = (T4−T1) − (T3−T2)`. What is the delay?

A. 100 ms
B. 101 ms
C. 103 ms
D. 105 ms

<details>
<summary>Answer</summary>

**C — 103 ms.** `(T4−T1) = 205−100 = 105`. `(T3−T2) = 152−150 = 2`. `105 − 2 = 103` ms.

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

**B — Process 4.** The Bully algorithm always converges on the **highest-ID alive** process. Since process 5 is down, process 4 is the highest surviving ID and becomes the new coordinator once it finds no higher-ID process responds to its own election round.

</details>

**13.** Bully algorithm — initial message count. In a Bully election among 6 processes (IDs `1–6`), process 1 initiates (having detected coordinator 6's failure) by messaging every process with a higher ID. How many election messages does process 1 send initially?

A. 4
B. 5
C. 6
D. 2

<details>
<summary>Answer</summary>

**B — 5.** Process 1 messages every higher-ID process: `2, 3, 4, 5, 6` — 5 messages.

</details>

**14.** Ring algorithm — total message count. In the Ring election algorithm with `n = 8` processes, the election message makes one full pass around the ring (`8` hops to traverse all processes and return to the initiator) to determine the winner, then the coordinator-announcement message makes a second full pass (`8` more hops) to inform everyone. What is the total message count for the complete election?

A. 7
B. 8
C. 15
D. 16

<details>
<summary>Answer</summary>

**D — 16.** `8` hops for the election pass `+ 8` hops for the announcement pass `= 16` total messages.

</details>

**15.** Ricart-Agrawala message complexity. The Ricart-Agrawala algorithm requires a process entering its critical section to send a request to all other `N−1` processes and receive a reply from each. For `N = 12` processes, how many total messages (requests + replies) does **one** critical-section entry require?

A. 11
B. 12
C. 22
D. 24

<details>
<summary>Answer</summary>

**C — 22.** Requests: `11`. Replies: `11`. Total: `11 + 11 = 22`.

</details>

**16.** Centralized vs. Ricart-Agrawala message savings. A centralized mutual-exclusion coordinator needs only 3 messages per critical-section entry (request, grant, release) regardless of `N`. Compared to Ricart-Agrawala's 22 messages for `N = 12` (MCQ 15), how many fewer messages does the centralized approach use?

A. 16
B. 19
C. 21
D. 22

<details>
<summary>Answer</summary>

**B — 19.** `22 − 3 = 19` fewer messages. The trade-off: the centralized approach is far cheaper per entry, but the coordinator is a single point of failure and a potential bottleneck — exactly what Ricart-Agrawala's fully decentralized (but message-heavy) design avoids.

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

**C — t = 5 s.** The convergence bound is the system's own stated guarantee — reads before `t = 5s` might or might not see the write (no guarantee either way), but at `t = 5s` and beyond, every replica is guaranteed to have converged.

</details>

**18.** Monotonic reads — version enforcement. A client with "monotonic reads" guarantees reads version `7` from replica A, then its next read is routed to replica B, which currently only has version `5` locally. Under a correct monotonic-reads implementation, what version must the client's second read actually return?

A. Version 5 (B's current local version)
B. Version 7 or newer (enforced, even if it means waiting or rerouting)
C. Version 6 (an average)
D. The read always fails in this situation

<details>
<summary>Answer</summary>

**B.** Monotonic reads is a **client-observed** guarantee: the system must ensure the client never sees an older version than one it has already seen. If B hasn't caught up, the system must either delay the read until B replicates up to version 7, or route the request elsewhere — it can never just hand back B's stale version 5.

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

**B — 3.** Need `R > N − W = 5 − 3 = 2`, so the smallest integer satisfying `R > 2` is `R = 3`.

</details>

**20.** Quorum availability during a partition — writes. `N = 5`, `W = 3`, `R = 3` (satisfying `R+W > N`, since `3+3=6>5`). A network partition splits the replicas into a group of 3 and a group of 2. Which group(s), if any, can still process **writes** (needing 3 reachable replicas)?

A. Only the group of 3
B. Only the group of 2
C. Both groups
D. Neither group

<details>
<summary>Answer</summary>

**A — only the group of 3.** The group of 2 can't reach the write quorum of 3; the group of 3 exactly meets it.

</details>

**21.** Quorum availability during a partition — reads. Using the same `N=5, R=3, W=3` setup and partition (groups of 3 and 2), which group(s) can process **reads** (needing 3 reachable replicas)?

A. Only the group of 3
B. Only the group of 2
C. Both groups
D. Neither group

<details>
<summary>Answer</summary>

**A — only the group of 3.** Same reasoning as MCQ 20: the minority side (2 replicas) can do neither reads nor writes here, while the majority side (3 replicas) can do both — this specific `R=W=3` choice behaves like a CP system during a partition.

</details>

**22.** Read-optimized quorum trade-off. A system with `N = 7` replicas prioritizes fast reads, setting `R = 1`. What is the minimum `W` needed to still satisfy `R + W > N`?

A. 5
B. 6
C. 7
D. 4

<details>
<summary>Answer</summary>

**C — 7.** Need `W > N − R = 7 − 1 = 6`, so `W ≥ 7` — meaning **every** replica must acknowledge a write. This is the classic read/write quorum trade-off: pushing `R` down to its minimum (1) forces `W` up to its maximum (`N`), making reads cheap but writes maximally expensive.

</details>

**23.** Replication factor storage cost. A distributed store with replication factor `RF = 3` holds 25 TB of unique (logical) data. How much total physical storage does this consume?

A. 25 TB
B. 50 TB
C. 75 TB
D. 100 TB

<details>
<summary>Answer</summary>

**C — 75 TB.** `25 × 3 = 75` TB.

</details>

**24.** Read-repair data transfer. During a read-repair, a coordinator finds that 1 of 3 replicas in the read quorum returned stale data, with a 200 MB difference from the correct value. How much data must be transferred to repair that one stale replica?

A. 67 MB
B. 100 MB
C. 200 MB
D. 600 MB

<details>
<summary>Answer</summary>

**C — 200 MB.** The repair only needs to bring the one stale replica up to date with the 200 MB of missing/changed data — the other (already-correct) replicas need no transfer.

</details>

**25.** Guaranteed quorum overlap. With `N = 9` replicas, `W = 5`, `R = 5`, confirm `R+W>N` holds, and determine the **minimum guaranteed overlap** between any write quorum and any read quorum.

A. Always overlap by at least 1
B. Could fail to overlap entirely
C. Always overlap by at least 2
D. Overlap only guaranteed if R = W exactly

<details>
<summary>Answer</summary>

**A.** `5 + 5 = 10 > 9`, satisfying the rule. Minimum guaranteed overlap `= R + W − N = 10 − 9 = 1` (by the pigeonhole principle: any 5-element and 5-element subset of a 9-element set must share at least 1 element). This 1-replica overlap is exactly what guarantees a read quorum always sees the most recent committed write.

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

**B — 4.** Majority of 7: `⌊7/2⌋ + 1 = 3 + 1 = 4`.

</details>

**27.** Paxos fault tolerance. With 7 acceptors (requiring a majority of 4, from MCQ 26), how many acceptor failures can the system tolerate while still being able to reach consensus?

A. 2
B. 3
C. 4
D. 6

<details>
<summary>Answer</summary>

**B — 3.** `7 − 4 = 3` failures still leave exactly `4` acceptors available — just enough for a majority. This matches the general rule `N = 2f + 1` (tolerating `f` failures needs `N ≥ 2f+1`): for `N=7`, `f = (7−1)/2 = 3`.

</details>

**28.** Raft leader election — minimum votes. A Raft cluster has 5 nodes. What is the minimum number of votes (including the candidate's own) needed to become leader?

A. 2
B. 3
C. 4
D. 5

<details>
<summary>Answer</summary>

**B — 3.** Majority of 5: `⌊5/2⌋ + 1 = 2 + 1 = 3`.

</details>

**29.** Raft split-vote scenario. In a 6-node Raft cluster, an election splits votes `3–3` between two candidates. How many votes would either candidate have needed to win outright, and what happens given this split?

A. Needed 4 votes; split fails, a new election term begins
B. Needed 3 votes; the candidate with 3 wins
C. Needed 4 votes; tie broken by lowest node ID
D. Needed 3 votes; an automatic runoff occurs immediately

<details>
<summary>Answer</summary>

**A.** Majority of 6: `⌊6/2⌋ + 1 = 3 + 1 = 4`. Neither candidate reaches 4 with a `3–3` split, so the election fails and times out, triggering a new term with randomized election timeouts (Raft's mechanism for breaking repeated ties). This exact scenario is why Raft deployments conventionally use an **odd** number of nodes — an even-sized cluster is structurally more prone to tied elections like this one.

</details>

**30.** Byzantine Fault Tolerance — minimum cluster size. A BFT system must tolerate up to `f` Byzantine (arbitrarily faulty) nodes, requiring `N ≥ 3f + 1`. To tolerate `f = 3` Byzantine failures, what is the minimum `N`?

A. 7
B. 9
C. 10
D. 13

<details>
<summary>Answer</summary>

**C — 10.** `N ≥ 3(3) + 1 = 10`.

</details>

**31.** BFT message complexity. A simplified BFT protocol requires each of `N` nodes to broadcast to all other `N−1` nodes during each of 2 communication phases (e.g., prepare and commit). For `N = 10`, approximately how many total messages are sent in one consensus round?

A. 90
B. 100
C. 180
D. 200

<details>
<summary>Answer</summary>

**C — 180.** Per phase: `10 × 9 = 90` messages. Two phases: `90 × 2 = 180`. This `O(N²)`-per-phase cost is exactly why classical BFT protocols (like PBFT) scale poorly to very large clusters compared to crash-fault-tolerant protocols like Raft.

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

**C — 16.** Phase 1: `4 + 4 = 8`. Phase 2: `4 + 4 = 8`. Total: `8 + 8 = 16`.

</details>

**33.** 2PC vs. 3PC message count. Three-Phase Commit adds an extra "pre-commit" round on top of 2PC: coordinator sends pre-commit to all 4 participants (4 messages) and each acks (4 messages) — 8 more messages than 2PC's 16 (from MCQ 32). What is 3PC's total message count for the same 4-participant transaction?

A. 16
B. 20
C. 24
D. 32

<details>
<summary>Answer</summary>

**C — 24.** `16 (2PC) + 8 (extra pre-commit round) = 24`. 3PC trades this extra communication round for avoiding 2PC's indefinite-blocking failure mode.

</details>

**34.** Saga compensating transactions. A Saga-based transaction has 5 sequential steps, each with its own compensating (rollback) action. Step 4 fails (before completing). How many compensating actions must run to undo the already-completed steps?

A. 2
B. 3
C. 4
D. 5

<details>
<summary>Answer</summary>

**B — 3.** Steps 1, 2, and 3 completed and must each be compensated; step 4 failed before completing (nothing to undo there) and step 5 never ran.

</details>

**35.** 2PC timeout and retry overhead. A 2PC coordinator times out waiting for a vote from an unresponsive participant after 5 seconds, then retries the prepare message up to 2 more times (same 5-second timeout each) before giving up and aborting. What is the maximum total time spent before aborting?

A. 5 s
B. 10 s
C. 15 s
D. 20 s

<details>
<summary>Answer</summary>

**C — 15 s.** `3 total attempts (1 initial + 2 retries) × 5 s each = 15 s`.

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

**C — 6 s.** `3 missed heartbeats × 2 s interval = 6 s`.

</details>

**37.** Failure-detector false positives. A network has occasional message delays of up to 1.5 seconds. A failure detector uses a 1-second heartbeat interval and declares failure after just 1 missed heartbeat (1-second timeout). Given the network's delay characteristics, is this detector prone to false positives?

A. Yes — the network's worst-case delay (1.5 s) exceeds the timeout (1 s)
B. No — a 1-second timeout matched to a 1-second interval is always safe
C. Yes, but only once 2 heartbeats are missed
D. No — timeouts are unrelated to network delay

<details>
<summary>Answer</summary>

**A.** Since a perfectly healthy heartbeat could legitimately arrive up to 1.5 s late (just network delay, not failure), but the detector gives up after only 1 s, a merely-delayed heartbeat can trigger a false failure declaration. The timeout should be set comfortably above the worst-case expected delay, not below it.

</details>

**38.** Checkpointing overhead. A job takes 100 minutes of pure computation, split into 5 checkpoint intervals of 20 minutes each; each checkpoint write adds 1 minute of overhead. What is the total wall-clock time for a successful, failure-free run including all checkpoint overhead?

A. 100 min
B. 101 min
C. 105 min
D. 110 min

<details>
<summary>Answer</summary>

**C — 105 min.** `100 (computation) + 5 checkpoints × 1 min each = 100 + 5 = 105` min.

</details>

**39.** Checkpoint recovery redo cost. Using the same job (checkpoints every 20 minutes of computation), a failure occurs at the 73-minute computation mark. The job restarts from the last completed checkpoint (at 60 minutes). How many minutes of computation must be redone?

A. 7
B. 13
C. 20
D. 33

<details>
<summary>Answer</summary>

**B — 13 min.** Last completed checkpoint: `60` min (the next one, at `80` min, hadn't been reached). Redo: `73 − 60 = 13` min.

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

**C — ≈200,000.** With evenly-spaced consistent hashing, adding the `n`-th node redistributes roughly `total / n` keys to it: `1,000,000 / 5 = 200,000`. Crucially, only this one new node's share needs to move — the other ~800,000 keys stay exactly where they were.

</details>

**41.** Consistent hashing vs. naive mod-N hashing. Using naive `hash(key) mod N` partitioning, changing `N` from 4 to 5 remaps nearly **all** keys (since almost no key's `mod` result survives the change). Compare this to consistent hashing's ~200,000 keys moved (MCQ 40), out of 1,000,000 total.

A. ~1,000,000 (≈100%) move under naive mod-N vs. ~200,000 (20%) under consistent hashing
B. ~250,000 move under naive mod-N vs. ~200,000 under consistent hashing
C. ~800,000 move under naive mod-N vs. ~200,000 under consistent hashing
D. Both approaches move the same ~200,000 keys

<details>
<summary>Answer</summary>

**A.** Naive mod-N hashing has no structural reason for a key's assignment to survive a change in `N` — essentially the **entire** dataset (~1,000,000 keys) must be reshuffled. This massive difference (reshuffle nearly everything vs. reshuffle ~1/5) is the entire reason consistent hashing exists.

</details>

**42.** Virtual nodes and average load. A ring uses 100 virtual nodes per physical node, across 8 physical nodes (800 virtual nodes total), holding 1,000,000 keys. On average, how many keys does each **physical** node hold?

A. 100,000
B. 125,000
C. 150,000
D. 200,000

<details>
<summary>Answer</summary>

**B — 125,000.** `1,000,000 / 8 physical nodes = 125,000`. Virtual nodes improve the *evenness* of distribution (reducing variance across physical nodes) — they don't change this average, which depends only on physical node count.

</details>

**43.** Block replication storage (GFS/HDFS-style). A distributed file system uses 128 MB blocks with replication factor 3. A 1 GB file (1,024 MB) is stored. How many blocks does it split into, and how much total physical storage (including replication) does it consume?

A. 8 blocks; 3 GB
B. 8 blocks; 1 GB
C. 9 blocks; 3.375 GB
D. 8 blocks; 2 GB

<details>
<summary>Answer</summary>

**A.** Blocks: `1,024 / 128 = 8` (divides evenly, no rounding needed). Physical storage: `8 blocks × 128 MB × 3 replicas = 3,072 MB = 3 GB`.

</details>

**44.** Range-based sharding lookup. A table is range-sharded by `customer_id` into 10 shards, each covering an equal range of 100,000 IDs (shard 0: `0–99,999`, shard 1: `100,000–199,999`, etc.). Which shard holds a new customer with `ID = 350,750`?

A. shard 2
B. shard 3
C. shard 4
D. shard 5

<details>
<summary>Answer</summary>

**B — shard 3.** `⌊350,750 / 100,000⌋ = ⌊3.5075⌋ = 3` → shard 3 covers `300,000–399,999`, which contains `350,750`.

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

**C — 5×.** `Speedup_max = 1 / (1 − P) = 1 / 0.2 = 5`.

</details>

**46.** Amdahl's Law — finite processors. Using the same 80%-parallelizable program, what is the speedup with exactly 10 processors? `Speedup = 1 / ((1−P) + P/N)`.

A. 2.86×
B. 3.57×
C. 4.00×
D. 5.00×

<details>
<summary>Answer</summary>

**B — 3.57×.** `1 / (0.2 + 0.8/10) = 1 / (0.2 + 0.08) = 1 / 0.28 ≈ 3.57`. Notice this is already most of the way to the infinite-processor limit (5×, MCQ 45) — Amdahl's Law shows that returns from adding processors diminish quickly once the sequential fraction starts to dominate.

</details>

**47.** Gustafson's Law — scaled speedup. Using Gustafson's Law, `Scaled Speedup = N − (1−P)×(N−1)`, for the same 80%-parallelizable workload with `N = 10` processors, what is the scaled speedup?

A. 3.57×
B. 5×
C. 8.2×
D. 10×

<details>
<summary>Answer</summary>

**C — 8.2×.** `10 − 0.2 × (10−1) = 10 − 0.2×9 = 10 − 1.8 = 8.2`. Gustafson's Law assumes the **problem size grows** with the number of processors (rather than staying fixed, as Amdahl's Law assumes) — which is why it gives a far more optimistic number (8.2×) than Amdahl's Law (3.57×, MCQ 46) for the identical 80%/N=10 inputs.

</details>

**48.** MapReduce task waves. A MapReduce job has 500 input splits, processed by a cluster with 50 mapper slots (1 split per slot at a time). How many "waves" of map tasks are needed?

A. 5
B. 10
C. 25
D. 50

<details>
<summary>Answer</summary>

**B — 10.** `500 / 50 = 10` waves.

</details>

**49.** Horizontal scaling for increased load. A service currently handles 10,000 req/s across 4 equal nodes. Load increases to 25,000 req/s, and each node's max capacity is 3,000 req/s. What is the minimum number of nodes needed?

A. 7
B. 8
C. 9
D. 10

<details>
<summary>Answer</summary>

**C — 9.** `⌈25,000 / 3,000⌉ = ⌈8.33⌉ = 9`.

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

**A.** `35 s > 30 s` window: rejected, exceeding the allowed window by `35 − 30 = 5` s.

</details>

**51.** Sybil attack economics. A P2P network requires $50 of proof-of-work to create a new identity (Sybil resistance). An attacker wants fake identities to make up 60% of a network that currently has 1,000 real nodes. If `X` is the number of fake nodes needed so that `X / (1,000 + X) = 0.60`, approximately how many fake nodes are needed, and what is the total attack cost?

A. 1,500 fake nodes; $75,000
B. 600 fake nodes; $30,000
C. 1,000 fake nodes; $50,000
D. 1,500 fake nodes; $60,000

<details>
<summary>Answer</summary>

**A.** Solve `X = 0.6(1,000 + X)` → `X = 600 + 0.6X` → `0.4X = 600` → `X = 1,500`. Cost: `1,500 × $50 = $75,000`. Check: `1,500 / (1,000+1,500) = 1,500/2,500 = 0.60`. ✓. This is exactly the point of proof-of-work-based identity costs: they turn a Sybil attack from "free" into a large, quantifiable dollar cost.

</details>
