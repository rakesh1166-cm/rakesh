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

**A — 4 GB.** The size of the addressable memory space is fixed by the width of the address bus/register: an *n*-bit address can represent 2ⁿ distinct locations, so address width directly caps how much physical memory a system can reference.

Formula: `Max addressable memory = 2ⁿ bytes` (n = address width in bits)

Step 1 → n = 32
Step 2 → 2³² = 4,294,967,296 bytes
Step 3 → 4,294,967,296 bytes = 4 GB

Final answer: **4 GB**.

</details>

**2.** How many bits are needed to address 1 GB of memory (2³⁰ bytes)?

A. 20
B. 30
C. 32
D. 64

<details><summary>Answer</summary>

**B — 30.** This is the inverse of the addressing problem above: given a required address space size, the number of bits needed is `log₂(size)` — the minimum bits whose 2ⁿ combinations can enumerate every byte.

Formula: `Bits needed = log₂(memory size in bytes)`

Step 1 → memory size = 1 GB = 2³⁰ bytes
Step 2 → bits needed = log₂(2³⁰) = 30

Final answer: **30 bits**.

</details>

**3.** A system performs 1,000 system calls per second; each incurs a mode-switch overhead of 3 microseconds. What percentage of 1 second is spent purely on this overhead?

A. 0.3%
B. 3%
C. 30%
D. 0.03%

<details><summary>Answer</summary>

**A — 0.3%.** Every system call forces a mode switch from user mode to kernel mode (and back), and that switch has a fixed hardware/software cost regardless of what the call actually does — so overhead scales linearly with call frequency.

Formula: `Overhead % = (calls/sec × cost per call) / 1 second × 100`

| Quantity | Value |
|---|---|
| System calls per second | 1,000 |
| Overhead per call | 3 μs |
| Total overhead | 1,000 × 3 μs = 3,000 μs = 0.003 s |
| Fraction of 1 s | 0.003 / 1 = 0.3% |

Final answer: **0.3%**.

</details>

**4.** A 64-bit OS's theoretical address space is 2⁶⁴ bytes. Which of these is the closest order-of-magnitude estimate?

A. ≈1.8 × 10¹⁹ bytes (≈16 exabytes)
B. ≈1.8 × 10¹² bytes (≈1.8 terabytes)
C. ≈4.3 × 10⁹ bytes (≈4 GB)
D. ≈1.8 × 10²⁵ bytes

<details><summary>Answer</summary>

**A.** Address-space size grows exponentially with address width, so doubling from 32-bit to 64-bit doesn't just double the space — it multiplies it by another 2³² (~4.3 billion times), which is why 64-bit systems can theoretically address vastly more memory than any real machine installs.

Formula: `Address space = 2ⁿ bytes` (n = address width in bits)

Step 1 → n = 64
Step 2 → 2⁶⁴ ≈ 1.8446 × 10¹⁹ bytes
Step 3 → ≈ 16 exabytes

Comparison: `2³² ≈ 4.3 × 10⁹ bytes (32-bit)` vs `2⁶⁴ ≈ 1.8 × 10¹⁹ bytes (64-bit)` — roughly a 4.3-billion-fold jump.

Final answer: **≈1.8 × 10¹⁹ bytes (≈16 exabytes)**.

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

**A — ≈9.1%.** Round-robin pays a fixed context-switch cost every time the CPU is handed to a new process; the smaller the quantum relative to this fixed cost, the larger the fraction of CPU time wasted on switching rather than useful execution — this is why quantum size is a key RR tuning parameter.

Formula: `Overhead fraction = switch time / (quantum + switch time)`

Step 1 → quantum + switch time = 5 + 0.5 = 5.5
Step 2 → 0.5 / 5.5 ≈ 0.0909

Final answer: **≈9.1%**.

</details>

**6.** Using Amdahl's Law: 80% of a program is parallelizable, run across 4 cores. What is the maximum theoretical speedup?

A. 2.5
B. 4
C. 1.25
D. 5

<details><summary>Answer</summary>

**A — 2.5.** Amdahl's Law caps the speedup achievable from parallelizing only part of a program: the serial (non-parallelizable) portion becomes the bottleneck, so throwing more cores at the problem yields diminishing returns.

Formula: `Speedup = 1 / ((1 − P) + P/N)` (P = parallel fraction, N = number of cores)

| Term | Value |
|---|---|
| Serial fraction (1−P) | 1 − 0.8 = 0.2 |
| Parallel fraction ÷ cores (P/N) | 0.8 / 4 = 0.2 |
| Sum (denominator) | 0.2 + 0.2 = 0.4 |
| Speedup | 1 / 0.4 = 2.5 |

Final answer: **2.5×**.

</details>

**7.** Each PCB (process control block) occupies 200 bytes. With 500 active processes, how much total memory is used for PCBs?

A. 100 KB
B. 50 KB
C. 200 KB
D. 10 KB

<details><summary>Answer</summary>

**A — 100 KB.** The OS maintains one PCB per active process to track its state (registers, scheduling info, memory pointers, etc.), so total PCB memory scales linearly with the number of active processes.

Formula: `Total PCB memory = PCB size × number of processes`

Step 1 → 200 bytes × 500 = 100,000 bytes
Step 2 → 100,000 bytes = 100 KB

Final answer: **100 KB**.

</details>

**8.** Process creation takes 1,800 μs; thread creation takes 200 μs. In the time it takes to create 1 process, how many threads could instead be created?

A. 9
B. 6
C. 18
D. 3.6

<details><summary>Answer</summary>

**A — 9.** Threads are "lightweight" relative to processes because they share the parent process's address space and resources, so creating one skips the heavier work (new address space, new resource tables) that process creation requires — making thread creation much cheaper.

Formula: `Threads creatable = process creation time / thread creation time`

Step 1 → 1,800 μs / 200 μs = 9

Final answer: **9 threads**.

</details>

**9.** A system handles 10,000 context switches/sec, each taking 50 μs. What total fraction of 1 second (1,000,000 μs) is consumed by context switching alone?

A. 50%
B. 5%
C. 0.5%
D. 25%

<details><summary>Answer</summary>

**A — 50%.** A context switch saves the current process's CPU state and loads the next one's; this is pure overhead with no useful work done, so a high switching rate can consume a large share of total CPU time.

Formula: `Overhead % = (switches/sec × cost per switch) / 1 second × 100`

| Quantity | Value |
|---|---|
| Context switches per second | 10,000 |
| Cost per switch | 50 μs |
| Total overhead | 10,000 × 50 μs = 500,000 μs = 0.5 s |
| Fraction of 1 s | 0.5 / 1 = 50% |

Final answer: **50%** — illustrating why time-quantum size is a real performance lever, not just a theoretical parameter.

</details>

---

## Module 3: CPU Scheduling

**10.** Processes (all arrive at t=0): P1(burst 5), P2(burst 3), P3(burst 8), run **FCFS** in order P1→P2→P3. What is the average waiting time?

A. 4.33 ms
B. 5 ms
C. 4 ms
D. 3.67 ms

