# Operating Systems - Revision

## Index

- **Q12.** Explain processes and threads. Draw a process-state diagram showing ready, running, and waiting states, with the events that cause each transition.
  - FAQ -- How do you check what process is running using its PID on a normal laptop? How do you check PIDs inside a container and inside a VM? Who actually assigns the PID?
  - FAQ 12.1 -- From a developer's perspective, in what scenarios do we use processes and in what scenarios do we use threads while coding?
  - FAQ 12.2 -- What are the considerations and precautions while handling processes and threads?
  - FAQ 12.3 -- While coding, how do process state transitions actually happen?
  - FAQ 12.4 -- How do training an ML model and image processing keep the CPU busy all the time? (Why are they CPU-bound?)
  - FAQ 12.5 -- How do you check what process is running using its PID on a normal laptop? How do you check PIDs inside a container and inside a VM? Who actually assigns the PID?
  - FAQ 12.6 -- PRACTICAL ASSIGNMENT: open an app, find its PID and thread count, inspect individual threads (TIDs) with Process Explorer, watch its CPU, memory, and network usage, then end it and see what changes.
  - FAQ 12.7 -- What is a socket? Define the types of sockets and explain the role of a socket - with PID lookup on Windows XAMPP vs a remote Ubuntu server, and the commands to identify Unix sockets vs TCP sockets.

- **Q13.** Explain the four necessary conditions for deadlock using two transactions that acquire locks in opposite order. Compare prevention, avoidance, and detection.
  - FAQ 13.1 -- To prevent deadlock, must we break all 4 conditions, or is breaking just one condition enough?
  - FAQ 13.2 -- What is deadlock (simple definition)? What does Peterson's solution say, and how do its turn and flag variables guarantee mutual exclusion between two processes? How does this map to a developer's real pessimistic-locking code?

- **Q14.** Compare FCFS, SJF, and Round Robin. For processes P1=5, P2=3, and P3=1 with arrival time 0, draw the Gantt charts and calculate average waiting time. Use quantum 2 for Round Robin and initially queue processes in P1, P2, P3 order.

- **Q15.** Explain paging, virtual memory, page faults, and thrashing. What happens from the moment a program accesses a page that is absent from RAM?
  - FAQ 15.1 -- While coding, how does our program affect paging and virtual memory?
  - FAQ 15.2 -- In what scenarios do we need virtual memory?
  - FAQ 15.3 -- When does thrashing happen? Connect with real life and with programming/coding cases.
  - FAQ 15.4 -- In virtual memory, how does the OS decide which program (data) is not needed and should be moved to disk? For example, on a server running many products/services, how does it decide what to transfer?
  - FAQ 15.5 -- What is paging? Walk through, step by step, how the OS handles a page fault from the moment a program accesses a missing page - now seen as a DevOps engineer watching it happen on a real production server (PHP-FPM/Laravel), with the commands used to diagnose it and how swap is actually set up.
  - FAQ 15.6 -- Explain memory allocation strategies - first fit, best fit, and worst fit - and how each relates to internal and external fragmentation. How do you check which one Ubuntu/a Laravel server actually uses, and what do you control as DevOps?

- **Q17.** Explain RAID levels (RAID 0, 1, 5, 10) and what problem each one solves.

- **Q18.** Explain file allocation methods - contiguous, linked, and indexed allocation.

- **Q19.** How does a DevOps engineer configure and troubleshoot swap, virtual memory, software RAID, and file allocation on Ubuntu? List 20 useful Linux commands - for each, show sample output, explain what it means, and say when to use it.

- **Q20.** Explain user mode and kernel mode. What is the use of having two modes? Give a real-time application example of a mode switch.
  - FAQ 20.1 -- On a real Ubuntu/Laravel server, where exactly do user mode and kernel mode sit, and how do I observe the switch with DevOps commands (`ps`, `strace`, `top`, `namei`)?

---

## Deep Dive: Processes, Threads, PIDs, and Sockets (notes for Q12 and its FAQs)

### FAQ 12.6 -- Practical assignment walk-through

