# Operating Systems — MCQ Quiz (Numerical)

> Open in **Markdown preview** (`Ctrl+Shift+V` in VS Code) so answers stay hidden until clicked.
>
> Original questions, modeled on recurring UGC NET/GATE/university-exam numerical patterns (disk-scheduling seek times, page-replacement fault counts, CPU-scheduling waiting/turnaround times, Banker's algorithm safety checks) — not claimed citations to specific papers. Modules with little genuine numerical content (OS structure/types, synchronization-problem definitions, access-control models) are flagged with a coverage note rather than padded with filler.

---

## Module 1: OS Fundamentals

**1.** A system uses 32-bit addressing. What is the maximum memory it can address?

A. 4 GB
B. 2 GB
C. 8 GB
D. 16 GB

<details><summary>Answer</summary>

**A — 4 GB.** `2³² bytes = 4,294,967,296 bytes = 4 GB`.

</details>

**2.** How many bits are needed to address 1 GB of memory (2³⁰ bytes)?

A. 20
B. 30
C. 32
D. 64

<details><summary>Answer</summary>

**B — 30.** `1 GB = 2³⁰ bytes`, so 30 address bits exactly cover it.

</details>

**3.** A system performs 1,000 system calls per second; each incurs a mode-switch overhead of 3 microseconds. What percentage of 1 second is spent purely on this overhead?

A. 0.3%
B. 3%
C. 30%
D. 0.03%

<details><summary>Answer</summary>

**A — 0.3%.** `1,000 × 3 μs = 3,000 μs = 0.003 s = 0.3%` of 1 second.

</details>

**4.** A 64-bit OS's theoretical address space is 2⁶⁴ bytes. Which of these is the closest order-of-magnitude estimate?

A. ≈1.8 × 10¹⁹ bytes (≈16 exabytes)
B. ≈1.8 × 10¹² bytes (≈1.8 terabytes)
C. ≈4.3 × 10⁹ bytes (≈4 GB)
D. ≈1.8 × 10²⁵ bytes

<details><summary>Answer</summary>

**A.** `2⁶⁴ ≈ 1.8446 × 10¹⁹ bytes ≈ 16 exabytes`. (Contrast with 32-bit's `2³² ≈ 4.3 × 10⁹` bytes — a 2³² = ~4.3-billion-fold jump.)

*Coverage note: OS types (batch/time-sharing/distributed/real-time), system-call purpose, and OS structuring styles (monolithic/microkernel/layered) are conceptual distinctions, not calculations — not padded here.*

</details>

---

## Module 2: Processes

**5.** A system uses round-robin with time quantum = 5 ms; each context switch costs 0.5 ms. What fraction of CPU time is "wasted" on switching overhead per quantum cycle (switch time ÷ (quantum + switch time))?

A. 9.1%
B. 5%
C. 10%
D. 0.5%

<details><summary>Answer</summary>

**A — ≈9.1%.** `0.5 / (5 + 0.5) = 0.5/5.5 ≈ 0.0909 ≈ 9.1%`.

</details>

**6.** Using Amdahl's Law: 80% of a program is parallelizable, run across 4 cores. What is the maximum theoretical speedup?

A. 2.5
B. 4
C. 1.25
D. 5

<details><summary>Answer</summary>

**A — 2.5.** `Speedup = 1 / ((1−0.8) + 0.8/4) = 1 / (0.2 + 0.2) = 1/0.4 = 2.5`.

</details>

**7.** Each PCB (process control block) occupies 200 bytes. With 500 active processes, how much total memory is used for PCBs?

A. 100 KB
B. 50 KB
C. 200 KB
D. 10 KB

<details><summary>Answer</summary>

**A — 100 KB.** `200 bytes × 500 = 100,000 bytes = 100 KB`.

</details>

**8.** Process creation takes 1,800 μs; thread creation takes 200 μs. In the time it takes to create 1 process, how many threads could instead be created?

A. 9
B. 6
C. 18
D. 3.6

<details><summary>Answer</summary>

**A — 9.** `1,800 / 200 = 9`.

</details>

**9.** A system handles 10,000 context switches/sec, each taking 50 μs. What total fraction of 1 second (1,000,000 μs) is consumed by context switching alone?

A. 50%
B. 5%
C. 0.5%
D. 25%

<details><summary>Answer</summary>

**A — 50%.** `10,000 × 50 μs = 500,000 μs = 0.5 s = 50%` of 1 second — illustrating why time-quantum size is a real performance lever, not just a theoretical parameter.

</details>

---

## Module 3: CPU Scheduling

**10.** Processes (all arrive at t=0): P1(burst 5), P2(burst 3), P3(burst 8), run **FCFS** in order P1→P2→P3. What is the average waiting time?

A. 4.33 ms
B. 5 ms
C. 4 ms
D. 3.67 ms

<details><summary>Answer</summary>

**A — 4.33 ms.** Waiting: P1=0, P2=5, P3=8. Average `= (0+5+8)/3 = 13/3 ≈ 4.33 ms`.

</details>

**11.** Same 3 processes, but using **SJF (non-preemptive)**: order becomes P2(3)→P1(5)→P3(8). What is the average waiting time?

A. 3.67 ms
B. 4.33 ms
C. 5 ms
D. 3 ms

<details><summary>Answer</summary>

**A — 3.67 ms.** Waiting: P2=0, P1=3, P3=8. Average `= (0+3+8)/3 = 11/3 ≈ 3.67 ms` — lower than FCFS's 4.33 ms, as SJF minimizes average waiting time.

</details>

**12.** Processes P1(burst 5), P2(burst 4), P3(burst 2), all arrive at t=0, run **Round Robin, quantum=2**. What is the average waiting time?

A. 5.33 ms
B. 4.67 ms
C. 6 ms
D. 5 ms

<details><summary>Answer</summary>

**A — 5.33 ms.** Trace: `[0-2]P1(rem3) [2-4]P2(rem2) [4-6]P3(done,t=6) [6-8]P1(rem1) [8-10]P2(done,t=10) [10-11]P1(done,t=11)`.
Completion: P3=6, P2=10, P1=11. Turnaround (arrival=0): P1=11, P2=10, P3=6. Waiting = turnaround − burst: P1=6, P2=6, P3=4.
Average `= (6+6+4)/3 = 16/3 ≈ 5.33 ms`.

</details>

**13.** Using the same Round Robin trace from MCQ 12, what is the **average response time** (time of first CPU allocation − arrival)?

A. 2 ms
B. 3 ms
C. 2.67 ms
D. 1.33 ms

<details><summary>Answer</summary>

**A — 2 ms.** First allocation: P1 at t=0, P2 at t=2, P3 at t=4. Response times: 0, 2, 4. Average `= (0+2+4)/3 = 2 ms`.

</details>

**14.** Priority scheduling (non-preemptive, lower number = higher priority), all arrive at t=0: P1(burst 10, priority 3), P2(burst 1, priority 1), P3(burst 2, priority 2), P4(burst 1, priority 4). What is the average waiting time?

A. 4.25 ms
B. 5 ms
C. 4 ms
D. 3.75 ms

<details><summary>Answer</summary>

**A — 4.25 ms.** Run order by priority: P2→P3→P1→P4. Waiting: P2=0, P3=1, P1=3, P4=13. Average `= (0+1+3+13)/4 = 17/4 = 4.25 ms`.

</details>

**15.** The CPU completes 120 processes in 2 minutes. What is the throughput (processes/sec)?

A. 1/sec
B. 2/sec
C. 0.5/sec
D. 60/sec

<details><summary>Answer</summary>

**A — 1/sec.** `120 processes / 120 sec = 1 process/sec`.

</details>

**16.** A process arrives at t=2, has burst time 5, and completes at t=10. What are its turnaround time and waiting time?

A. Turnaround=8, Waiting=3
B. Turnaround=10, Waiting=5
C. Turnaround=8, Waiting=5
D. Turnaround=5, Waiting=3

<details><summary>Answer</summary>

**A.** Turnaround `= completion − arrival = 10 − 2 = 8`. Waiting `= turnaround − burst = 8 − 5 = 3`.

</details>

**17.** FCFS "convoy effect": P1(burst 20), P2(burst 1), P3(burst 1), P4(burst 1), all arrive at t=0, run in that order. What is the average waiting time?

A. 15.75 ms
B. 10 ms
C. 5 ms
D. 20.75 ms

<details><summary>Answer</summary>

**A — 15.75 ms.** Waiting: P1=0, P2=20, P3=21, P4=22. Average `= (0+20+21+22)/4 = 63/4 = 15.75 ms` — the short P2–P4 are stuck behind the long P1 (the convoy effect), versus just 1.5 ms average if run shortest-first.

</details>

**18.** Two periodic tasks for Rate Monotonic Scheduling: T1(period 10, execution 3), T2(period 20, execution 5). What is the total CPU utilization U?

A. 0.55
B. 0.3
C. 0.25
D. 0.828

<details><summary>Answer</summary>

**A — 0.55.** `U = 3/10 + 5/20 = 0.3 + 0.25 = 0.55`. (The RM schedulability bound for n=2 tasks is `2(2^0.5−1) ≈ 0.828`; since `0.55 < 0.828`, this task set is schedulable under RM.)

</details>

**19.** SRTF (preemptive SJF): P1(arrival 0, burst 8), P2(arrival 1, burst 4), P3(arrival 2, burst 9), P4(arrival 3, burst 5). What is P2's turnaround time?

A. 4 ms
B. 5 ms
C. 6 ms
D. 3 ms

<details><summary>Answer</summary>

**A — 4 ms.** Full trace: `[0-1]P1(rem7)`; P2 arrives(rem4)→shortest, runs `[1-5]` to completion (rem reaches 0 at t=5, since P3/P4 arriving at t=2,3 never have a smaller remaining time than P2's shrinking 3→2→1→0). P2 completes at t=5. Turnaround `= completion − arrival = 5 − 1 = 4 ms`.
(Continuing: P4 — shortest of remaining {P1=7,P3=9,P4=5} — runs `[5-10]`; then P1 `[10-17]`; then P3 `[17-26]`.)

</details>

---

## Module 4: Process Synchronization

**20.** A counting semaphore S starts at 2. Sequence: P1 `wait(S)` → P2 `wait(S)` → P3 `wait(S)` (blocks, S=0) → P1 `signal(S)` (P3 unblocks and proceeds) → P2 `signal(S)`. What is the final value of S?

A. 1
B. 0
C. 2
D. −1

<details><summary>Answer</summary>

**A — 1.** S: 2→1(P1 wait)→0(P2 wait)→[P3 blocks, S stays 0]→1(P1 signal; P3 immediately consumes this, S returns to 0)→1(P2 signal). Final S = 1.

</details>

**21.** A bounded buffer (capacity 10) currently holds 7 items. The producer attempts to add 4 more items one at a time, blocking once full. How many of the 4 items actually get added before the producer blocks?

A. 3
B. 4
C. 2
D. 10

<details><summary>Answer</summary>

**A — 3.** Available space `= 10 − 7 = 3`. Only 3 of the 4 attempted items fit before the buffer (now full at 10/10) blocks the 4th.

</details>

**22.** 5 dining philosophers, 5 forks, each picks up their LEFT fork simultaneously. How many forks remain available for anyone to pick up as a RIGHT fork?

A. 0
B. 1
C. 2
D. 5

<details><summary>Answer</summary>

**A — 0.** All 5 forks are taken as "left" forks by their respective philosophers — none remain, so every philosopher is stuck waiting for their right fork: a complete deadlock.

</details>

**23.** A trace shows 8 `lock()` calls and 6 `unlock()` calls on a single binary mutex (each lock needs a matching unlock before the next waiter proceeds). How many lock attempts remain blocked?

A. 2
B. 0
C. 6
D. 8

<details><summary>Answer</summary>

**A — 2.** `8 − 6 = 2` excess lock attempts have no matching unlock yet, so 2 remain blocked.

</details>

**24.** Acquiring+releasing a semaphore costs 50 μs combined. A critical section is entered 10,000 times/sec. What percentage of 1 second is consumed by synchronization overhead alone?

A. 50%
B. 5%
C. 0.5%
D. 25%

<details><summary>Answer</summary>

**A — 50%.** `10,000 × 50 μs = 500,000 μs = 0.5 s = 50%` of 1 second — a concrete illustration of how synchronization overhead can dominate at high contention/frequency.

*Coverage note: Peterson's solution and monitors are specified as conceptual/pseudocode mechanisms in the syllabus — they're reasoned about, not calculated, so no numerical questions are added for those specifically beyond the trace-style questions above.*

</details>

---

## Module 5: Deadlocks

**25.** Banker's algorithm (single resource type), Available=3: Max=[P0:7, P1:5, P2:6], Allocation=[P0:2, P1:3, P2:2] (so Need=[P0:5, P1:2, P2:4]). What is a valid safe sequence?

A. P1, P0, P2
B. P0, P1, P2
C. P2, P1, P0
D. No safe sequence exists

<details><summary>Answer</summary>

**A — P1, P0, P2.** Avail=3: P1 (need 2≤3) runs, releases alloc 3 → avail=3+3=6. P0 (need 5≤6) runs, releases alloc 2 → avail=6+2=8. P2 (need 4≤8) runs, releases alloc 2 → avail=8+2=10. All complete — safe.

</details>

**26.** Using the same data as MCQ 25, what is the total number of resource instances in the system (Available after all processes finish, which equals total resources)?

A. 10
B. 9
C. 8
D. 7

<details><summary>Answer</summary>

**A — 10.** Total = Available + ΣAllocation = `3 + (2+3+2) = 3+7 = 10`. (Confirmed by the final Available=10 reached in MCQ 25's trace.)

</details>

**27.** A resource allocation graph (single-instance resource types) has a cycle: P1→R1→P2→R2→P1. How many processes are involved in this deadlock?

A. 2
B. 3
C. 1
D. 4

<details><summary>Answer</summary>

**A — 2.** P1 and P2. With single-instance resources, a cycle in the RAG is both necessary and sufficient for deadlock.

</details>

**28.** Using the formula `Σ(max_i − 1) + 1`, what is the minimum number of total resource instances needed to guarantee deadlock-freedom for 3 processes, each with a maximum need of 4 instances of one resource type?

A. 10
B. 12
C. 9
D. 4

<details><summary>Answer</summary>

**A — 10.** `3 × (4−1) + 1 = 3×3 + 1 = 10`.

</details>

**29.** Deadlock detection (multiple instances, single resource type): Available=2, Allocation=[P0:1, P1:2, P2:1], Request=[P0:1, P1:0, P2:2]. Is the system in deadlock?

A. No — all processes can complete
B. Yes — P2 is deadlocked
C. Yes — all three are deadlocked
D. Cannot be determined from this data

<details><summary>Answer</summary>

**A — No.** Avail=2: P1 (request 0 ≤ 2) runs, releases alloc 2 → avail=2+2=4. P0 (request 1 ≤ 4) runs, releases alloc 1 → avail=4+1=5. P2 (request 2 ≤ 5) runs, releases alloc 1 → avail=5+1=6. All processes finish — no deadlock.

</details>

---

## Module 6: Memory Management

**30.** Fixed partitions of 100 KB, 200 KB, 300 KB hold processes of 80 KB, 150 KB, 250 KB (best-fit assignment). What is the total internal fragmentation?

A. 120 KB
B. 100 KB
C. 150 KB
D. 70 KB

<details><summary>Answer</summary>

**A — 120 KB.** 80KB→100KB partition: frag=20KB. 150KB→200KB: frag=50KB. 250KB→300KB: frag=50KB. Total `= 20+50+50 = 120 KB`.

</details>

**31.** A 32-bit logical address uses a 4 KB page size. How many bits form the page number, and how many pages exist in total?

A. 20 bits; 1,048,576 pages
B. 12 bits; 4,096 pages
C. 20 bits; 4,096 pages
D. 32 bits; 2³² pages

<details><summary>Answer</summary>

**A.** Offset bits `= log₂(4096) = 12`. Page-number bits `= 32 − 12 = 20`. Number of pages `= 2²⁰ = 1,048,576`.

</details>

**32.** With a 20-bit page number (2²⁰ page-table entries) and each PTE = 4 bytes, what is the page table's total size?

A. 4 MB
B. 1 MB
C. 2 MB
D. 8 MB

<details><summary>Answer</summary>

**A — 4 MB.** `2²⁰ entries × 4 bytes = 4,194,304 bytes = 4 MB`.

</details>

**33.** Logical address = 8,272 (decimal), page size = 4,096 bytes. What are the page number and offset?

A. Page 2, offset 80
B. Page 8, offset 80
C. Page 2, offset 8,272
D. Page 1, offset 4,176

<details><summary>Answer</summary>

**A.** Page number `= ⌊8272 / 4096⌋ = 2` (since `2×4096=8192 ≤ 8272 < 3×4096=12288`). Offset `= 8272 − 8192 = 80`.

</details>

**34.** A memory pool has scattered free blocks of 100, 90, 80, and 60 KB (total free = 330 KB). A request for 150 KB arrives. Can it be satisfied?

A. No — the largest contiguous free block is only 100 KB, less than 150 KB (external fragmentation)
B. Yes, since total free (330 KB) exceeds 150 KB
C. No, because total free (330 KB) is less than 150 KB
D. Yes, using the 100 KB block alone

<details><summary>Answer</summary>

**A.** Even though total free memory (330 KB) comfortably exceeds the request, no single block is ≥150 KB — the largest is 100 KB. This is exactly how external fragmentation causes allocation failure despite sufficient aggregate free space.

</details>

**35.** A 2-level page table for a 32-bit address space uses a 4 KB page size, splitting the remaining 20 bits evenly (10+10) across the two levels. How many entries does each level have, and how many offset bits are used?

A. 1,024 entries per level; 12 offset bits
B. 1,024 entries per level; 20 offset bits
C. 2,048 entries per level; 12 offset bits
D. 1,048,576 entries per level; 12 offset bits

<details><summary>Answer</summary>

**A.** Each 10-bit index selects among `2¹⁰ = 1,024` entries. Offset bits `= 32 − 20 = 12` (matching the 4 KB page size).

</details>

---

## Module 7: Virtual Memory

**36.** Reference string `1,2,3,4,1,2,5,1,2,3,4,5` with **FIFO**, 3 frames. How many page faults occur?

A. 9
B. 7
C. 10
D. 12

<details><summary>Answer</summary>

**A — 9.** Trace (Q = FIFO queue): `1→F[1] 2→F[1,2] 3→F[1,2,3] 4→F,evict1[2,3,4] 1→F,evict2[3,4,1] 2→F,evict3[4,1,2] 5→F,evict4[1,2,5] 1→HIT 2→HIT 3→F,evict1[2,5,3] 4→F,evict2[5,3,4] 5→HIT`. Faults at positions 1,2,3,4,5,6,7,10,11 = **9 faults**, 3 hits.

</details>

**37.** Same reference string, **FIFO with 4 frames** instead of 3. How many page faults occur, and does this illustrate Belady's anomaly?

A. 10 faults — yes, more frames caused MORE faults (the anomaly)
B. 8 faults — no anomaly
C. 9 faults — same as the 3-frame case, no anomaly
D. 12 faults — yes, anomaly

<details><summary>Answer</summary>

**A.** Trace: `1,2,3,4` all fault (frames fill: 4 faults) `1,2` hit `5→F,evict1[2,3,4,5]` `1→F,evict2[3,4,5,1]` `2→F,evict3[4,5,1,2]` `3→F,evict4[5,1,2,3]` `4→F,evict5[1,2,3,4]` `5→F,evict1[2,3,4,5]`. Faults = 4 (initial) + 6 (the rest) = **10 faults** — more than the 9 faults with only 3 frames, which is exactly Belady's anomaly (more frames producing worse FIFO performance for this specific reference string).

</details>

**38.** Same reference string, **LRU with 3 frames**. How many page faults occur, and how does it compare to FIFO's 9 faults (MCQ 36)?

A. 10 faults — LRU performs *worse* than FIFO for this string
B. 9 faults — same as FIFO
C. 7 faults — LRU is better here
D. 12 faults

<details><summary>Answer</summary>

**A.** Full LRU trace (recency list, most-recent last): `1→F[1]` `2→F[1,2]` `3→F[1,2,3]` `4→F,evict1(LRU)[2,3,4]` `1→F,evict2[3,4,1]` `2→F,evict3[4,1,2]` `5→F,evict4[1,2,5]` `1→HIT,recency[2,5,1]` `2→HIT,recency[5,1,2]` `3→F,evict5[1,2,3]` `4→F,evict1[2,3,4]` `5→F,evict2[3,4,5]`. Faults at positions 1,2,3,4,5,6,7,10,11,12 = **10 faults**, only 2 hits — one more fault than FIFO, showing neither algorithm strictly dominates the other; performance is reference-string-dependent.

</details>

**39.** Same reference string, **Optimal (Belady's) algorithm with 3 frames** (evict the page used farthest in the future, or never again). What is the minimum achievable number of page faults?

A. 7
B. 8
C. 9
D. 10

<details><summary>Answer</summary>

**A — 7.** Full trace: `1,2,3,4` fault (4). `1,2` hit (future uses: 1 next at pos5/soon, 2 at pos6, 3 at pos10 → evict 3). `5` faults, evict 4 (next needed pos11, farther than 1's pos8 or 2's pos9) (5). `1,2` hit. `3` faults — 1 and 2 are both never used again, so evict either (6). `4` faults, evict whichever of the remaining never-reused pages (7). `5` hits (already resident). Total faults = 7 — provably the minimum possible, lower than both FIFO (9) and LRU (10) for this exact string.

</details>

**40.** TLB hit ratio = 90%, TLB access time = 20 ns, memory access time = 100 ns. What is the effective access time (EAT)?

A. 130 ns
B. 120 ns
C. 140 ns
D. 110 ns

<details><summary>Answer</summary>

**A — 130 ns.** `EAT = 0.9×(20+100) + 0.1×(20+100+100) = 0.9×120 + 0.1×220 = 108 + 22 = 130 ns`.

</details>

**41.** Page fault rate = 0.1% (0.001), memory access time = 100 ns, page fault service time = 8 ms (8,000,000 ns). What is the effective access time?

A. ≈8.1 μs
B. ≈100 ns
C. ≈800 ns
D. ≈80 μs

<details><summary>Answer</summary>

**A — ≈8.1 μs.** `EAT = 0.999×100 + 0.001×8,000,000 = 99.9 + 8,000 = 8,099.9 ns ≈ 8.1 μs` — showing how even a tiny page-fault rate dominates the effective access time, since a single fault costs ~80,000× a normal memory access.

</details>

**42.** With a working-set window Δ=4, for reference sequence `1,2,3,4,2,1,5,6,2,1,2,3`, what is the working-set size immediately after the final reference (the last 4 references are `2,1,2,3`)?

A. 3
B. 4
C. 2
D. 5

<details><summary>Answer</summary>

**A — 3.** The last 4 references are `2,1,2,3` → distinct pages = `{1,2,3}`, size = 3.

</details>

---

## Module 8: File Systems

**43.** Disk scheduling: requests queue = `98,183,37,122,14,124,65,67`; head starts at 53. Using **FCFS**, what is the total head movement (in cylinders)?

A. 640
B. 636
C. 630
D. 642

<details><summary>Answer</summary>

**A — 640.** `|53−98|+|98−183|+|183−37|+|37−122|+|122−14|+|14−124|+|124−65|+|65−67| = 45+85+146+85+108+110+59+2 = 640`.

</details>

**44.** Same requests/head, using **SSTF** (shortest seek time first). What is the total head movement?

A. 236
B. 208
C. 230
D. 240

<details><summary>Answer</summary>

**A — 236.** Order chosen greedily by nearest distance: `53→65(12)→67(2)→37(30)→14(23)→98(84)→122(24)→124(2)→183(59)`. Total `= 12+2+30+23+84+24+2+59 = 236`. (This is the classic textbook example and result.)

</details>

**45.** Same requests/head, using **SCAN** (head moves toward the high end first, disk range 0–199). What is the total head movement?

A. 331
B. 340
C. 324
D. 350

<details><summary>Answer</summary>

**A — 331.** Head moves up to the disk's end (199), servicing 65,67,98,122,124,183 along the way, then reverses down to the lowest pending request (14), servicing 37 along the way. Total `= (199−53) + (199−14) = 146 + 185 = 331`.

</details>

**46.** Same requests/head, using **C-SCAN** (circular SCAN: services up to 199, jumps to 0, then continues up). What is the total head movement?

A. 382
B. 376
C. 390
D. 400

<details><summary>Answer</summary>

**A — 382.** `(199−53) + (199−0) + (37−0) = 146 + 199 + 37 = 382`. (The jump from 199 to 0 counts as head movement in standard C-SCAN cost accounting.)

</details>

**47.** Contiguous allocation: a file starts at physical block 200. What is the physical block number of logical block 50 (0-indexed)?

A. 250
B. 249
C. 251
D. 200

<details><summary>Answer</summary>

**A — 250.** `start + logical_index = 200 + 50 = 250`.

</details>

**48.** Linked allocation: to read logical block index 20 (the 21st block, 0-indexed) starting from the file's first block, how many block reads are required in total (including the target block)?

A. 21
B. 20
C. 1
D. 10

<details><summary>Answer</summary>

**A — 21.** Linked allocation must traverse pointers sequentially from block 0 through block 20 — that's 21 block reads (indices 0 through 20 inclusive), since there's no direct-access shortcut.

</details>

**49.** Single-level indexed allocation: an index block holds 256 pointers, and a file has 300 blocks. How many index blocks are needed?

A. 2
B. 1
C. 3
D. 300

<details><summary>Answer</summary>

**A — 2.** `⌈300 / 256⌉ = 2` (one index block holds the first 256 pointers, a second holds the remaining 44).

</details>

**50.** A 1 TB disk uses 4 KB blocks. What is the size of a free-space bitmap tracking every block (1 bit/block)?

A. 32 MB
B. 16 MB
C. 64 MB
D. 8 MB

<details><summary>Answer</summary>

**A — 32 MB.** Number of blocks `= 2⁴⁰ / 2¹² = 2²⁸ = 268,435,456`. Bitmap size `= 268,435,456 bits / 8 = 33,554,432 bytes ≈ 32 MB`.

</details>

---

## Module 9: I/O Management

**51.** A CPU polls a device every 1 ms; each poll takes 0.05 ms regardless of outcome. Over 1 second (1,000 polls), what percentage of time is spent on polling overhead?

A. 5%
B. 0.5%
C. 50%
D. 10%

<details><summary>Answer</summary>

**A — 5%.** `1,000 × 0.05 ms = 50 ms = 5%` of 1 second.

</details>

**52.** A DMA transfer moves 1 MB of data at a bus transfer rate of 100 MB/s. How long does the transfer take?

A. 10 ms
B. 1 ms
C. 100 ms
D. 1 s

<details><summary>Answer</summary>

**A — 10 ms.** `1 MB / 100 MB/s = 0.01 s = 10 ms`.

</details>

**53.** Interrupt-driven I/O handles each 512-byte block with 2 μs overhead per interrupt. Transferring a 1 MB file requires `1 MB / 512 B = 2,048` interrupts. What is the total interrupt overhead?

A. ≈4.1 ms
B. ≈2 ms
C. ≈8.2 ms
D. ≈1 ms

<details><summary>Answer</summary>

**A — ≈4.1 ms.** `2,048 × 2 μs = 4,096 μs ≈ 4.1 ms`.

</details>

**54.** A producer fills a buffer in 5 ms; a consumer processes it in 3 ms. Using double buffering (overlapped), the cycle time is `max(5,3)=5 ms`; without it (sequential, single buffer), the cycle time is `5+3=8 ms`. What is the throughput improvement factor from double buffering?

A. 1.6×
B. 1.67×
C. 2×
D. 1×

<details><summary>Answer</summary>

**A — 1.6×.** `8 / 5 = 1.6`.

</details>

---

## Module 10: Protection and Security

**55.** A system has 50 subjects and 30 objects. How many cells does its full access control matrix contain?

A. 1,500
B. 80
C. 50
D. 30

<details><summary>Answer</summary>

**A — 1,500.** `50 × 30 = 1,500` (one cell per subject-object pair).

</details>

**56.** An 8-character password uses only lowercase letters and digits (36 possibilities/position): `36⁸ ≈ 2.82 × 10¹²` combinations. At 10⁹ brute-force attempts/sec, approximately how long to exhaust the space?

A. ≈47 minutes
B. ≈3.5 minutes
C. ≈3.5 seconds
D. ≈8 hours

<details><summary>Answer</summary>

**A — ≈47 minutes.** `2.82×10¹² / 10⁹ = 2.82×10³ = 2,820 seconds ≈ 47 minutes`.

*Coverage note: specific authentication mechanisms and OS-level threat categories are described qualitatively in the syllabus — this module's genuine numerical content is limited to key/password-space arithmetic like the above.*

</details>

---

## Module 11: Distributed and Modern OS Concepts

**57.** A hypervisor allocates 4 GB RAM per VM, with ~5% overhead per VM (effective cost ≈4.2 GB each). On a 64 GB host, how many VMs can run?

A. 15
B. 16
C. 14
D. 13

<details><summary>Answer</summary>

**A — 15.** `64 / 4.2 ≈ 15.24 → 15` VMs (fractional VMs aren't possible).

</details>

**58.** Containers need only ≈256 MB of overhead-equivalent each (sharing the host kernel, much lighter than a VM). On the same 64 GB host, how many such overhead-equivalent container slots fit (for comparison with MCQ 57's 15 VMs)?

A. 256
B. 64
C. 128
D. 512

<details><summary>Answer</summary>

**A — 256.** `64 GB / 256 MB = 65,536 MB / 256 MB = 256` — a concrete illustration of containers' much higher density versus VMs' 15, for the same host resources (ignoring actual application memory in both cases, purely comparing overhead-equivalent slots).

*Coverage note: the basics of distributed OS design and the conceptual contrast between containers and VMs are covered qualitatively elsewhere (see the Cloud Computing and Distributed Systems question banks for SLA, scheduling, and consistent-hashing numerics); this module's own syllabus scope is mostly architectural overview.*

</details>