<details><summary>Answer</summary>

**A — 4.33 ms.** FCFS runs processes strictly in arrival order with no preemption, so each process's waiting time is simply the sum of burst times of everyone scheduled ahead of it.

Formula: `Waiting time = Start time − Arrival time`; `Average waiting = ΣWaiting / n`

| Process | Arrival | Burst | Start | Completion | Waiting |
|---|---|---|---|---|---|
| P1 | 0 | 5 | 0 | 5 | 0 |
| P2 | 0 | 3 | 5 | 8 | 5 |
| P3 | 0 | 8 | 8 | 16 | 8 |

Average waiting `= (0+5+8)/3 = 13/3 ≈ 4.33 ms`.

Final answer: **4.33 ms**.

</details>

**11.** Same 3 processes, but using **SJF (non-preemptive)**: order becomes P2(3)→P1(5)→P3(8). What is the average waiting time?

A. 3.67 ms
B. 4.33 ms
C. 5 ms
D. 3 ms

<details><summary>Answer</summary>

**A — 3.67 ms.** SJF (non-preemptive) always picks the process with the smallest burst time next; running shorter jobs first minimizes the time everyone else spends waiting — this is provably optimal for average waiting time among non-preemptive policies.

Formula: `Waiting time = Start time − Arrival time`; `Average waiting = ΣWaiting / n`

| Process | Arrival | Burst | Start | Completion | Waiting |
|---|---|---|---|---|---|
| P2 | 0 | 3 | 0 | 3 | 0 |
| P1 | 0 | 5 | 3 | 8 | 3 |
| P3 | 0 | 8 | 8 | 16 | 8 |

Average waiting `= (0+3+8)/3 = 11/3 ≈ 3.67 ms` — lower than FCFS's 4.33 ms, confirming SJF minimizes average waiting time.

Final answer: **3.67 ms**.

</details>

**12.** Processes P1(burst 5), P2(burst 4), P3(burst 2), all arrive at t=0, run **Round Robin, quantum=2**. What is the average waiting time?

A. 5.33 ms
B. 4.67 ms
C. 6 ms
D. 5 ms

<details><summary>Answer</summary>

**A — 5.33 ms.** Round Robin gives each process a fixed time slice (quantum) in rotation, re-queuing any process that isn't finished; this bounds response time but can increase waiting time for processes needing multiple rounds.

Formula: `Waiting = Turnaround − Burst`; `Turnaround = Completion − Arrival`

Gantt trace (quantum = 2):

| Time slice | Process running | Remaining after slice |
|---|---|---|
| 0–2 | P1 | 3 |
| 2–4 | P2 | 2 |
| 4–6 | P3 | 0 (done, t=6) |
| 6–8 | P1 | 1 |
| 8–10 | P2 | 0 (done, t=10) |
| 10–11 | P1 | 0 (done, t=11) |

| Process | Arrival | Burst | Completion | Turnaround | Waiting |
|---|---|---|---|---|---|
| P1 | 0 | 5 | 11 | 11 | 6 |
| P2 | 0 | 4 | 10 | 10 | 6 |
| P3 | 0 | 2 | 6 | 6 | 4 |

Average waiting `= (6+6+4)/3 = 16/3 ≈ 5.33 ms`.

Final answer: **5.33 ms**.

</details>

**13.** Using the same Round Robin trace from MCQ 12, what is the **average response time** (time of first CPU allocation − arrival)?

A. 2 ms
B. 3 ms
C. 2.67 ms
D. 1.33 ms

<details><summary>Answer</summary>

**A — 2 ms.** Response time measures interactivity — how long a process waits before it first gets the CPU, as opposed to waiting time which measures total time spent not running. Round Robin is specifically designed to keep response time low and bounded, which is why it's preferred for interactive/time-sharing systems.

Formula: `Response time = Time of first CPU allocation − Arrival time`

| Process | Arrival | First allocation | Response time |
|---|---|---|---|
| P1 | 0 | 0 | 0 |
| P2 | 0 | 2 | 2 |
| P3 | 0 | 4 | 4 |

Average `= (0+2+4)/3 = 2 ms`.

Final answer: **2 ms**.

</details>

**14.** Priority scheduling (non-preemptive, lower number = higher priority), all arrive at t=0: P1(burst 10, priority 3), P2(burst 1, priority 1), P3(burst 2, priority 2), P4(burst 1, priority 4). What is the average waiting time?

A. 4.25 ms
B. 5 ms
C. 4 ms
D. 3.75 ms

<details><summary>Answer</summary>

**A — 4.25 ms.** Priority scheduling (non-preemptive) always dispatches the highest-priority *ready* process next; with all arrivals tied at t=0, it reduces to simply sorting by priority number, which can starve low-priority processes (like P4 here) behind everyone else.

Formula: `Waiting time = Start time − Arrival time`; `Average waiting = ΣWaiting / n`

Run order by priority: P2 (priority 1) → P3 (priority 2) → P1 (priority 3) → P4 (priority 4)

| Process | Priority | Burst | Start | Completion | Waiting |
|---|---|---|---|---|---|
| P2 | 1 | 1 | 0 | 1 | 0 |
| P3 | 2 | 2 | 1 | 3 | 1 |
| P1 | 3 | 10 | 3 | 13 | 3 |
| P4 | 4 | 1 | 13 | 14 | 13 |

Average waiting `= (0+1+3+13)/4 = 17/4 = 4.25 ms`.

Final answer: **4.25 ms**.

</details>

**15.** The CPU completes 120 processes in 2 minutes. What is the throughput (processes/sec)?

A. 1/sec
B. 2/sec
C. 0.5/sec
D. 60/sec

<details><summary>Answer</summary>

**A — 1/sec.** Throughput measures how many processes the system completes per unit time — a system-wide productivity metric, distinct from per-process metrics like waiting or turnaround time.

Formula: `Throughput = Number of processes completed / Total time`

Step 1 → 2 minutes = 120 seconds
Step 2 → 120 processes / 120 sec = 1 process/sec

Final answer: **1 process/sec**.

</details>

**16.** A process arrives at t=2, has burst time 5, and completes at t=10. What are its turnaround time and waiting time?

A. Turnaround=8, Waiting=3
B. Turnaround=10, Waiting=5
C. Turnaround=8, Waiting=5
D. Turnaround=5, Waiting=3

<details><summary>Answer</summary>

**A.** Turnaround time measures total time a process spends in the system (from arrival to completion); waiting time isolates just the portion of that spent sitting in the ready queue rather than executing.

Formula: `Turnaround = Completion − Arrival`; `Waiting = Turnaround − Burst`

Step 1 → Turnaround = 10 − 2 = 8
Step 2 → Waiting = 8 − 5 = 3

Final answer: **Turnaround = 8, Waiting = 3**.

</details>

**17.** FCFS "convoy effect": P1(burst 20), P2(burst 1), P3(burst 1), P4(burst 1), all arrive at t=0, run in that order. What is the average waiting time?

A. 15.75 ms
B. 10 ms
C. 5 ms
D. 20.75 ms

<details><summary>Answer</summary>