- Open Task Manager and check PIDs -- practical task.
- Show the thread count -- practical task.
- Understand why Chrome has multiple PIDs:
  - Multiple PIDs cover webpage content in tabs, graphics, network requests, and extensions.
  - Network request examples: search, login, watch, upload, download -- calling an API and a database. Full flow: `Chrome -> Laravel API -> MariaDB -> Laravel API -> Chrome`.
  - A network request happens only when a database or API call happens; if the activity stays inside the browser, no network request/filter fires.
  - Extension examples: AdBlock, Grammarly, Bitwarden.
    - Grammarly -- checks spelling and grammar while you draft an email in a Gmail tab.
    - Bitwarden -- fills in saved usernames and passwords when you open a login page.
- Understand how multiple threads work:
  - Downloading a PDF while booking, playing music while searching a trip, uploading a photo while composing an email, staying on a video call while searching docs.
  - A CPU core or worker runs threads in parallel.
- Understand what threads share:
  - All threads (several tasks) share memory, the way all tasks share the same Chrome process's memory.
  - Each thread has its own stack, CPU register state, and program counter.
  - Threads exchange info using IPC - Apache (`httpd.exe`), PHP-FPM, and MariaDB (`mysqld.exe`) run on Ubuntu or show in Task Manager and exchange information as data is fetched from the DB.
  - **Remember:** a PID tells you which process is doing the work. A socket is one way those processes can send information to each other.
  - A Unix socket lets processes communicate on the same machine. A TCP socket can connect processes on the same machine or across a network.
  - **Remember:** the PID identifies the process. The socket is where data is sent and received.
  - Command: `sudo ss -xlpn | grep -i php`
  - Output: `u_str LISTEN ... /run/php/php8.4-fpm.sock ... users:(("php-fpm8.4",pid=24112,fd=8))`
  - More on sockets: see FAQ 12.7 -- What is a socket? Define the types of sockets and explain the role of a socket - with PID lookup on Windows XAMPP vs a remote Ubuntu server, and the commands to identify Unix sockets vs TCP sockets.
- How each thread keeps its own local variables, stack, and CPU registers:
  - **Local variable** -- a value or reference used within a function or block.
  - **Stack** -- stores active function call frames, which can hold local variables and return addresses.
  - **CPU register** -- a tiny, fast storage location inside the CPU used while executing instructions.
  - **PC (Program Counter)** -- a CPU register that tracks the address of the next instruction to execute.

### HolidayLandmark scenarios used throughout this section

- File uploads and email notifications.
- Slow queries and heavy calculations.
- Threads and shared memory.
- Running and idle states.
- Example flow: open the dashboard, then query a booking request.

### 1. Processes and PIDs

- **Q1.** In computer organization, what are the stack, CPU registers, and the program counter? Where is each located, and what role does it play during program execution?
- **Q2.** Why does Google Chrome have multiple PIDs?
- **Q3.** Does a PID change when a process becomes idle?
- **Q4.** What is the difference between PID and PPID?
- **Q5.** Can a PHP-FPM worker be busy even when its CPU usage is low?

### 2. Threads

- **Q5.** If Chrome process PID 4200 shows 23 threads in Task Manager, what does that mean?
- **Q6.** What do threads inside the same process share, and what does each thread have of its own?
- **Q7.** Can two threads execute at the same time on one CPU core?
- **Q8.** Does a slow HolidayLandmark request block every other request?

### 3. Containers and PIDs

- **Q9.** Does a Docker container have a PID?
- **Q10.** Why can two containers on the same Linux host both show PID 1?
- **Q11.** What happens when PID 1 exits inside a container?
- **Q12.** Can one container run multiple processes and threads?
- **Q13.** What is the relationship between a Container ID and the host PID of its main process?
- **Q14.** How can you explain the difference between a Container ID and a PID using a restaurant kitchen example?
- **Q15.** How are process IDs (PIDs) assigned in an AWS virtual machine and its Docker containers? How does this compare with how Windows assigns PIDs and displays them in Task Manager?
- **Q16.** What is the difference between a host PID and a namespace-local PID, and why can the same process have both?

### 4. Practical Docker questions