**A — 15.75 ms.** The "convoy effect" is what happens when FCFS schedules one long CPU-bound process ahead of several short ones: every short process must wait for the entire long burst to finish first, which tanks average waiting time even though total work is unchanged.

Formula: `Waiting time = Start time − Arrival time`; `Average waiting = ΣWaiting / n`

| Process | Burst | Start | Completion | Waiting |
|---|---|---|---|---|
| P1 | 20 | 0 | 20 | 0 |
| P2 | 1 | 20 | 21 | 20 |
| P3 | 1 | 21 | 22 | 21 |
| P4 | 1 | 22 | 23 | 22 |

Average waiting `= (0+20+21+22)/4 = 63/4 = 15.75 ms` — the short P2–P4 are stuck behind the long P1 (the convoy effect), versus just 1.5 ms average if run shortest-first.

Final answer: **15.75 ms**.

</details>

**18.** Two periodic tasks for Rate Monotonic Scheduling: T1(period 10, execution 3), T2(period 20, execution 5). What is the total CPU utilization U?

A. 0.55
B. 0.3
C. 0.25
D. 0.828

<details><summary>Answer</summary>

**A — 0.55.** Rate Monotonic Scheduling assigns fixed priorities by period (shorter period = higher priority) for periodic real-time tasks. Total CPU utilization — the fraction of time the CPU is busy running these tasks — must stay below a theoretical bound for RM to guarantee all deadlines are met.

Formula: `U = Σ(execution_i / period_i)`

| Task | Period | Execution | Utilization (exec/period) |
|---|---|---|---|
| T1 | 10 | 3 | 0.30 |
| T2 | 20 | 5 | 0.25 |
| **Total** | | | **0.55** |

RM schedulability bound for n=2 tasks: `2(2^0.5 − 1) ≈ 0.828`. Since `0.55 < 0.828`, this task set is schedulable under RM.

Final answer: **U = 0.55**.

</details>

**19.** SRTF (preemptive SJF): P1(arrival 0, burst 8), P2(arrival 1, burst 4), P3(arrival 2, burst 9), P4(arrival 3, burst 5). What is P2's turnaround time?

A. 4 ms
B. 5 ms
C. 6 ms
D. 3 ms

<details><summary>Answer</summary>

**A — 4 ms.** SRTF (preemptive SJF) re-evaluates at every arrival and always runs whichever ready process has the *least remaining* burst time — so a newly-arrived short job can preempt a longer job already running, unlike non-preemptive SJF.

Formula: `Turnaround = Completion − Arrival`

| Time | Event | Remaining times {P1,P2,P3,P4} | CPU runs |
|---|---|---|---|
| 0 | P1 arrives (burst 8) | {8,-,-,-} | P1 |
| 1 | P2 arrives (burst 4); P1 rem=7 | {7,4,-,-} | P2 (shortest) |
| 2 | P3 arrives (burst 9); P2 rem=3 | {7,3,9,-} | P2 (still shortest) |
| 3 | P4 arrives (burst 5); P2 rem=2 | {7,2,9,5} | P2 (still shortest) |
| 4 | P2 rem=1 | {7,1,9,5} | P2 (still shortest) |
| 5 | **P2 completes** | {7,0,9,5} | — |

P2 completes at t=5. Turnaround `= completion − arrival = 5 − 1 = 4 ms`.

(Continuing, for context: P4 — shortest of remaining {P1=7, P3=9, P4=5} — runs `[5–10]`; then P1 `[10–17]`; then P3 `[17–26]`.)

Final answer: **4 ms**.

</details>

---

## Module 4: Process Synchronization

**20.** A counting semaphore S starts at 2. Sequence: P1 `wait(S)` → P2 `wait(S)` → P3 `wait(S)` (blocks, S=0) → P1 `signal(S)` (P3 unblocks and proceeds) → P2 `signal(S)`. What is the final value of S?

A. 1
B. 0
C. 2
D. −1

<details><summary>Answer</summary>

**A — 1.** A counting semaphore tracks how many units of a resource are available: `wait()` (P) decrements it (blocking the caller if it would go negative), and `signal()` (V) increments it and wakes a blocked waiter if one exists.

Formula: `wait(S): S = S−1 (block if S<0 before decrement in some models, or caller blocks if result <0)`; `signal(S): S = S+1 (wakes one waiter if any are blocked)`

| Step | Action | S before | S after | Note |
|---|---|---|---|---|
| 1 | P1: wait(S) | 2 | 1 | |
| 2 | P2: wait(S) | 1 | 0 | |
| 3 | P3: wait(S) | 0 | 0 | P3 blocks (no units left) |
| 4 | P1: signal(S) | 0 | 1→0 | P3 immediately consumes the freed unit and proceeds |
| 5 | P2: signal(S) | 0 | 1 | |

Final answer: **S = 1**.

</details>

**21.** A bounded buffer (capacity 10) currently holds 7 items. The producer attempts to add 4 more items one at a time, blocking once full. How many of the 4 items actually get added before the producer blocks?

A. 3
B. 4
C. 2
D. 10

<details><summary>Answer</summary>

**A — 3.** In the bounded-buffer producer-consumer problem, the producer must block once the buffer reaches capacity — this is exactly what the synchronization (e.g., a semaphore counting free slots) is designed to enforce, preventing a buffer overflow.

Formula: `Available space = Capacity − Current occupancy`

Step 1 → Available space = 10 − 7 = 3
Step 2 → Producer adds items one at a time until the buffer hits capacity (10/10), then blocks
Step 3 → Only 3 of the 4 attempted items fit before blocking

Final answer: **3 items added**.

</details>

**22.** 5 dining philosophers, 5 forks, each picks up their LEFT fork simultaneously. How many forks remain available for anyone to pick up as a RIGHT fork?

A. 0
B. 1
C. 2
D. 5

<details><summary>Answer</summary>

**A — 0.** The classic dining-philosophers problem illustrates circular-wait deadlock: with 5 philosophers and 5 forks arranged in a ring, if everyone grabs their left fork at once, every fork is already held as someone's "left," so no fork is free to serve as anyone's "right."

Step 1 → 5 philosophers each simultaneously pick up their left fork
Step 2 → Forks consumed as "left" forks = 5 (all of them)
Step 3 → Forks remaining available as a "right" fork = 5 − 5 = 0

Final answer: **0 forks remain** — every philosopher is stuck waiting for their right fork: a complete deadlock.

</details>

**23.** A trace shows 8 `lock()` calls and 6 `unlock()` calls on a single binary mutex (each lock needs a matching unlock before the next waiter proceeds). How many lock attempts remain blocked?

A. 2
B. 0
C. 6
D. 8

<details><summary>Answer</summary>

**A — 2.** A binary mutex allows only one holder at a time; every other `lock()` call must wait until a matching `unlock()` releases it. If locks outnumber unlocks, the excess callers are still waiting.

Formula: `Blocked attempts = lock() calls − unlock() calls`

Step 1 → 8 lock() calls − 6 unlock() calls = 2

Final answer: **2 lock attempts remain blocked**.

</details>

**24.** Acquiring+releasing a semaphore costs 50 μs combined. A critical section is entered 10,000 times/sec. What percentage of 1 second is consumed by synchronization overhead alone?

A. 50%
B. 5%
C. 0.5%
D. 25%

<details><summary>Answer</summary>

**A — 50%.** Every acquire/release pair around a critical section costs CPU cycles that do no actual work — just bookkeeping to enforce mutual exclusion. At high entry frequency, this bookkeeping cost can consume a huge share of total CPU time.

Formula: `Overhead % = (entries/sec × cost per acquire+release) / 1 second × 100`

| Quantity | Value |
|---|---|
| Critical section entries per second | 10,000 |
| Combined acquire+release cost | 50 μs |
| Total overhead | 10,000 × 50 μs = 500,000 μs = 0.5 s |
| Fraction of 1 s | 0.5 / 1 = 50% |

Final answer: **50%** — a concrete illustration of how synchronization overhead can dominate at high contention/frequency.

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

**A — P1, P0, P2.** The Banker's algorithm checks for a *safe sequence*: an order in which every process can obtain its remaining Need from Available, run to completion, and release its Allocation back — guaranteeing the system never deadlocks even if all processes eventually request their maximum.

Formula: `A process can run if Need ≤ Available; on completion, Available += its Allocation`

| Process | Need | Available before | Need ≤ Available? | Allocation released | Available after |
|---|---|---|---|---|---|
| P1 | 2 | 3 | Yes | 3 | 6 |
| P0 | 5 | 6 | Yes | 2 | 8 |
| P2 | 4 | 8 | Yes | 2 | 10 |

All three processes complete without blocking — the sequence is safe.

Final answer: **P1, P0, P2**.

</details>

**26.** Using the same data as MCQ 25, what is the total number of resource instances in the system (Available after all processes finish, which equals total resources)?

A. 10
B. 9
C. 8
D. 7

<details><summary>Answer</summary>

**A — 10.** Every resource instance in the system is, at any moment, either sitting free in Available or currently held by some process in its Allocation — so the two must always sum to the fixed total.

Formula: `Total resources = Available + ΣAllocation`

| Component | Value |
|---|---|
| Available | 3 |
| Allocation P0 | 2 |
| Allocation P1 | 3 |
| Allocation P2 | 2 |
| Sum of Allocation | 2+3+2 = 7 |
| Total = Available + ΣAllocation | 3 + 7 = 10 |

This is confirmed by the final Available = 10 reached once all processes finish and release their holdings in MCQ 25's trace.

Final answer: **10 resource instances**.

</details>

**27.** A resource allocation graph (single-instance resource types) has a cycle: P1→R1→P2→R2→P1. How many processes are involved in this deadlock?

A. 2
B. 3
C. 1
D. 4

<details><summary>Answer</summary>

**A — 2.** A Resource Allocation Graph (RAG) models "process requests resource" and "resource assigned to process" edges. When every resource type has only one instance, a cycle in the graph is both necessary and sufficient to prove deadlock — no safety check is needed beyond cycle detection.

Step 1 → Trace the cycle: P1 → R1 → P2 → R2 → P1
Step 2 → Distinct processes in the cycle: {P1, P2}
Step 3 → Count = 2

Final answer: **2 processes (P1 and P2)**.

</details>

**28.** Using the formula `Σ(max_i − 1) + 1`, what is the minimum number of total resource instances needed to guarantee deadlock-freedom for 3 processes, each with a maximum need of 4 instances of one resource type?

A. 10
B. 12
C. 9
D. 4

<details><summary>Answer</summary>

**A — 10.** This formula gives the minimum total instances of a resource that *guarantees* deadlock-freedom: if every process could hold one less than its max simultaneously (the worst case just short of deadlock) and there's still one spare instance, some process can always get its last unit and finish.

Formula: `Total instances needed = Σ(max_i − 1) + 1`

Step 1 → Each process's "one short of max" holding = 4 − 1 = 3
Step 2 → Σ across 3 processes = 3 × 3 = 9
Step 3 → Add the 1 guaranteeing spare instance = 9 + 1 = 10

Final answer: **10 resource instances**.

</details>

**29.** Deadlock detection (multiple instances, single resource type): Available=2, Allocation=[P0:1, P1:2, P2:1], Request=[P0:1, P1:0, P2:2]. Is the system in deadlock?

A. No — all processes can complete
B. Yes — P2 is deadlocked
C. Yes — all three are deadlocked
D. Cannot be determined from this data

<details><summary>Answer</summary>

**A — No.** Deadlock *detection* (as opposed to the Banker's algorithm's prevention) works the same way in reverse: find if there exists an order in which every process's outstanding Request can be satisfied from Available, letting it finish and release its Allocation. If such an order exists, the system is not deadlocked, even though some processes are currently waiting.

Formula: `A process can finish if Request ≤ Available; on completion, Available += its Allocation`

| Process | Request | Available before | Request ≤ Available? | Allocation released | Available after |
|---|---|---|---|---|---|
| P1 | 0 | 2 | Yes | 2 | 4 |
| P0 | 1 | 4 | Yes | 1 | 5 |
| P2 | 2 | 5 | Yes | 1 | 6 |

All three processes can finish — no deadlock exists.

Final answer: **No — all processes can complete**.

</details>

---

## Module 6: Memory Management

**30.** Fixed partitions of 100 KB, 200 KB, 300 KB hold processes of 80 KB, 150 KB, 250 KB (best-fit assignment). What is the total internal fragmentation?

A. 120 KB
B. 100 KB
C. 150 KB
D. 70 KB

<details><summary>Answer</summary>

**A — 120 KB.** Internal fragmentation occurs in fixed-partition allocation when a process is placed into a partition larger than it needs — the leftover space inside that partition is wasted because it can't be given to any other process.

Formula: `Internal fragmentation (per partition) = Partition size − Process size`

| Partition | Process | Fragmentation |
|---|---|---|
| 100 KB | 80 KB | 20 KB |
| 200 KB | 150 KB | 50 KB |
| 300 KB | 250 KB | 50 KB |
| **Total** | | **120 KB** |

Final answer: **120 KB**.

</details>

**31.** A 32-bit logical address uses a 4 KB page size. How many bits form the page number, and how many pages exist in total?

A. 20 bits; 1,048,576 pages
B. 12 bits; 4,096 pages
C. 20 bits; 4,096 pages
D. 32 bits; 2³² pages

<details><summary>Answer</summary>

**A.** In paging, a logical address splits into a page number (which page) and an offset (which byte within that page). The offset must be wide enough to index every byte in one page; whatever bits remain form the page number.

Formula: `Offset bits = log₂(page size)`; `Page-number bits = total address bits − offset bits`; `Number of pages = 2^(page-number bits)`

Step 1 → Offset bits = log₂(4096) = 12
Step 2 → Page-number bits = 32 − 12 = 20
Step 3 → Number of pages = 2²⁰ = 1,048,576

Final answer: **20 bits; 1,048,576 pages**.

</details>