- **Q15.** How do you find a running container's ID and name?
- **Q16.** How do you find the host PID of a container's main process?
- **Q17.** How do you check which process is PID 1 inside a container?
- **Q18.** How do you verify that host PID 28740 and container PID 1 identify the same running process?
- **Q19.** How do you check the thread count of a process on the Ubuntu host?

### 5. CPU-bound and I/O-bound

- **Q20.** Chrome on Windows 10 -- Which is CPU-bound: a heavy JavaScript calculation or a slow download? How would Task Manager show the difference?
- **Q21.** HolidayLandmark on Ubuntu EC2 -- For a PHP-FPM worker (process PID 24111), which is CPU-bound and which is I/O-bound: calculating booking totals or waiting for MariaDB?

### 6. How a race condition and the lost-update problem happen

- **Q22.** HolidayLandmark -- How can a race condition occur when two admins read the same pending booking and one confirms it while the other cancels it? (Two admins update the same booking.)
- **Q23.** Chrome shopping cart -- How can adding different items to the same cart in two Chrome tabs at nearly the same time cause one item to disappear?

### 7. Solving a race condition using a critical section

- **Q23.** Chrome shopping cart: how can adding different items to the same cart from two Chrome tabs cause one item to disappear, and how can atomic database updates prevent it? (Solving a race condition and the lost-update problem.)
- **Q24.** HolidayLandmark: how can one admin's update overwrite another's when both try to confirm or cancel the same pending booking, and how can a database row lock prevent it? (Solving a race condition and the lost-update problem.)

### 8. Deadlock and starvation -- HolidayLandmark booking confirmation email

1. How can a booking request and an email worker cause a deadlock in HolidayLandmark?
2. How can urgent booking jobs cause a confirmation email to experience starvation in HolidayLandmark?

---

## OS Core Definitions Outline

- **OS definition** -- what it is, what it manages, example.
- **Practical assignment** -- open an app, find its PID and thread count, watch its CPU, memory, and network usage, then end it and see what changes.
- **Program** -- definition, examples.
- **Process** -- definition, examples.
- **Program vs Process (quick recall):**
  - Code you write in VS Code (`app.py`, a Node/Laravel project) = **program** (file on disk).
  - Run it (`python app.py`, `npm run build`) = **process** (in memory, gets a PID; ends when the command finishes).
  - Production: after deployment, starting the service (`systemctl start`, `pm2 start`, container start) creates the process. On Linux, see its PID with `top` (or `ps aux | grep <app>`).
  - Laravel commands that start processes: `artisan serve` (dev server), `queue:work` / `queue:listen` (queue workers), `schedule:work` (scheduler), `reverb:start` (WebSocket server), `horizon` (queue manager), `octane:start` (app server). Each one gets its own PID.
- **Process states.**
- **Process-state diagram.**
- **Transitions** and the events that cause them.
- **Real-life analogy:** patients in a clinic.

---

## FAQ 12.1 -- From a developer's perspective, when do we use processes vs threads while coding?

- Two kinds of work decide the choice -- define each, with an example:
  - **CPU-bound work** -- definition and example.
  - **Input/output-bound work** -- definition and example.
- **When to use THREADS** -- definition, simple explanation, example.
- **When to use PROCESSES** -- definition, simple explanation, example.
- Developer scenarios for threads: downloading a file while calling an API.
- Python example:
  - **I/O-bound** -- `sleep`.
  - **CPU-bound** -- a `for` loop.

## FAQ 12.2 -- What are the considerations and precautions while handling processes and threads?

- Race condition.
- Resolve using a critical section.
- Deadlock.
  - **Holiday package example:** package = landmark ticket (R1) + hotel room (R2). Customer A locks the ticket, Customer B locks the room. A waits for the room, B waits for the ticket, so both wait forever.
  - **4 conditions:** mutual exclusion (one lock per row), hold and wait (A holds the ticket, waits for the room), no preemption (a lock can't be taken away), circular wait (A waits for B, B waits for A).
  - **Fix:** always lock the ticket first, then the room (breaks circular wait). The DB also detects the cycle, aborts one transaction, and the app retries it.
- Starvation.