**32.** With a 20-bit page number (2²⁰ page-table entries) and each PTE = 4 bytes, what is the page table's total size?

A. 4 MB
B. 1 MB
C. 2 MB
D. 8 MB

<details><summary>Answer</summary>

**A — 4 MB.** The page table needs one entry (PTE) per page in the logical address space, mapping it to a physical frame; its total size is simply entry count times entry size — this is exactly why large flat page tables are costly and motivate multi-level schemes.

Formula: `Page table size = Number of entries × PTE size`

Step 1 → Number of entries = 2²⁰ = 1,048,576
Step 2 → 1,048,576 × 4 bytes = 4,194,304 bytes
Step 3 → 4,194,304 bytes = 4 MB

Final answer: **4 MB**.

</details>

**33.** Logical address = 8,272 (decimal), page size = 4,096 bytes. What are the page number and offset?

A. Page 2, offset 80
B. Page 8, offset 80
C. Page 2, offset 8,272
D. Page 1, offset 4,176

<details><summary>Answer</summary>

**A.** Given a logical address and a fixed page size, the hardware (MMU) derives the page number by integer-dividing the address by the page size, and the offset as the remainder — the offset is always what's "left over" after accounting for full pages.

Formula: `Page number = ⌊address / page size⌋`; `Offset = address − (page number × page size)`

Step 1 → Page number = ⌊8272 / 4096⌋ = 2 (since 2×4096 = 8192 ≤ 8272 < 3×4096 = 12288)
Step 2 → Offset = 8272 − 8192 = 80

Final answer: **Page 2, offset 80**.

</details>

**34.** A memory pool has scattered free blocks of 100, 90, 80, and 60 KB (total free = 330 KB). A request for 150 KB arrives. Can it be satisfied?

A. No — the largest contiguous free block is only 100 KB, less than 150 KB (external fragmentation)
B. Yes, since total free (330 KB) exceeds 150 KB
C. No, because total free (330 KB) is less than 150 KB
D. Yes, using the 100 KB block alone

<details><summary>Answer</summary>

**A.** External fragmentation happens when free memory exists in scattered, non-contiguous chunks: even though the total is enough, no single chunk is large enough to satisfy a contiguous-allocation request — this is distinct from internal fragmentation, which wastes space *inside* an allocated block.

Formula: `Request satisfiable (contiguous) ⟺ max(free block sizes) ≥ request size`

| Free block | Size |
|---|---|
| Block 1 | 100 KB |
| Block 2 | 90 KB |
| Block 3 | 80 KB |
| Block 4 | 60 KB |
| **Total free** | **330 KB** |
| **Largest single block** | **100 KB** |

Request = 150 KB. Largest block (100 KB) < 150 KB → cannot be satisfied, despite total free (330 KB) far exceeding it.

Final answer: **No — the largest contiguous free block is only 100 KB, less than 150 KB (external fragmentation)**.

</details>

**35.** A 2-level page table for a 32-bit address space uses a 4 KB page size, splitting the remaining 20 bits evenly (10+10) across the two levels. How many entries does each level have, and how many offset bits are used?

A. 1,024 entries per level; 12 offset bits
B. 1,024 entries per level; 20 offset bits
C. 2,048 entries per level; 12 offset bits
D. 1,048,576 entries per level; 12 offset bits

<details><summary>Answer</summary>

**A.** A 2-level page table splits the page-number bits into two indices (outer and inner), each selecting an entry at its respective level — this keeps any single table small enough to fit in memory contiguously, avoiding the huge flat table from MCQ 32.

Formula: `Entries per level = 2^(bits allocated to that level)`; `Offset bits = total address bits − total page-number bits`

Step 1 → Each level uses 10 bits → entries per level = 2¹⁰ = 1,024
Step 2 → Offset bits = 32 − 20 = 12 (matching the 4 KB page size, since log₂(4096)=12)

Final answer: **1,024 entries per level; 12 offset bits**.

</details>

---

## Module 7: Virtual Memory

**36.** Reference string `1,2,3,4,1,2,5,1,2,3,4,5` with **FIFO**, 3 frames. How many page faults occur?

A. 9
B. 7
C. 10
D. 12

<details><summary>Answer</summary>

**A — 9.** FIFO page replacement evicts whichever page has been resident the *longest*, regardless of how recently it was used — it's simple to implement (just a queue) but ignores actual usage patterns, which is why it tends to perform worse than LRU/Optimal.

Formula: `Page fault` occurs when the referenced page is not currently in any frame.

Reference string: `1,2,3,4,1,2,5,1,2,3,4,5` with 3 frames:

| Ref | Frames after | Result |
|---|---|---|
| 1 | 1,_,_ | Fault |
| 2 | 1,2,_ | Fault |
| 3 | 1,2,3 | Fault |
| 4 | 2,3,4 | Fault (evict 1) |
| 1 | 3,4,1 | Fault (evict 2) |
| 2 | 4,1,2 | Fault (evict 3) |
| 5 | 1,2,5 | Fault (evict 4) |
| 1 | 1,2,5 | Hit |
| 2 | 1,2,5 | Hit |
| 3 | 2,5,3 | Fault (evict 1) |
| 4 | 5,3,4 | Fault (evict 2) |
| 5 | 5,3,4 | Hit |

Total faults = 9 (3 hits).

Final answer: **9 page faults**.

</details>

**37.** Same reference string, **FIFO with 4 frames** instead of 3. How many page faults occur, and does this illustrate Belady's anomaly?

A. 10 faults — yes, more frames caused MORE faults (the anomaly)
B. 8 faults — no anomaly
C. 9 faults — same as the 3-frame case, no anomaly
D. 12 faults — yes, anomaly

<details><summary>Answer</summary>

**A.** Belady's Anomaly is the counter-intuitive result that, for FIFO specifically, *adding more frames can increase* the number of page faults for certain reference strings — intuition says more memory should only help, but FIFO's "oldest resident" eviction rule doesn't guarantee that.

Formula: same FIFO rule as MCQ 36, now with 4 frames instead of 3.

Reference string: `1,2,3,4,1,2,5,1,2,3,4,5` with 4 frames:

| Ref | Frames after | Result |
|---|---|---|
| 1 | 1,_,_,_ | Fault |
| 2 | 1,2,_,_ | Fault |
| 3 | 1,2,3,_ | Fault |
| 4 | 1,2,3,4 | Fault |
| 1 | 1,2,3,4 | Hit |
| 2 | 1,2,3,4 | Hit |
| 5 | 2,3,4,5 | Fault (evict 1) |
| 1 | 3,4,5,1 | Fault (evict 2) |
| 2 | 4,5,1,2 | Fault (evict 3) |
| 3 | 5,1,2,3 | Fault (evict 4) |
| 4 | 1,2,3,4 | Fault (evict 5) |
| 5 | 2,3,4,5 | Fault (evict 1) |

Total faults = 10.

Final answer: **10 faults — yes, more frames caused MORE faults than the 9-fault, 3-frame case (MCQ 36) — this is exactly Belady's anomaly.**

</details>

**38.** Same reference string, **LRU with 3 frames**. How many page faults occur, and how does it compare to FIFO's 9 faults (MCQ 36)?

A. 10 faults — LRU performs *worse* than FIFO for this string
B. 9 faults — same as FIFO
C. 7 faults — LRU is better here
D. 12 faults

<details><summary>Answer</summary>

**A.** LRU evicts the page that hasn't been *used* for the longest time, approximating "future behavior resembles recent past." It usually outperforms FIFO, but — as this exact string shows — that's not guaranteed for every reference pattern.

Formula: evict the Least Recently Used page; track a recency order, most-recently-used last.

Reference string: `1,2,3,4,1,2,5,1,2,3,4,5` with 3 frames:

| Ref | Frames after (recency order) | Result |
|---|---|---|
| 1 | 1,_,_ | Fault |
| 2 | 1,2,_ | Fault |
| 3 | 1,2,3 | Fault |
| 4 | 2,3,4 | Fault (evict 1, LRU) |
| 1 | 3,4,1 | Fault (evict 2, LRU) |
| 2 | 4,1,2 | Fault (evict 3, LRU) |
| 5 | 1,2,5 | Fault (evict 4, LRU) |
| 1 | 2,5,1 | Hit |
| 2 | 5,1,2 | Hit |
| 3 | 1,2,3 | Fault (evict 5, LRU) |
| 4 | 2,3,4 | Fault (evict 1, LRU) |
| 5 | 3,4,5 | Fault (evict 2, LRU) |

Total faults = 10 (only 2 hits) — one more fault than FIFO's 9 (MCQ 36), showing neither algorithm strictly dominates the other; performance is reference-string-dependent.

Final answer: **10 faults — LRU performs *worse* than FIFO for this particular string**.

</details>

**39.** Same reference string, **Optimal (Belady's) algorithm with 3 frames** (evict the page used farthest in the future, or never again). What is the minimum achievable number of page faults?

A. 7
B. 8
C. 9
D. 10

<details><summary>Answer</summary>

**A — 7.** The Optimal (Belady's) algorithm evicts the page that will be used farthest in the future (or never again) — it requires knowing the future reference string in advance, which is impossible in practice, but it provides the provable lower bound that real algorithms (FIFO, LRU) are measured against.

Formula: evict the page whose next use is farthest away (or that is never used again).

Reference string: `1,2,3,4,1,2,5,1,2,3,4,5` with 3 frames:

| Ref | Frames after | Result |
|---|---|---|
| 1 | 1,_,_ | Fault |
| 2 | 1,2,_ | Fault |
| 3 | 1,2,3 | Fault |
| 4 | 1,2,4 | Fault (evict 3 — next needed farthest, at position 10) |
| 1 | 1,2,4 | Hit |
| 2 | 1,2,4 | Hit |
| 5 | 1,2,5 | Fault (evict 4 — next needed farthest, at position 11) |
| 1 | 1,2,5 | Hit |
| 2 | 1,2,5 | Hit |
| 3 | 2,5,3 | Fault (evict 1 — never used again) |
| 4 | 5,3,4 | Fault (evict 2 — never used again) |
| 5 | 5,3,4 | Hit |

Total faults = 7 — provably the minimum possible, lower than both FIFO (9, MCQ 36) and LRU (10, MCQ 38) for this exact string.

Final answer: **7 faults**.

</details>

**40.** TLB hit ratio = 90%, TLB access time = 20 ns, memory access time = 100 ns. What is the effective access time (EAT)?

A. 130 ns
B. 120 ns
C. 140 ns
D. 110 ns

<details><summary>Answer</summary>

**A — 130 ns.** The TLB (Translation Lookaside Buffer) caches recent virtual-to-physical address translations. On a hit, you pay TLB time plus one memory access; on a miss, you additionally pay a page-table walk (another memory access) before the real access — EAT is the probability-weighted average of these two cases.

Formula: `EAT = (hit ratio × hit cost) + (miss ratio × miss cost)`

| Case | Probability | Time | Weighted contribution |
|---|---|---|---|
| TLB hit | 0.9 | 20 + 100 = 120 ns | 0.9 × 120 = 108 ns |
| TLB miss | 0.1 | 20 + 100 + 100 = 220 ns | 0.1 × 220 = 22 ns |
| **EAT** | | | **108 + 22 = 130 ns** |

Final answer: **130 ns**.

</details>

**41.** Page fault rate = 0.1% (0.001), memory access time = 100 ns, page fault service time = 8 ms (8,000,000 ns). What is the effective access time?

A. ≈8.1 μs
B. ≈100 ns
C. ≈800 ns
D. ≈80 μs

<details><summary>Answer</summary>

**A — ≈8.1 μs.** A page fault means the needed page isn't in physical memory and must be fetched from disk — orders of magnitude slower than a normal memory access. Even a very low fault *rate* can dominate EAT because the fault *cost* is so disproportionately large.

Formula: `EAT = (1 − fault rate) × memory access time + fault rate × page fault service time`

| Case | Probability | Time | Weighted contribution |
|---|---|---|---|
| No fault | 0.999 | 100 ns | 0.999 × 100 = 99.9 ns |
| Fault | 0.001 | 8,000,000 ns | 0.001 × 8,000,000 = 8,000 ns |
| **EAT** | | | **99.9 + 8,000 = 8,099.9 ns ≈ 8.1 μs** |

Final answer: **≈8.1 μs** — showing how even a tiny page-fault rate dominates the effective access time, since a single fault costs ~80,000× a normal memory access.

</details>

**42.** With a working-set window Δ=4, for reference sequence `1,2,3,4,2,1,5,6,2,1,2,3`, what is the working-set size immediately after the final reference (the last 4 references are `2,1,2,3`)?

A. 3
B. 4
C. 2
D. 5

<details><summary>Answer</summary>

**A — 3.** The working-set model approximates a process's "current locality" as the set of distinct pages it has referenced in the most recent Δ references — this is used to decide how many frames a process genuinely needs to avoid thrashing.

Formula: `Working set WS(t,Δ) = distinct pages among the last Δ references ending at time t`

Step 1 → Last Δ=4 references: `2,1,2,3`
Step 2 → Distinct pages = `{1,2,3}`
Step 3 → Working-set size = 3

Final answer: **3**.

</details>

---

## Module 8: File Systems

**43.** Disk scheduling: requests queue = `98,183,37,122,14,124,65,67`; head starts at 53. Using **FCFS**, what is the total head movement (in cylinders)?

A. 640
B. 636
C. 630
D. 642

<details><summary>Answer</summary>

**A — 640.** FCFS disk scheduling services requests strictly in the order they arrive, with no regard for their cylinder position — this is simple and fair but can produce a lot of unnecessary back-and-forth head movement (seek time), hurting throughput.

Formula: `Total head movement = Σ |current cylinder − next cylinder|`

| Hop | From → To | Distance |
|---|---|---|
| 1 | 53 → 98 | 45 |
| 2 | 98 → 183 | 85 |
| 3 | 183 → 37 | 146 |
| 4 | 37 → 122 | 85 |
| 5 | 122 → 14 | 108 |
| 6 | 14 → 124 | 110 |
| 7 | 124 → 65 | 59 |
| 8 | 65 → 67 | 2 |
| **Total** | | **640** |

Final answer: **640 cylinders**.

</details>

**44.** Same requests/head, using **SSTF** (shortest seek time first). What is the total head movement?

A. 236
B. 208
C. 230
D. 240

<details><summary>Answer</summary>

**A — 236.** SSTF (Shortest Seek Time First) always services whichever pending request is cylinder-nearest to the head's current position — this greatly reduces total seek distance versus FCFS, but can starve requests that are far from the current "hot zone" of activity.

Formula: `Total head movement = Σ |current cylinder − nearest next requested cylinder|`

Order chosen greedily by nearest distance each step:

| Hop | From → To | Distance |
|---|---|---|
| 1 | 53 → 65 | 12 |
| 2 | 65 → 67 | 2 |
| 3 | 67 → 37 | 30 |
| 4 | 37 → 14 | 23 |
| 5 | 14 → 98 | 84 |
| 6 | 98 → 122 | 24 |
| 7 | 122 → 124 | 2 |
| 8 | 124 → 183 | 59 |
| **Total** | | **236** |

Final answer: **236 cylinders** (a well-known textbook example/result, and noticeably less than FCFS's 640 in MCQ 43).

</details>

**45.** Same requests/head, using **SCAN** (head moves toward the high end first, disk range 0–199). What is the total head movement?

A. 331
B. 340
C. 324
D. 350

<details><summary>Answer</summary>

**A — 331.** SCAN ("elevator" algorithm) moves the head in one direction, servicing every pending request it passes, until it hits the end of the disk, then reverses — avoiding SSTF's starvation problem while still keeping total movement low.

Formula: `Total head movement = (distance to disk end) + (distance from end back to lowest remaining request)`

| Phase | Hop | Distance |
|---|---|---|
| Up | 53 → 65 | 12 |
| Up | 65 → 67 | 2 |
| Up | 67 → 98 | 31 |
| Up | 98 → 122 | 24 |
| Up | 122 → 124 | 2 |
| Up | 124 → 183 | 59 |
| Up | 183 → 199 (disk end, reverses) | 16 |
| Down | 199 → 37 | 162 |
| Down | 37 → 14 | 23 |
| **Total** | | **331** |

Cross-check via the shortcut formula: `(199−53) + (199−14) = 146 + 185 = 331`.

Final answer: **331 cylinders**.

</details>

**46.** Same requests/head, using **C-SCAN** (circular SCAN: services up to 199, jumps to 0, then continues up). What is the total head movement?

A. 382
B. 376
C. 390
D. 400

<details><summary>Answer</summary>

**A — 382.** C-SCAN (circular SCAN) also sweeps in one direction servicing requests, but instead of reversing at the disk's end, it jumps straight back to cylinder 0 and continues sweeping in the *same* direction — this gives more uniform wait times across cylinders than plain SCAN, at the cost of counting that jump as head movement.

Formula: `Total head movement = (distance to disk end) + (jump from end to 0) + (distance from 0 to the last request serviced)`

| Phase | Hop | Distance |
|---|---|---|
| Up pass | 53 → 65 | 12 |
| Up pass | 65 → 67 | 2 |
| Up pass | 67 → 98 | 31 |
| Up pass | 98 → 122 | 24 |
| Up pass | 122 → 124 | 2 |
| Up pass | 124 → 183 | 59 |
| Up pass | 183 → 199 (disk end) | 16 |
| Jump | 199 → 0 | 199 |
| Up pass 2 | 0 → 14 | 14 |
| Up pass 2 | 14 → 37 | 23 |
| **Total** | | **382** |

Cross-check via the shortcut formula: `(199−53) + (199−0) + (37−0) = 146 + 199 + 37 = 382`. (The jump from 199 to 0 counts as head movement in standard C-SCAN cost accounting.)

Final answer: **382 cylinders**.

</details>

**47.** Contiguous allocation: a file starts at physical block 200. What is the physical block number of logical block 50 (0-indexed)?

A. 250
B. 249
C. 251
D. 200

<details><summary>Answer</summary>

**A — 250.** In contiguous allocation, a file's blocks occupy a single unbroken run of physical blocks — so any logical block's physical location is just the starting block plus its offset, giving fast direct access (no traversal needed).

Formula: `Physical block = start block + logical block index`

Step 1 → 200 + 50 = 250

Final answer: **Physical block 250**.

</details>

**48.** Linked allocation: to read logical block index 20 (the 21st block, 0-indexed) starting from the file's first block, how many block reads are required in total (including the target block)?

A. 21
B. 20
C. 1
D. 10

<details><summary>Answer</summary>

**A — 21.** In linked allocation, each block stores a pointer to the next block in the file, so there's no way to jump directly to an arbitrary block — reaching block *k* requires reading every block from the start through block *k*, making linked allocation poor for random/direct access.

Formula: `Block reads to reach logical index k (0-indexed) = k + 1`

Step 1 → Target index k = 20
Step 2 → Reads needed = 20 + 1 = 21 (indices 0 through 20 inclusive)

Final answer: **21 block reads**.

</details>

**49.** Single-level indexed allocation: an index block holds 256 pointers, and a file has 300 blocks. How many index blocks are needed?

A. 2
B. 1
C. 3
D. 300

<details><summary>Answer</summary>

**A — 2.** Single-level indexed allocation stores all of a file's block pointers in one or more dedicated index blocks (rather than scattering pointers across data blocks like linked allocation); if a file needs more pointers than fit in one index block, additional index blocks are chained/used.

Formula: `Index blocks needed = ⌈file blocks / pointers per index block⌉`

Step 1 → ⌈300 / 256⌉ = ⌈1.17⌉ = 2
Step 2 → First index block holds 256 pointers, second holds the remaining 300−256=44

Final answer: **2 index blocks**.

</details>

**50.** A 1 TB disk uses 4 KB blocks. What is the size of a free-space bitmap tracking every block (1 bit/block)?

A. 32 MB
B. 16 MB
C. 64 MB
D. 8 MB

<details><summary>Answer</summary>

**A — 32 MB.** A free-space bitmap dedicates exactly 1 bit per block to mark it free or allocated — compact and fast to scan, but its own size still scales with the number of blocks on the disk, which is why very large disks with small block sizes need non-trivial bitmap storage.

Formula: `Number of blocks = disk size / block size`; `Bitmap size (bytes) = number of blocks / 8`

| Step | Computation |
|---|---|
| Number of blocks | 2⁴⁰ / 2¹² = 2²⁸ = 268,435,456 |
| Bitmap size (bits) | 268,435,456 bits |
| Bitmap size (bytes) | 268,435,456 / 8 = 33,554,432 bytes |
| Bitmap size (MB) | ≈ 32 MB |

Final answer: **32 MB**.

</details>

---

## Module 9: I/O Management

**51.** A CPU polls a device every 1 ms; each poll takes 0.05 ms regardless of outcome. Over 1 second (1,000 polls), what percentage of time is spent on polling overhead?

A. 5%
B. 0.5%
C. 50%
D. 10%

<details><summary>Answer</summary>

**A — 5%.** In polling-based I/O, the CPU repeatedly checks a device's status register whether or not the device is actually ready — every poll costs CPU time regardless of outcome, which is why interrupt-driven I/O (only reacting when there's real work) is usually more efficient.

Formula: `Overhead % = (polls/sec × cost per poll) / 1 second × 100`

| Quantity | Value |
|---|---|
| Polls per second | 1,000 |
| Cost per poll | 0.05 ms |
| Total overhead | 1,000 × 0.05 ms = 50 ms |
| Fraction of 1 s (1,000 ms) | 50 / 1,000 = 5% |

Final answer: **5%**.

</details>

**52.** A DMA transfer moves 1 MB of data at a bus transfer rate of 100 MB/s. How long does the transfer take?

A. 10 ms
B. 1 ms
C. 100 ms
D. 1 s

<details><summary>Answer</summary>

**A — 10 ms.** DMA (Direct Memory Access) lets a device transfer data to/from memory directly over the bus without the CPU copying every byte — the CPU is freed up during the transfer, and the transfer's duration is governed purely by data size and bus bandwidth.

Formula: `Transfer time = Data size / Transfer rate`

Step 1 → 1 MB / 100 MB/s = 0.01 s
Step 2 → 0.01 s = 10 ms

Final answer: **10 ms**.

</details>

**53.** Interrupt-driven I/O handles each 512-byte block with 2 μs overhead per interrupt. Transferring a 1 MB file requires `1 MB / 512 B = 2,048` interrupts. What is the total interrupt overhead?

A. ≈4.1 ms
B. ≈2 ms
C. ≈8.2 ms
D. ≈1 ms

<details><summary>Answer</summary>

**A — ≈4.1 ms.** In interrupt-driven I/O, the device signals the CPU once each unit of data (here, each 512-byte block) is ready — unlike DMA, the CPU is interrupted and handles each block individually, so overhead scales with the number of blocks, not just total data size.

Formula: `Total interrupt overhead = number of interrupts × overhead per interrupt`

| Quantity | Value |
|---|---|
| File size | 1 MB |
| Block size | 512 B |
| Number of interrupts | 1 MB / 512 B = 2,048 |
| Overhead per interrupt | 2 μs |
| Total overhead | 2,048 × 2 μs = 4,096 μs ≈ 4.1 ms |

Final answer: **≈4.1 ms**.

</details>

**54.** A producer fills a buffer in 5 ms; a consumer processes it in 3 ms. Using double buffering (overlapped), the cycle time is `max(5,3)=5 ms`; without it (sequential, single buffer), the cycle time is `5+3=8 ms`. What is the throughput improvement factor from double buffering?

A. 1.6×
B. 1.67×
C. 2×
D. 1×

<details><summary>Answer</summary>

**A — 1.6×.** Double buffering lets the producer fill one buffer while the consumer drains the other, overlapping their work instead of forcing strict fill-then-drain alternation — the cycle time becomes the *slower* of the two stages rather than their sum.

Formula: `Speedup = Sequential (single-buffer) cycle time / Overlapped (double-buffer) cycle time`

Step 1 → Single-buffer cycle = producer + consumer = 5 + 3 = 8 ms
Step 2 → Double-buffer cycle = max(producer, consumer) = max(5,3) = 5 ms
Step 3 → Speedup = 8 / 5 = 1.6

Final answer: **1.6× throughput improvement**.

</details>

---

## Module 10: Protection and Security

**55.** A system has 50 subjects and 30 objects. How many cells does its full access control matrix contain?

A. 1,500
B. 80
C. 50
D. 30

<details><summary>Answer</summary>

**A — 1,500.** The access control matrix models protection as a grid: rows are subjects (users/processes), columns are objects (files/resources), and each cell holds the access rights that subject has over that object — so the matrix's size scales with subjects times objects.

Formula: `Total cells = number of subjects × number of objects`

Step 1 → 50 × 30 = 1,500

Final answer: **1,500 cells** (one cell per subject-object pair).

</details>

**56.** An 8-character password uses only lowercase letters and digits (36 possibilities/position): `36⁸ ≈ 2.82 × 10¹²` combinations. At 10⁹ brute-force attempts/sec, approximately how long to exhaust the space?

A. ≈47 minutes
B. ≈3.5 minutes
C. ≈3.5 seconds
D. ≈8 hours

<details><summary>Answer</summary>

**A — ≈47 minutes.** Password strength against brute force depends on the size of the keyspace (character set raised to the password length) relative to the attacker's guess rate — a bigger keyspace or faster guessing both directly change how long exhaustive search takes.

Formula: `Time to exhaust = keyspace size / attempts per second`

| Quantity | Value |
|---|---|
| Keyspace size | 36⁸ ≈ 2.82 × 10¹² |
| Attack rate | 10⁹ attempts/sec |
| Time (seconds) | 2.82×10¹² / 10⁹ = 2,820 s |
| Time (minutes) | 2,820 / 60 ≈ 47 minutes |

Final answer: **≈47 minutes**.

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

**A — 15.** A hypervisor must reserve some host memory for each VM's own virtualization overhead (device emulation, VM metadata, etc.) on top of the RAM it actually gives the guest OS — so the real "cost" per VM is its allocated RAM plus that overhead, and the host can only fit as many whole VMs as this effective size allows.

Formula: `Max VMs = ⌊host RAM / effective RAM per VM⌋`

Step 1 → Effective RAM per VM = 4 GB × 1.05 ≈ 4.2 GB
Step 2 → 64 GB / 4.2 GB ≈ 15.24
Step 3 → Floor to whole VMs (fractional VMs aren't possible) = 15

Final answer: **15 VMs**.

</details>

**58.** Containers need only ≈256 MB of overhead-equivalent each (sharing the host kernel, much lighter than a VM). On the same 64 GB host, how many such overhead-equivalent container slots fit (for comparison with MCQ 57's 15 VMs)?

A. 256
B. 64
C. 128
D. 512

<details><summary>Answer</summary>

**A — 256.** Containers share the host's kernel instead of each running a full guest OS, so their per-instance overhead is far smaller than a VM's — this is the core reason container density on a given host is dramatically higher than VM density.

Formula: `Max container slots = host RAM / overhead-equivalent per container`

Step 1 → Convert host RAM to MB: 64 GB = 65,536 MB
Step 2 → 65,536 MB / 256 MB = 256

Final answer: **256 container slots** — a concrete illustration of containers' much higher density versus VMs' 15 (MCQ 57), for the same host resources (ignoring actual application memory in both cases, purely comparing overhead-equivalent slots).

*Coverage note: the basics of distributed OS design and the conceptual contrast between containers and VMs are covered qualitatively elsewhere (see the Cloud Computing and Distributed Systems question banks for SLA, scheduling, and consistent-hashing numerics); this module's own syllabus scope is mostly architectural overview.*

</details>
