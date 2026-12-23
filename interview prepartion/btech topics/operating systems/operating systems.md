# SUBJECT 3: OPERATING SYSTEMS

How each answer is written: Definition -> 1 to 3 simple lines (the line you can say directly in interview) Example    -> a real-life example that connects to the definition Then code / calculation / table wherever the question asks for it.

## INDEX - ALL QUESTIONS AND FOLLOW-UP FAQs

- **Q12.** Explain 3
  - **FAQ 12.1** -- From a developer's perspective, in what scenarios do we use processes and in what scenarios do we use threads while coding?
  - **FAQ 12.2** -- What are the considerations and precautions while handling processes and threads?
  - **FAQ 12.3** -- While coding, how do process state transitions actually happen?
  - **FAQ 12.4** -- How do training an ML model and image processing keep the CPU busy all the time? (Why are they CPU-bound?)
  - **FAQ 12.5** -- How do you check what process is running using its PID on a normal laptop? How do you check PIDs inside a container and inside a VM? Who actually assigns the PID?
  - **FAQ 12.6** -- PRACTICAL ASSIGNMENT - Open an app, find its PID and thread count, inspect individual threads (TIDs) with Process Explorer, watch its CPU, memory, and network usage, then end it and see what changes.
  - **FAQ 12.7** -- What is a socket? Define the types of sockets and explain the role of a socket - with PID lookup on Windows XAMPP vs a remote Ubuntu server, and the commands to identify Unix sockets vs TCP sockets.

- **Q13.** Explain the four necessary conditions for deadlock using two transactions that acquire locks in opposite order. Compare prevention, avoidance, and detection.
  - **FAQ 13.1** -- To prevent deadlock, must we break all 4 conditions, or is breaking just one condition enough?
  - **FAQ 13.2** -- What is deadlock (simple definition)? What does Peterson's solution say, and how do its turn and flag variables guarantee mutual exclusion between two processes? How does this map to a developer's real pessimistic-locking code?

- **Q14.** Compare FCFS, SJF, and Round Robin. For processes P1=5, P2=3, and P3=1 with arrival time 0, draw the Gantt charts and calculate average waiting time. Use quantum 2 for Round Robin and initially queue processes in P1, P2, P3 order.

- **Q15.** Explain paging, virtual memory, page faults, and thrashing. What happens from the moment a program accesses a page that is absent from RAM?
  - **FAQ 15.1** -- While coding, how does our program affect paging and virtual memory?
  - **FAQ 15.2** -- In what scenarios do we need virtual memory?
  - **FAQ 15.3** -- When does thrashing happen? Connect with real life and with programming / coding cases.
  - **FAQ 15.4** -- In virtual memory, how does the OS decide which program (data) is not needed and should be moved to disk? For example, on a server running many products/services, how does it decide what to transfer?
  - **FAQ 15.5** -- What is paging? Walk through, step by step, how the OS handles a page fault from the moment a program accesses a missing page - now seen as a DevOps engineer watching it happen on a real production server (PHP-FPM / Laravel), with the commands used to diagnose it and how swap is actually set up.
  - **FAQ 15.6** -- Explain memory allocation strategies - first fit, best fit, and worst fit - and how each relates to internal and external fragmentation. How do you check which one Ubuntu / a Laravel server actually uses, and what do you control as DevOps?

- **Q16.** Solve the producer-consumer problem with a bounded buffer using semaphores. Explain the roles of empty, full, and mutex.

- **Q17.** Explain RAID levels (RAID 0, 1, 5, 10) and what problem each one solves.

- **Q18.** Explain file allocation methods - contiguous, linked, and indexed allocation.

- **Q19.** How does a DevOps engineer configure and troubleshoot swap, virtual memory, software RAID, and file allocation on Ubuntu? List 20 useful Linux commands - for each, show sample output, explain what it means, and say when to use it.

- **Q20.** Explain user mode and kernel mode. What is the use of having two modes? Give a real-time application example of a mode switch.
  - **FAQ 20.1** -- On a real Ubuntu/Laravel server, where exactly do user mode and kernel mode sit, and how do I observe the switch with DevOps commands (ps, strace, top, namei)?

### Q12. Explain processes and threads. Draw a process-state diagram showing ready, running, and waiting states, with the events that cause each transition.

Practical Aspect
Open Task Manager and check PIDs
- Press Ctrl + Shift + Esc to open Task Manager.
- If Windows 10 opens it in compact view, click More details at the bottom.
- Open the Processes tab to see running apps and background processes, along with their CPU, memory, disk, and network usage.
- Open the Details tab to see the PID (Process ID) of each process.
- A process is a running instance of a program. Its PID identifies that instance while it is running.
2. Show the thread count
- In the Details tab, right-click any column heading and choose Select columns.
- Check Threads and click OK.
- If a chrome.exe process (for example, PID 4200) shows 23 in the Threads column, that process has 23 threads.
- The Threads column shows the total count for that PID. To see what each thread is doing, you need a tool that shows individual threads.
3. Understand why Chrome has multiple PIDs
- Chrome divides its work across several processes. That is why you may see multiple chrome.exe rows with different PIDs.
- The main browser process manages windows, tabs, and the browser interface.
- Renderer processes handle webpage content.
- The GPU process helps draw graphics and display video.
- The network service process handles internet requests and downloads.
- Chrome can also use separate processes for extensions.
- Separating the work helps contain failures. For example, a renderer can crash while the rest of Chrome stays open.
4. Understand how multiple threads work
- A thread is a unit of execution within a process that the operating system can schedule.
- When you open a webpage, Chrome can fetch data, draw the content it already has, play a video, and respond when you scroll. It distributes this work across threads and processes.
- On different CPU cores, threads can run in parallel. On a single core, the operating system can switch between them.
- This helps Chrome stay responsive while other work is in progress.
5. Understand what threads share
- Threads inside the same process share that process’s memory. For example, the 23 threads in Chrome process PID 4200 share its memory space.
- Each thread has its own stack, CPU register state, and program counter. The program counter tracks where the thread is in its instructions.
- Separate Chrome processes (for example, PID 4200 and PID 5812) have their own memory spaces. They can exchange information through inter-process communication (IPC).
6,HolidayLandmark processes and PIDs
- HolidayLandmark uses multiple PHP-FPM worker processes (for example, PIDs 24110, 24111, and 24112). Each handles one PHP request at a time.
- A PHP-FPM worker (PID 24110) can load trip listings for a tourist.
- A PHP-FPM worker (PID 24111) can load the dashboard for an organizer.
- A PHP-FPM worker (PID 24112) can load My Bookings for another tourist.
- The same worker (PID 24112) can handle a different feature on its next request.
7. File uploads and email notifications
- Choosing a file in a form happens on the user’s device.
- When the browser sends the file to the server, an available PHP-FPM worker (for example, PID 24110) handles the upload request.
- If Laravel queues an email notification, a separate queue worker (for example, PID 24200) can send it in the background.
8. Slow queries and heavy calculations
- A slow database query or heavy calculation keeps the assigned worker (for example, PID 24111) busy for longer.
- Other workers (PIDs 24110 and 24112 in this example) can continue handling requests. If every worker in the pool (PIDs 24110, 24111, and 24112 in this example) is busy, new requests may have to wait.
9. Threads and shared memory
- Threads within the same process share that process’s memory.
- Music app example. One thread can play a song while another lets you browse albums. Both can access details about the currently playing song.
- Video app example. Video playback continues while you browse the video library.
- Messaging app example. A photo downloads while you continue reading the chat.
```text
10.How Does Each Thread Keep Its Own Local Variables, Stack, and CPU Registers?
| What each thread has | How it stays separate | HolidayLandmark example in one process (PID 24111) |
|---|---|---|
| **Local variables** | Each thread has its own function calls. A local variable for a call can be stored in that thread’s stack frame or in a CPU register. | Thread 1 uses `organizerId = 42` to render the dashboard. Thread 2 uses `bookingId = 815` to process a booking. |
| **Stack** | Each thread has its own stack and a stack pointer that tracks its current position. The stack holds information about active function calls. | Thread 1 has `renderDashboard() → loadSummary()` on its stack. Thread 2 has `processBooking() → calculateTotal()` on its stack. |
| **CPU registers** | Each thread has its own register state. When the CPU switches threads, the operating system saves the outgoing thread’s register state and restores the incoming thread’s state. | Thread 1 can resume calculating the dashboard subtotal. Thread 2 can resume calculating the booking total. |
11 Running and Idle states
```

- When a user opens the HolidayLandmark dashboard, an available worker (for example, PID 24111) becomes Running while it handles the request.
- After sending the response, the same worker (PID 24111) becomes Idle if it has no other request to handle. The dashboard can stay open in the browser.
- If applying a booking filter sends a new API request, the same worker (PID 24111) or another available worker (for example, PID 24112) becomes Running to handle it.
- The same worker (PID 24111) can go from Idle → Running → Idle many times while keeping its PID.
===========QUESTIONS====================
section wise
1. Process and PID interview questions
```text
Q1 In computer organization, what are the stack, CPU registers, and the program counter? Where is each located, and what role does it play during program execution?
| Component | What it is | Where it lives | What it does |
|---|---|---|---|
| **Stack** | An area of memory organized as **Last In, First Out (LIFO)** | In the program’s memory | Tracks active function calls. It can hold local variables, saved values, and return addresses. |
| **CPU registers** | Small, fast storage locations | Inside the CPU | Hold values and addresses the CPU uses directly while executing instructions. |
| **Program counter (PC)** | A special CPU register | Inside the CPU | Tracks the instruction address from which execution continues. |
| **Stack pointer (SP)** | A special CPU register | Inside the CPU | Holds the address of the current top of the stack. |
How they work together in HolidayLandmark
```

1. Call a function. renderDashboard() calls calculateBookingTotal(). The CPU jumps to the function’s instructions, and the program saves a return address so execution can resume in renderDashboard() afterward.
2. Use the stack. The called function can reserve space on the stack for local values and saved registers. The stack pointer tracks the top of that space.
3. Calculate using registers. The CPU can put 2 guests and 1500 rupees per guest in registers, multiply them, and hold 3000 in a register.
4. Return to the caller. The function releases its stack space. Execution continues at the saved return address in renderDashboard().
- **Q1.** Why does Google Chrome have multiple PIDs?

Chrome runs several processes for work such as managing the browser interface, rendering pages, drawing graphics, and handling network requests.
Windows assigns each process its own PID. Several chrome.exe rows can therefore have the same name and different PIDs.
Practical check. Press Ctrl + Shift + Esc → Details and look for the different PIDs next to chrome.exe.
- **Q2.** Does a PID change when a process becomes idle?

The PID stays the same while the process is alive.
Example. A HolidayLandmark PHP-FPM worker (PID 24111) handles the dashboard request, sends the response, and then waits for its next request. It can go from Idle → Running → Idle while keeping PID 24111.
If the worker exits, its PID can eventually be reused. Check the process name and start time when you need to verify that it is still the same instance.
- **Q3.** What is the difference between PID and PPID?

PID identifies a process. PPID identifies its parent process.
Example. A PHP-FPM master process (PID 24090) starts a worker (PID 24111). The worker’s PPID is 24090.
Practical check on Ubuntu. Run ps -o pid,ppid,stat,args -p 24111 using an actual worker PID from your server.
- **Q4.** Can a worker be busy even when CPU usage is low?

Yes. A PHP-FPM worker (PID 24111) can be busy handling a dashboard request while it waits for MariaDB to return query results.
PHP-FPM can report the worker as Running because it has an active request. Linux can show the process sleeping because it is waiting for a result. These describe two different things.
2. Threads interview questions
- **Q5.** If Chrome PID 4200 shows 23 threads, what does that mean?

The Chrome process (PID 4200) contains 23 threads at that moment. The count includes threads that are waiting.
Practical check. In Windows Task Manager, go to Details → right-click a column heading → Select columns → Threads.
- **Q6.** What do threads inside one process share?

Threads share their process’s memory space. Each thread has its own stack and CPU execution state, including its program counter.
Example. In a music app, one thread can play audio while another updates the library interface. Both can access shared information about the song currently playing.
- **Q7.** Can two threads run at the same time on one CPU core?

On one logical CPU, the operating system switches between runnable threads. This lets tasks make progress concurrently.
With multiple logical CPUs, two threads can execute in parallel.
- **Q8.** Does a slow HolidayLandmark request block every other request?

A slow query keeps the assigned PHP-FPM worker (PID 24111) busy. Other available workers (PIDs 24110 and 24112) can still handle requests.
If all workers are busy, new requests may have to wait. A shared bottleneck, such as an overloaded database, can slow several workers at once.

Container and PID interview questions

9.. Does a Docker container have a PID?
- The processes inside the container have PIDs. Docker can report the host PID of the container’s main process.
- With Docker’s default PID namespace isolation, the main process is PID 1 inside the container. The Linux host can see that same process under a different PID.
Where you look	Example PID	What it identifies
Inside the HolidayLandmark container	1	The container’s main process
On the Ubuntu Docker host	28740	The same process as seen by the host
Think of Flat 1 in Building A and Flat 1 in Building B. Each building starts its flat numbering at 1. The full address tells you which flat you mean.
- **Q10.** How can two containers both show PID 1?

- Each container can have its own PID namespace, which gives it a separate view of process IDs.
- A HolidayLandmark web container can have its own PID 1, and a separate Laravel queue container can also have its own PID 1. On the same Linux host, those two processes have different host PIDs.
```text
Think of Flat 1 in Building A and Flat 1 in Building B. Each building starts its flat numbering at 1. The full address tells you which flat you mean.
| Container | First process | PID inside its container | PID on the Linux host |
|---|---|---:|---:|
| HolidayLandmark web | PHP-FPM master | `1` | `28740` |
| HolidayLandmark queue | Laravel queue worker | `1` | `28810` |
```

- **Q11.** What happens when PID 1 exits inside a container?

- The container stops when its main process exits. A configured restart policy can start it again.
- Example. If the main process in your HolidayLandmark queue container is php artisan queue:work and it exits, the queue container stops. A separate web container can remain running.
- **Q12.** Can one container run multiple processes and threads?

- Yes. A container running PHP-FPM can have a master process and several worker processes. Each worker has its own PID, and each process can have one or more threads.
- Example. If PHP-FPM starts directly as the container’s main process, the master can be PID 1 inside the container and its workers can have their own container PIDs.
13.How are process IDs (PIDs) assigned in an AWS virtual machine and its Docker containers?
How does this compare with how Windows assigns PIDs and displays them in Task Manager?
AWS provides the EC2 virtual machine. The operating system inside the VM assigns and manages PIDs. On a Linux VM, Docker typically gives a container its own PID namespace, so the same PHP worker can appear as PID 7 inside the container and PID 24111 on the VM.
On your laptop, Windows assigns PIDs to its own processes, and Task Manager displays them. PIDs are local to their operating system or PID namespace, so the same number can identify different processes in different places.
14.What is the difference between a host PID and a namespace-local PID, and why can the same process have both?
A host PID is the process ID seen by the host operating system. A namespace-local PID is the process ID seen from inside a PID namespace, such as a Docker container.
For example, the Linux kernel on your EC2 VM can assign the same HolidayLandmark PHP worker PID 24111 in the host namespace and PID 7 in the container’s namespace. Both are OS-assigned IDs for the same running process.

15.Chrome on Windows 10 — Which is CPU-bound: a heavy JavaScript calculation or a slow download? How would Task Manager show the difference?

. Google Chrome on Windows 10

| Example | Type | What you may see in Task Manager |
|---|---|---|
| A tab runs a heavy JavaScript calculation. | **CPU-bound.** The browser has the data and spends most of its time doing calculations. | Chrome’s **CPU** usage rises, while **Network** usage can stay low. |
| Chrome downloads a large file over a slow connection. | **I/O-bound.** The download’s speed depends on how quickly data arrives over the network. | Chrome’s **Network** column shows the transfer, while **CPU** usage can stay low. |

**Example:** Image/video processing, training an ML model, finding primes, compressing a big file.

| Type | What to try | What to watch in Task Manager |
|---|---|---|
| **CPU-bound** | Convert a large video to H.264 in VLC using software encoding. The CPU does the work of compressing the video. | VLC’s **CPU** usage rises. The conversion speed depends largely on how quickly the CPU can encode the video. |
| **I/O-bound** | Play a video from a network folder over slow Wi-Fi. If data arrives too slowly, the video buffers. | VLC can use little **CPU** while it waits for video data. **Network** activity may come in bursts. |

16.HolidayLandmark on Ubuntu EC2 — For a PHP-FPM worker(process PID 24111), which is CPU-bound and which is I/O-bound: calculating booking totals or waiting for MariaDB?

HolidayLandmark on Ubuntu AWS EC2

Imagine PHP-FPM worker PID 24111 handles the organizer’s dashboard request.

| Example | Type | What the PHP-FPM worker is doing |
|---|---|---|
| PHP already has the bookings and spends most of its time calculating totals. | **CPU-bound.** | The worker uses CPU time to complete the calculations. |
| PHP sends a query to MariaDB and spends most of its time waiting for the results. | **I/O-bound from PHP’s perspective.** | The worker can use little CPU while it waits, but it remains occupied by that request. |

Downloading 100 web pages, calling APIs, reading files, sending emails, database queries.

17.HolidayLandmark — How can a race condition occur when two admins read the same pending booking and one confirms it while the other cancels it?

HolidayLandmark — Two admins update the same booking

A booking is Pending. Admin A clicks Confirm while Admin B clicks Cancel.
1. Both requests read the booking as Pending.
2. Admin A’s request saves Confirmed.
3. Admin B’s request uses its earlier read and saves Cancelled.
4. Both admins see a success message, but the final status depends on which update saved last.

**Prevent it:** If both actions are allowed only from Pending, make each database update conditional on the status still being Pending. The second request can then show “This booking was already updated.”

18.Chrome shopping cart — How can adding different items to the same cart in two Chrome tabs at nearly the same time cause one item to disappear?

A shopping cart contains one item. You add an item in each of two Chrome tabs at nearly the same time.
1. Both tabs read the same cart with one item.
2. Tab A adds a shirt and saves its copy.
3. Tab B adds shoes and saves its copy, overwriting Tab A’s changes.

**Result:** The cart has two items instead of three. The last save determines which item disappears. This is called a lost update.

20.How can adding different items to the same cart from two Chrome tabs cause one item to disappear, and how can atomic database updates prevent it? (Solving a race condition and the lost update problem)

**How to fix it:** Tab A sends “add a shirt” and tab B sends “add shoes.” The server applies each addition as one database operation. Whichever request goes first, the cart ends up with a hat, a shirt, and shoes.

If adding an item requires multiple steps, the server can lock the cart row in the database while it reads and updates the cart. Both requests use that same database, so the second request waits even if a different PHP process handles it.

21.HolidayLandmark: How can one admin’s update overwrite another’s when both try to confirm or cancel the same pending booking, and how can a database row lock prevent it? (Solving a race condition and the lost update problem)

HolidayLandmark — Two admins update one booking

Use a database transaction with a row lock. In Laravel, you can acquire the lock with lockForUpdate() inside DB::transaction().
1. Admin A’s request locks the booking row, reads Pending, changes it to Confirmed, and commits.
2. Admin B’s request waits for the lock, then reads the latest status, Confirmed.
3. If cancellation is allowed only from Pending, the second request stops and shows “This booking was already updated.”

For this simple status change, you can also use one atomic conditional update.

4. Practical exercise on your Ubuntu Docker host
Step 1. Find a running container.
docker ps --format '{{.Names}}'

Use its actual name in place of holidaylandmark-web below.

Step 2. Find the main process’s PID on the host.
docker inspect --format '{{.State.Pid}}' holidaylandmark-web

Example output: 28740.

Step 3. Check PID 1 from inside the container.
docker exec holidaylandmark-web cat /proc/1/status

Look for the Name and Pid lines. With the default separate PID namespace, the Pid line shows 1.

Step 4. Match both PIDs from the host.
ps -p 28740 -o pid,ppid,nlwp,stat,args
rg '^NSpid:' /proc/28740/status

- Replace 28740 with the host PID you found in Step 2.
- NLWP shows the number of threads in that process.
- If NSpid shows 28740 1, you have verified that host PID 28740 and container PID 1 identify the same running process
1. How Docker identifies the container
- Docker identifies a container by its Container ID. You can also refer to it by its container name, such as holidaylandmark-web.
- When you run docker ps, the CONTAINER ID column identifies the container.
2. What the host PID identifies
- The host PID identifies the container’s main process as seen by the Linux host.
- For example, Docker might identify holidaylandmark-web as container a1b2c3d4e5f6. Its main process might be PID 28740 on the host and PID 1 inside the container.
- To see the host PID, run docker inspect --format '{{.State.Pid}}' holidaylandmark-web.

Real-life example — A restaurant kitchen
Imagine HolidayLandmark runs inside Kitchen No. 12 in a food court.
- Kitchen No. 12 = Container ID a1b2c3d4e5f6. It identifies the entire kitchen.
- Head chef’s badge No. 28740 = Host PID 28740. It identifies the head chef working in that kitchen. In HolidayLandmark, the head chef represents the main PHP-FPM process.
- Other cooks have their own badges. They represent the PHP-FPM worker processes. One cook can prepare trip listings while another handles the organizer dashboard.

#### Operating System

**Definition:** System software that manages hardware (CPU, memory, disk, devices) and gives programs a simple way to use it.
**Example:** Windows, Linux, Android - like a hotel manager who assigns rooms (memory) and staff (CPU) to guests (programs).

#### Program

**Definition:** A passive set of instructions stored on disk.
**Example:** chrome.exe sitting on your hard disk.

#### Process

**Definition:** A program in execution - it has its own memory space, code, data, open files, and a Process Control Block (PCB).
**Example:** Opening Chrome twice creates two separate processes; if one crashes the other keeps running.

#### Difference between Program and Process

**Simple:** A program is the recipe written on paper. A process is the cook actually cooking that recipe in the kitchen right now.

```text
   Feature            | Program                          | Process
   -------------------+----------------------------------+----------------------------------
   What it is         | Passive file of instructions     | Active instance of a program
                      | (code on disk)                   | running in memory
   Where it lives     | Disk / SSD (app.py, chrome.exe)  | RAM + CPU (loaded by the OS)
   Lifetime           | Exists until the file is deleted | Starts when run, ends on exit/kill
   Identity           | File name / path                 | PID given by the OS kernel
   Resources          | None (just bytes on disk)        | Memory space, CPU time, open
                      |                                  | files, sockets, threads, PCB
   State              | No state                         | New/Ready/Running/Waiting/Terminated
   Count              | One file                         | Many processes from one program
                      |                                  | (Chrome opened twice = 2 PIDs)
```

**Developer example:**
- While you write `app.py` or a Laravel/Node project in VS Code, it is only a **program** - files saved on disk.
- When you run `python app.py`, `php artisan serve`, or `npm run build`, the OS loads that code into memory, gives it a **PID**, and it becomes a **process**. When the command finishes (or you press Ctrl+C), the process ends - the program file stays on disk.

**Production example:**
- On a server, deployment copies the code (program) to the machine. When the service starts (`systemctl start php8.4-fpm`, `pm2 start app.js`, `gunicorn app:app`, or a Docker container starting), it becomes running process(es).
- See them on Linux:

```bash
top                          # live view: PID, USER, %CPU, %MEM, COMMAND (press q to quit)
ps aux | grep -E "python|node|php-fpm"   # find the PID of your app's process
pgrep -a node                # PID + command line of node processes
```

**Laravel commands that start background processes:**

| Command | What it starts | Thread or process? |
|---|---|---|
| `php artisan serve` | Laravel development server | Server process |
| `php artisan queue:work` | Persistent queue worker | Process |
| `php artisan queue:listen` | Queue listener | Process |
| `php artisan schedule:work` | Scheduler process | Process |
| `php artisan reverb:start` | WebSocket server | Process |
| `php artisan horizon` | Queue management system | Process |
| `php artisan octane:start` | Long-running application server | Server process(es) |

Each command turns Laravel code (the program) into a running process with its own PID. Check it with `ps aux | grep artisan` or `top`.

**Interview line:** "A program becomes a process when the OS loads it into memory and starts executing it; one program can create many processes, each with its own PID."

#### Thread

**Definition:** The smallest unit of execution inside a process. Threads of the same process share its memory and files but each has its own stack, registers, and program counter.
**Example:** In MS Word, one thread takes your typing, another does spell check, another auto-saves - all on the same document.

```text
   Feature            | Process                     | Thread
   -------------------+-----------------------------+-------------------------
   Memory             | Own separate memory         | Shares process memory
   Creation cost      | Heavy (slow)                | Light (fast)
   Communication      | IPC (pipes, sockets) - slow | Shared variables - fast
   Crash effect       | Others not affected         | Can crash whole process
   Context switch     | Slower                      | Faster
```

#### Process states

**Definition:** The stages a process passes through during its life.
**New:** process is being created.
**Ready:** loaded in memory, waiting for the CPU.
**Running:** instructions are executing on the CPU.
**Waiting:** (blocked) waiting for an event such as I/O completion.
**Terminated:** finished execution.

Process-state diagram:

```text
                  admitted                     exit
     +-----+  ---------------> +-------+    +---------+ -----> +------------+
     | NEW |                   | READY | -->| RUNNING |        | TERMINATED |
     +-----+                   +-------+    +---------+        +------------+
                                 ^  ^  scheduler  |  |
                                 |  |  dispatch   |  |
                                 |  +-------------+  |
                                 |   interrupt /     |
                                 |   time slice over |
                                 |                   | I/O or event wait
                                 |  I/O or event     v
                                 |  completed   +---------+
                                 +------------- | WAITING |
                                                +---------+
```

Transitions and the events that cause them: New     -> Ready      : OS admits the process (memory allocated). Ready   -> Running    : CPU scheduler dispatches it. Running -> Ready      : time quantum expired / higher-priority process arrives (interrupt / preemption). Running -> Waiting    : process requests I/O or waits for an event (e.g. reading a file, waiting for keyboard input). Waiting -> Ready      : the I/O or event completes. (It goes to READY, not directly to Running.) Running -> Terminated : process finishes or is killed.

Real-life analogy: patients in a clinic - Ready = in the waiting hall, Running = with the doctor, Waiting = sent for a blood test, comes back to the waiting hall (Ready), Terminated = goes home.

##### Q12 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 12.1** -- From a developer's perspective, in what scenarios do we use processes and in what scenarios do we use threads while coding?

#### Two kinds of work (decides the choice)

CPU-bound task
**Definition:** Work that keeps the CPU busy calculating all the time.
**Example:** Image/video processing, training an ML model, finding primes, compressing a big file.

I/O-bound task
**Definition:** Work that spends most of its time WAITING for something outside the CPU - network, disk, database, user.
**Example:** Downloading 100 web pages, calling APIs, reading files, sending emails, database queries.

#### When to use THREADS

**Definition:** Use threads when tasks mostly WAIT (I/O-bound) and need to share the same data quickly. While one thread waits, another runs.
**Simple:** Threads = many hands in the same kitchen, sharing the same ingredients.
**Example:** A restaurant waiter takes order from table 2 while the food for table 1 is cooking - no need to stand and wait.

Developer scenarios for threads:
- Downloading many files / calling many APIs at the same time
- Web servers handling many user requests
- Keeping the UI responsive (a background thread saves the file while the button still works)
- Chat apps: one thread receives messages, another sends
- Background jobs: logging, auto-save, sending notifications

#### When to use PROCESSES

**Definition:** Use processes when tasks are CPU-heavy, or need to be isolated so one crash does not kill the others. Each process gets its own memory and can run on a separate CPU core.
**Simple:** Processes = separate kitchens, each with its own cook and ingredients.
**Example:** Chrome runs each tab as a separate process - if one tab crashes, the other tabs keep working.

Developer scenarios for processes:
- Heavy calculations using all CPU cores (data processing, image resizing, ML preprocessing)
- Running untrusted or unstable code safely (isolation)
- Running separate programs: web server + worker + database
- Parallel batch jobs (convert 1,000 videos, process 1 crore records)

#### Python-specific point - GIL (frequently asked)

**Definition:** The Global Interpreter Lock lets only ONE thread run Python code at a time inside one process.
**Effect:** Threads do NOT speed up CPU-bound Python code, but they DO speed up I/O-bound code (the GIL is released while waiting). For CPU-bound work in Python, use multiprocessing.

Python - measured on this laptop (4 workers):

import time
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

def download(url):               # I/O-bound time.sleep(1)                # pretend network delay return f"done {url}"

def count_primes(limit):         # CPU-bound count = 0 for n in range(2, limit): if all(n % d for d in range(2, int(n ** 0.5) + 1)): count += 1 return count

if __name__ == "__main__":       # REQUIRED for processes on Windows urls = [f"page{i}" for i in range(5)] with ThreadPoolExecutor(max_workers=5) as ex: print(list(ex.map(download, urls)))

jobs = [150_000] * 4
with ProcessPoolExecutor(max_workers=4) as ex: print(list(ex.map(count_primes, jobs)))

```text
   Task                         | One by one | Threads   | Processes
   -----------------------------+------------+-----------+-----------
   5 downloads (I/O-bound)      | 5.0 s      | 1.0 s  <- | -
   4 prime counts (CPU-bound)   | 1.5 s      | 1.7 s  X  | 0.8 s  <-
   (Threads gave NO gain for CPU work because of the GIL; processes used
   multiple cores. Your numbers will differ.)
```

Decision table:
```text
   Scenario                                  | Use        | Reason
   ------------------------------------------+------------+---------------------------
   Many network calls / file reads           | Threads    | Mostly waiting; cheap
   (I/O-bound)                               | (or asyncio)| and share memory
   Heavy maths / image / data crunching      | Processes  | Uses all CPU cores;
   (CPU-bound)                               |            | avoids the GIL
   Tasks must share lots of data quickly     | Threads    | Same memory, no copying
   One task crashing must not affect others  | Processes  | Separate memory
   Keep a desktop/mobile UI responsive       | Threads    | Background work
   Running a separate program/service        | Processes  | Full isolation
   Thousands of tiny concurrent I/O tasks    | asyncio    | Even lighter than threads
```

Interview one-liner: "Threads for I/O-bound work that shares data,
processes for CPU-bound work or when I need isolation. In Python, the GIL
makes this choice even more important."

**FAQ 12.2** -- What are the considerations and precautions while handling processes and threads?

#### Race condition (most important precaution)

**Definition:** When two threads read and change the SAME data at the same time, and the final result depends on who runs first - so updates get lost.
**Example:** Two people book the last train seat at the same second; both see "1 seat available" and both get a confirmation.
**Precaution:** Protect shared data with a Lock (mutex) so only one thread changes it at a time.

import threading, time

balance = 0
lock = threading.Lock()

def deposit(): global balance for _ in range(1000): with lock:                     # remove this line -> wrong result current = balance          # read time.sleep(0)              # thread switch can happen here balance = current + 1      # write

threads = [threading.Thread(target=deposit) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
print(balance)
# with lock    : 4000 (always correct)
# without lock : 2487, 2319 ... (different wrong answer every run)

#### Deadlock

**Definition:** Two threads each hold one lock and wait forever for the other's lock.
**Example:** Two cars on a narrow bridge from opposite sides - neither can move forward.
**Precaution:** Always acquire locks in the SAME order everywhere, keep locks for a short time, and use timeouts: lock.acquire(timeout=2).

**Real-life example - HolidayLandmark holiday package (landmark ticket + hotel room):**

Two customers book the same holiday package. It includes a **landmark ticket (Resource 1)** and a **hotel room (Resource 2)**. To avoid double booking, each booking transaction locks the rows it touches.

```text
   Customer A's transaction              Customer B's transaction
   ------------------------              ------------------------
   LOCK landmark ticket row  (holds R1)  LOCK hotel room row  (holds R2)
   wants hotel room row  ---> held by B  wants landmark ticket row ---> held by A
            |                                      |
            +-------- A waits for B, B waits for A +
                          = DEADLOCK (neither can proceed)
```

**Mutual exclusion** is what makes the waiting happen: only one transaction can hold a row at a time, so the other must wait. It is one of the four Coffman conditions, and a deadlock needs all four at once.

| Condition | In the booking example |
|---|---|
| Mutual exclusion | Only one transaction can lock a ticket or room row at a time. |
| Hold and wait | A holds the ticket while waiting for the room. |
| No preemption | The system can't forcibly take a lock from A or B. |
| Circular wait | A waits for B, and B waits for A. |

**Avoiding it:**
- **Lock in a consistent order** - every booking always locks the landmark ticket first, then the hotel room. Then a cycle can't form.
- **Deadlock detection** - databases detect the cycle and abort one transaction (the "deadlock victim"); PostgreSQL checks after `deadlock_timeout` (1 second by default), and MySQL InnoDB detects it right away. The app then retries the aborted transaction.
- Removing any **one** of the four conditions prevents deadlock. Mutual exclusion usually can't be removed here, because it is what prevents double booking. In practice you break **circular wait** through lock ordering.

#### Starvation

**Definition:** A thread never gets a chance to run because others always get priority.
**Example:** A small customer at a counter that always serves VIPs first.
**Precaution:** Use fair queues / thread pools; avoid holding locks for long.

```text
   Checklist of precautions:
   Area                 | Precaution                                | Why
   ---------------------+-------------------------------------------+------------------------------
   Shared data          | Use Lock / RLock, or thread-safe          | Avoid race conditions
                        | queue.Queue to pass data                  |
   Multiple locks       | Same lock order everywhere; use timeouts  | Avoid deadlock
   Number of workers    | Use a pool (ThreadPoolExecutor /          | Creating thousands of threads
                        | ProcessPoolExecutor) with a limit         | wastes memory and CPU
   Waiting for finish   | Call join() / use "with" executor         | Avoid zombie processes and
                        |                                           | half-finished work
   Errors               | Handle exceptions INSIDE the thread;      | Errors in threads can be
                        | check future.result()                     | silently lost
   Resources            | Close files, DB connections, sockets      | Avoid leaks
                        | (use "with")                              |
   Windows / processes  | Put process code under                    | Otherwise Windows re-runs the
                        | if __name__ == "__main__":                | script endlessly
   Data between         | Pass small, picklable data; use Queue /   | Processes do NOT share
   processes            | Pipe / shared memory                      | memory; copying is costly
   Daemon threads       | Use daemon=True only for background tasks | Daemon threads are killed
                        | that can be stopped any time              | suddenly at exit
   Shutdown             | Give workers a stop signal (Event)        | Clean, predictable exit
   Debugging            | Log thread/process names; avoid print     | Output from many threads gets
                        | mixing                                    | mixed up
   Choosing             | I/O-bound -> threads; CPU-bound ->        | Right tool, real speed-up
                        | processes (GIL in Python)                 |
```

Interview one-liner: "The main risks are race conditions, deadlocks, and
resource leaks. I use locks or thread-safe queues for shared data, a fixed
lock order, worker pools, join(), and proper exception handling."

**FAQ 12.3** -- While coding, how do process state transitions actually happen?

#### Process state transition in code

**Definition:** Every line of your program that starts, waits, or ends a process moves it between the states New -> Ready -> Running -> Waiting -> Terminated. The OS scheduler does the moving; your code TRIGGERS it.
**Simple:** Your code creates, starts, makes the process wait, and finishes it - the OS changes its state at each step.
**Example:** A student (process) - admission form filled (New), waiting in class for the teacher's turn (Ready), answering on the board (Running), sent to the library for a book (Waiting), course completed (Terminated).

```text
   Which code line causes which transition:
   Code you write                         | Transition          | Why
   ---------------------------------------+---------------------+------------------------------
   p = Process(target=worker)             | -> NEW              | Object created, not yet given
                                          |                     | to the OS scheduler
   p.start()                              | NEW -> READY        | OS creates the process and
                                          |                     | puts it in the ready queue
   (scheduler picks it)                   | READY -> RUNNING    | CPU is given to it
   sum(range(10_000_000)) - calculation   | stays RUNNING       | Uses CPU
   time slice over / other process        | RUNNING -> READY    | Preempted by OS
   needs CPU                              |                     | (you don't write this)
   time.sleep(), input(), file.read(),    | RUNNING -> WAITING  | Waiting for timer / I/O /
   requests.get(), lock.acquire(),        |                     | network / lock / another
   p.join()                               |                     | process
   sleep ends / data arrives / lock freed | WAITING -> READY    | Event completed; goes back
                                          |                     | to the ready queue
   function returns / sys.exit() /        | RUNNING ->          | Process finished or killed
   p.terminate()                          | TERMINATED          |
   parent calls p.join()                  | resources cleaned   | Exit status collected (no
                                          |                     | zombie left)
```

import time
from multiprocessing import Process

def worker(): total = sum(range(10_000_000))     # RUNNING  - using CPU time.sleep(2)                      # WAITING  - blocked on a timer print("worker finished")           # RUNNING  again # TERMINATED when function returns

if __name__ == "__main__": p = Process(target=worker)                     # NEW print("created :", p.is_alive(), p.exitcode)   # False None p.start()                                      # -> READY -> RUNNING print("started :", p.is_alive())               # True time.sleep(1.5) print("sleeping:", p.is_alive())               # True (in WAITING) p.join()                                       # parent now WAITING print("finished:", p.is_alive(), p.exitcode)   # False 0 (TERMINATED)

Output:
**created:** False None
**started:** True
sleeping: True
worker finished
finished: False 0

Points to remember:
- is_alive() is True for Ready, Running, AND Waiting - Python cannot tell which one; only the OS knows (seen in Task Manager / `top` / `ps` as R = running, S = sleeping/waiting, Z = zombie).
- exitcode: None = still alive, 0 = finished normally, non-zero = error, negative = killed by a signal.
- Zombie process: the child has TERMINATED but the parent has not collected its exit status (no join()/wait()). Always join() children.
- Orphan process: the parent ends before the child; the OS gives the child a new parent (init/systemd on Linux).
- Threads follow the same states: Thread() = new, start() = ready, running, sleep/lock/I/O = waiting (blocked), function return = terminated.

Interview one-liner: "start() admits the process to Ready, the scheduler
moves it to Running, any blocking call like sleep, I/O, or join moves it
to Waiting, the event completing returns it to Ready, and returning from
the target function terminates it - join() then cleans it up."

**FAQ 12.4** -- How do training an ML model and image processing keep the CPU busy all the time? (Why are they CPU-bound?)

#### Why they are CPU-bound

**Definition:** Once the data is loaded into RAM, these tasks only CALCULATE
- millions or billions of multiply and add operations - and
every next step needs the previous result. There is nothing
to wait for (no network, no disk, no user), so the CPU never
gets a break.
**Simple:** The CPU is busy because the work is pure maths on data that is already in memory - it never has to stop and wait.
**Example:** A student solving 10,000 maths sums with all the questions already on the desk - no waiting for anything, the pen never stops. Compare with ordering food online - you mostly just wait for the delivery (I/O-bound).

#### Image processing - where the calculations come from

An image is a grid of numbers (pixels). Every filter visits every pixel
and does maths with its neighbours.

Full HD image   = 1920 x 1080 = 20,73,600 pixels
Colour (R,G,B)  = x 3          = ~62 lakh values
3x3 blur filter = 9 multiply-adds per value
One image       = ~5.6 crore operations
1,000 photos    = ~5,600 crore operations  -> CPU busy the whole time

Real-life link: the "Portrait / Beauty mode" on a phone camera, Instagram
filters, face detection, and MRI/CT scan enhancement all do this per
pixel.

#### ML model training - where the calculations come from

Training repeats the same 3 steps for every row, for many epochs:
1. **Forward pass:** prediction = weights x features (multiply-adds)
2. **Loss:** compare prediction with the correct answer
3. **Backward pass:** compute gradients and update every weight

**Linear regression:** 1 lakh rows x 100 features x 100 epochs x ~2 = ~200 crore operations
**Neural network:** first layer of an MNIST digit model alone = 784 inputs x 128 neurons = 1,00,352 multiply-adds per image; x 60,000 images = ~600 crore per epoch (forward only); backward pass roughly doubles it; repeat for 10-50 epochs, plus all other layers.

Real-life link: training a spam filter, a recommendation system, or a
face-recognition model can keep all CPU cores at 100% for hours - which
is why GPUs (thousands of small cores doing multiply-adds in parallel)
are used.

Python - measuring how busy the CPU really is:
(process_time = time the CPU actually worked; perf_counter = clock time. If they are almost equal, the CPU was busy the whole time.)

import time, random

def measure(task): wall0, cpu0 = time.perf_counter(), time.process_time() task() wall = time.perf_counter() - wall0 cpu = time.process_time() - cpu0 print(f"{task.__name__}: CPU busy {100 * cpu / wall:.0f}%")

H, W = 600, 800                                   # grayscale "image"
image = [[random.randint(0, 255) for _ in range(W)] for _ in range(H)]

def blur_image():                                 # 3x3 average filter out = [[0] * W for _ in range(H)] for i in range(1, H - 1): for j in range(1, W - 1): s = 0 for di in (-1, 0, 1): for dj in (-1, 0, 1): s += image[i + di][j + dj]    # 9 reads + adds / pixel out[i][j] = s // 9 return out

X = [[random.random() for _ in range(10)] for _ in range(5000)]
y = [sum(row) * 2 + 1 for row in X]

def train_model():                                # gradient descent w, b, lr = [0.0] * 10, 0.0, 0.01 for epoch in range(100): for xi, yi in zip(X, y): pred = sum(wj * xj for wj, xj in zip(w, xi)) + b   # forward err = pred - yi                                    # loss for k in range(10):                                # update w[k] -= lr * err * xi[k] b -= lr * err return w

def download_files():                             # I/O-bound, compare for _ in range(3): time.sleep(0.5)                           # waiting for network

measure(blur_image)       # blur_image: CPU busy 97%
measure(train_model)      # train_model: CPU busy 100%
measure(download_files)   # download_files: CPU busy 0%

```text
   Measured on this laptop:
   Task            | Clock time | CPU worked | CPU busy | Type
   ----------------+------------+------------+----------+-----------
   blur_image      | 0.26 s     | 0.25 s     | ~97%     | CPU-bound
   train_model     | 0.65 s     | 0.66 s     | ~100%    | CPU-bound
   download_files  | 1.50 s     | 0.00 s     | 0%       | I/O-bound
```

One small nuance (frequently asked): real training is not 100% CPU from
start to end. Reading images from disk and decoding them is I/O work - so
frameworks use separate DataLoader workers (processes) to load the next
batch while the CPU/GPU is calculating the current one, keeping the
compute part busy all the time.

Why this matters while coding:
- CPU-bound -> use multiprocessing (all cores), vectorized libraries (NumPy, OpenCV, PyTorch - written in C/C++), or a GPU.
- Threads will not speed it up in Python (the GIL - see FAQ 12.1).
- Do not run heavy training inside a web request; run it as a separate background process or job.

Interview one-liner: "Image processing and ML training are CPU-bound
because they do billions of multiply-add operations on data already in
memory - every pixel or every weight is updated again and again, with
nothing to wait for. So the CPU stays near 100%, and we speed it up with
more cores, vectorized libraries, or GPUs - not with threads."

**FAQ 12.5** -- How do you check what process is running using its PID on a normal laptop? How do you check PIDs inside a container and inside a VM? Who actually assigns the PID?

#### Who assigns the PID (the key fact)

**Definition:** The OPERATING SYSTEM KERNEL assigns a PID to every running program - never Docker, never the application itself. Your laptop also has an OS, and that OS kernel gives a PID to Chrome, VS Code, Docker, and everything else running on it, exactly the same way a server does.
**Simple:** Laptop OS kernel -> assigns the PID. Docker -> only STARTS container processes. Container's own PID namespace -> gives that process its own, separate PID VIEW (see Q12's main process-state answer above for what a process actually is).

The chain, step by step: Laptop OS kernel  -> assigns a real PID to every running program Docker             -> starts the container's processes Container's PID    -> gives the process INSIDE the container its namespace             own, separate PID view (often starting at 1)

#### Real-life example - AWS flat, Linux manager, Docker room

**Definition:** AWS gives you a FLAT (an EC2 VM). Inside that flat, the building manager (Linux, the EC2 instance's own OS) gives every worker/process an ID card called a PID. Docker then builds a separate ROOM inside that flat (a container), and inside that room, the first worker is called PID 1 - a SEPARATE numbering system from the flat manager's own.

```text
   Real life                    | AWS / Docker
   -------------------------------+----------------------------------------
   Building                       | AWS data center
   Flat                           | EC2 VM
   Flat owner/manager             | Linux OS running inside the EC2 VM
   Worker ID card                 | PID
   Room inside the flat           | Docker container
   First worker in the room       | PID 1 (inside that container)
   A named worker                 | The HolidayLandmark application
```

Step by step:
1. You create an EC2 VM in AWS -> AWS gives you a flat.

AWS building
└── EC2 Flat

2. That EC2 VM runs Linux -> Linux is the flat manager; it gives an ID number to every worker/process in the flat.

EC2 Flat
├── Linux manager
├── Worker PID 100 -> Docker
├── Worker PID 120 -> SSH
└── Worker PID 150 -> HolidayLandmark

3. You run Docker -> Docker builds a separate ROOM inside the flat.

EC2 Flat
└── Docker └── Container room

4. Docker starts HolidayLandmark inside that container -> inside the room, the first worker gets ID number 1.

Container room
└── PID 1 -> HolidayLandmark app

5. From OUTSIDE the room, the SAME worker has a different ID - the EC2 Linux manager still calls it PID 150:

EC2 Flat view:        PID 150 -> HolidayLandmark
Container room view:  PID 1   -> HolidayLandmark

It is the same worker, but two different ID systems:
- EC2/host PID  : the ID given by the flat manager (Linux on the EC2 VM) - this is the REAL, host-wide PID.
- Container PID : the ID shown INSIDE the room (the Docker container's own PID namespace) - only meaningful inside that room.

**Simple answer:** AWS creates the flat (the EC2 VM). Linux gives real
PID numbers to every process on that VM. Docker builds a room (the
container) and shows the FIRST process inside that room as PID 1 -
both numbers are correct at the same time, they are just two
different views of one process.

On a normal laptop, Windows or Linux assigns Chrome, VS Code, and
Docker Desktop each a unique PID directly. When Docker starts a
container, the Linux kernel additionally creates a PID NAMESPACE for
that container - the container's first process becomes PID 1 inside
that namespace (this is Q12's PID 1 idea, and the full container-PID
depth is in the Virtualization-and-containers file's Q1/Q2), while the
SAME process also has a different, real PID on the host machine.

#### Checking PIDs on a Windows laptop - click method

1. Press Ctrl + Shift + Esc to open Task Manager.
2. Click "More details" if it opened in simple view.
3. Open the Processes tab.
4. Right-click a column heading (e.g. "Name") -> "Select columns".
5. Tick "PID (Process identifier)" -> OK.
You now see a PID column next to every running application.

#### Checking PIDs on a Windows laptop - command method

> tasklist
Image Name                     PID Session Name        Session#    Mem Usage
========================= ======== ================ =========== ============
chrome.exe                    4520 Console                    1    250,120 K
Code.exe                      6812 Console                    1    320,480 K
docker-desktop.exe            7310 Services                   0    180,220 K

> tasklist /fi "PID eq 4520"      # find one process BY its PID

`tasklist` lists every currently running process together with its
PID.

#### Checking PIDs on Linux or macOS

$ ps aux
USER   PID  %CPU %MEM     COMMAND
john  1200  1.2  3.4  /Applications/Google Chrome.app
john  1450  0.4  1.2  /Applications/Visual Studio Code.app
root  1800  0.2  0.8  dockerd

$ ps aux | grep -i chrome          # find one app by name
$ ps -p 1450 -o pid,user,cmd       # details for one known PID

`ps` lists active processes and their PID; `-p` selects one process
directly by the PID you already know.

#### Checking PIDs inside a CONTAINER (two different views, same process)

Step 1 - from the laptop/host, list running containers: $ docker ps CONTAINER ID   IMAGE                  PORTS                    NAMES a1b2c3d4e5f6   holidaylandmark:latest 0.0.0.0:8080->8080/tcp   holidaylandmark

Step 2 - see that container's processes, FROM THE HOST's point of view: $ docker top holidaylandmark UID   PID    PPID   C   STIME   TTY     TIME     CMD root  1490   1480   0   10:12   ?       00:00:05 python app.py root  1520   1490   0   10:12   ?       00:00:02 python worker.py

Step 3 - see the SAME processes, FROM INSIDE the container: $ docker exec -it holidaylandmark ps aux USER   PID  COMMAND root     1  python app.py root    20  python worker.py

Both are correct at the same time : inside the container the main app
is PID 1 (its own PID namespace); from the host, `docker top` shows
that exact same process as PID 1490 (the host's own, real PID). One
running process, two valid PID numbers, because each belongs to a
different PID namespace.

#### Checking PIDs inside a VM

A VM has its OWN guest OS kernel, so it keeps a completely separate
process table from the host - there is no "two views of one process"
here, unlike the container case above. $ ssh user@vm-ip $ ps aux          # exactly the same command as a normal Linux laptop, # because to the VM's own kernel, it IS a normal # Linux machine

#### VM vs container - PID assignment, side by side

```text
   Item                | VM                              | Container
   ----------------------+-----------------------------------+--------------------------------
   What it is            | A full virtual computer with its  | An isolated application
                        | own OS                              | environment on the host OS
   OS kernel              | Has its own GUEST OS kernel        | Shares the HOST's Linux kernel
   PID assignment         | The VM's own OS assigns PIDs       | Host kernel assigns the real
                        | inside the VM, independently        | PID; the container's PID
                        | of the host                          | namespace shows its own view
   Check command, inside  | ps aux (after SSH-ing in)          | docker exec -it container
                        |                                      | ps aux
   Check command, from    | SSH into the VM, then ps aux       | docker top container
   outside                |                                      |
```

**Why the difference exists:** a VM boots a full OS, so it has its own
real process table, completely separate from the host's. A container
does NOT boot a full OS - it shares the host's kernel, but the kernel
gives it an isolated PID NAMESPACE, so the same process can honestly
be "PID 1" inside and some other PID on the host, at the same time.

#### Practical flow, start to finish

Laptop OS
└── Docker Desktop / Docker Engine └── Container: holidaylandmark ├── PID 1  -> HolidayLandmark app └── PID 20 -> worker

docker ps                              # 1. list running containers
docker top holidaylandmark             # 2. see its processes, host view
docker exec -it holidaylandmark ps aux # 3. see its processes, inside view

Interview one-liner: "The OS kernel always assigns the PID - on a
laptop that's Task Manager/tasklist on Windows or ps aux on Linux/
macOS; Docker never assigns PIDs itself, it just starts the process
and the kernel gives the container its own PID namespace. So the same
container process is honestly PID 1 inside the container (docker exec
ps aux) and a different real PID on the host (docker top) at the same
time. A VM is different - it boots its own kernel, so ps aux after
SSH-ing in is its own completely separate process table, not a second
view of anything on the host."

**FAQ 12.6** -- PRACTICAL ASSIGNMENT - Open an app, find its PID and thread count, watch its CPU, memory, and network usage, then end it and see what changes.

#### What this assignment proves

**Definition:** A running app IS a process (or several processes), a process has a PID, a process is made of threads, and all the resource usage you see in Task Manager (CPU, memory, network) is being measured PER PROCESS, live - not some fixed number. Ending the process makes its PID and all its threads disappear immediately, while the rest of the system keeps running untouched.
**Simple:** This is Q12's whole answer (processes, threads, states), but you watch it happen with your own hands instead of reading it.

#### Step 1 - Find the app and its processes

1. Save your work and open Chrome or Edge with a single video tab. Use a browser you are OK closing for this exercise.
2. Press Ctrl + Shift + Esc -> "More details" -> Processes tab.
3. Click the arrow next to the browser's name in the list. Notice that ONE app can expand into SEVERAL processes - this is the multi-process browser architecture (a separate process per tab/ extension, for isolation - the same "one crash shouldn't kill everything" idea as Q12's process-vs-thread crash-effect table).
4. Right-click one of its entries -> "Go to details". Write down the highlighted row's Name and PID.
5. Right-click a column heading -> "Select columns" -> enable "Threads". Write down the thread count for that PID - e.g. PID 18004 | Threads 23 means that ONE browser process currently has 23 threads running inside it.

#### Step 1b - Go deeper: see what those threads actually ARE

**Definition:** Task Manager's Threads column only gives you a COUNT - it does not say what each thread is doing. To see individual threads, you need Chrome's OWN Task Manager (to find out what a PID is FOR) and Microsoft's Process Explorer (to see each thread's ID and activity).

1. Find out what your PID is actually used for, inside Chrome:
- Switch to Chrome itself and press Shift + Esc to open CHROME's own Task Manager (different from Windows Task Manager).
- Look for your PID (e.g. 18004) in the "Process ID" column - if hidden, right-click a column header and enable it.
- Read the Task column next to it - you'll see things like a tab name, "GPU Process", an extension, or a utility service. The SAME PID can appear on several rows if those tasks share one process (this is exactly Q12's point that one process can run several pieces of work on shared memory/threads).

2. See the individual threads, with Process Explorer:
- Download and open Microsoft's Process Explorer (a free Sysinternals tool).
- Find chrome.exe with the SAME PID you wrote down -> double- click it -> open the "Threads" tab.
- Each row is now ONE THREAD inside that process, with its own TID (Thread ID) - the per-thread equivalent of a PID.
- Click the CPU column to sort threads by how much CPU EACH ONE is currently using.
- Select a thread near the top of that sorted list and click "Stack". If readable function names are shown, they hint at what that thread was doing when sampled; if you only see raw addresses or generic "wait" functions, its exact job may not be identifiable from the UI alone - that's normal and fine for this exercise.

**Try it live:** play and pause your video tab while Process Explorer's
Threads list is open, sorted by CPU - watch which TIDs move up and
down the list as decoding work starts and stops. The TOTAL thread
count usually stays the same (e.g. still 23) even while CPU drops,
because existing threads simply go idle/wait rather than being
destroyed - only ENDING the process (Step 3 below) actually removes
threads.

#### Step 2 - Watch CPU, memory, and network change

1. Go back to Processes. Note the browser's CPU, Memory, and Network values while the video is PAUSED.
2. Play the video for 15-30 seconds and record the values again.
3. Pause it and watch for another 15 seconds.
- CPU usually DROPS once playback stops - decoding video frames was the CPU-bound work (see FAQ 12.4's CPU-bound explanation).
- Memory can stay roughly the SAME, because the browser process is still open and still holding what it already loaded.
- Network can spike in BURSTS even while paused, as the browser buffers/downloads ahead of where playback actually is.
4. Open the Performance tab and click CPU, Memory, and Wi-Fi/Ethernet. These graphs show usage for the WHOLE LAPTOP. The Processes tab shows usage attributed to just the one app/process - the same distinction DevOps tools make between system-wide and per-process metrics (compare `top`'s overall us/sy/wa vs `pidstat` per process, from FAQ 15.5).

#### Step 3 - End the app and check what disappears

1. Go back to Processes. Select the browser's whole group and click "End task".
2. Switch to Details and check whether the EXACT PID you wrote down has disappeared. Some browser background processes may remain, so check your SPECIFIC PID, not just "is Chrome still listed anywhere".
3. Go back to Performance and compare the graphs - other apps can still freely use CPU, RAM, and network; nothing else was affected.
4. Reopen the browser and check its PID again. You will usually see a DIFFERENT PID, because starting the browser again creates a brand new process - a PID is never reused for the "same" app across a fresh launch (this is New -> Ready -> Running from Q12's process- state diagram, happening again from scratch).

```text
   Record your own results:
   Observation          | Paused | Playing | After End task
   -----------------------+--------+---------+-----------------
   Browser CPU            |        |         |
   Browser memory         |        |         |
   Browser network        |        |         |
   Thread COUNT (Task Mgr)|        |         |
   Busiest TID (Proc Exp) |        |         |
   Is your PID still      |        |         |
   visible?               |        |         |
```

```text
   ACTUALLY RUN (live, via PowerShell instead of the GUI tools - same
   idea, just scripted): app = Notepad (Windows 11's modern, packaged
   Notepad, not the old lightweight one - that's why it has so many
   threads/memory for "just a text editor").
   Observation             | Just opened | After 10s idle | After End task
   ------------------------+-------------+----------------+----------------
   PID                     | 29948       | 29948          | gone (confirmed)
   Thread COUNT            | 44          | 44 (unchanged) | 0 - process gone
   CPU (sec, cumulative)   | 3.28        | 4.03           | -
   Memory (Working Set)    | 201.27 MB   | 202.53 MB      | freed
   Network (TCP conns)     | none        | none           | -
   Busiest TID (by CPU)    | 14184 (0.92s), then 9856, 12928, 36860...| same TID still busiest | thread gone with process
   New PID after reopen    | -           | -              | 25788 (different - confirms PID is never reused)
```

What this run shows, point by point:
- 44 threads existed the instant the process started, and the count did NOT change after 10 idle seconds - threads are created up front for the app's subsystems (UI, text rendering, spell-check, etc.), they just sit in a Wait state when there's no work, exactly like FAQ 12.6's "idle thread is not a destroyed thread" point.
- CPU only crept up by ~0.75s in 10 idle seconds - that's background OS/UI housekeeping, not real work, because nobody was typing.
- Memory stayed almost flat (201 -> 202 MB) - an idle process holds onto what it already loaded; it doesn't grow just by existing.
- Checking Get-NetTCPConnection for this PID returned nothing - a local text editor has no reason to open a network socket, unlike a browser streaming video (FAQ 12.6's network-burst point is a browser-specific, not a general-process, behavior.
- Stop-Process ended PID 29948, and it immediately could not be found - proving a process and ALL its threads vanish together, with nothing surviving on their own.
- Reopening Notepad produced PID 25788, not 29948 - a fresh launch is always New -> Ready -> Running from scratch; Windows never hands the old PID back to the "same" app.

```text
   What to observe, specifically for threads:
   Action               | What to check
   -----------------------+---------------------------------------------
   Pause the video        | Record PID, thread count, and CPU. Threads
                          | can still EXIST while CPU usage is low - a
                          | thread that is idle/waiting is not a thread
                          | that was destroyed.
   Play the video          | Watch PER-THREAD CPU usage in Process
                          | Explorer. If your chosen process barely
                          | changes, check another browser PID - one
                          | handling decoding will show higher CPU.
   End the browser task    | Check whether your recorded PID disappears.
                          | When that process ends, every one of its
                          | threads ends with it - none survive on their
                          | own.
```

What to remember from the experiment : the browser is the APP. Each
row in Details is a PROCESS, with its own PID. The Threads column
counts HOW MANY threads exist inside that one process; Process
Explorer's per-TID CPU column shows WHICH of them are actually doing
work right now - thread COUNT and thread ACTIVITY are two different
numbers, and the count can stay flat even while activity swings from
0% to near 100% and back. When the process ends, its PID disappears
and every thread inside it stops with it - nothing survives a
process's death except what it had already written to disk or sent
over the network before it closed.

Interview one-liner: "I can show this live in Task Manager - one
browser app expands into several processes, each with its own PID and
thread count; CPU tracks actual decoding work and drops the moment
playback pauses, memory stays flat because the process is still
resident, and network still bursts in the background. Going deeper
with Process Explorer, the thread COUNT stays the same whether the
video is playing or paused, but the PER-THREAD CPU ranking changes
completely - proving that thread count measures how many threads
exist, while per-thread CPU shows which ones are actually working.
Ending the task removes that exact PID and every thread inside it
immediately, while every other process on the machine is completely
unaffected."

**FAQ 12.7** -- What is a socket? Define the types of sockets and explain the role of a socket - with PID lookup on Windows XAMPP vs a remote Ubuntu server, and the commands to identify Unix sockets vs TCP sockets.

#### Socket

**Definition:** A socket is a communication endpoint that lets two processes send and receive data - think of it as a doorway for messages between programs.
**Simple:** The PID identifies the process. The socket is where that process sends and receives data.
**Example:** Apache and PHP-FPM run as separate processes on the same Ubuntu server. A browser asks Apache for the bookings page; Apache connects to PHP-FPM through a Unix socket, such as `/run/php/php8.4-fpm.sock`, and passes the request. PHP-FPM runs Laravel and sends the response back to Apache over that same connection, and Apache returns it to the browser.

#### Types of sockets

**Definition:** A Unix (domain) socket lets processes communicate only on the SAME machine, identified by a file path; a TCP socket can connect processes on the same machine OR across a network, identified by an IP address and port.

```text
   Type         | Identified by                      | Can cross a network? | Example
   --------------+---------------------------------------+-------------------------+----------------------------------
   Unix socket   | A file path, e.g.                      | No - same machine only | /run/php/php8.4-fpm.sock
                 | /run/php/php8.4-fpm.sock                |                        | (Apache -> PHP-FPM)
   TCP socket    | An IP address + port, e.g.              | Yes                     | 127.0.0.1:3306 (MariaDB),
                 | 127.0.0.1:3306                           |                        | 0.0.0.0:80 (Apache)
```

Common Unix socket paths on a typical Ubuntu LAMP/Laravel server:

```text
   Unix socket path                   | Who uses it                        | What it does
   --------------------------------------+---------------------------------------+------------------------------------------
   /run/php/php8.4-fpm.sock            | Apache or Nginx -> PHP-FPM           | Sends PHP requests to PHP-FPM and
                                        |                                       | receives responses.
   /run/mysqld/mysqld.sock             | Laravel or the mysql client ->       | Sends database queries and receives
                                        | MariaDB/MySQL                        | results on the same machine.
   /run/redis/redis-server.sock        | Laravel -> Redis                     | Reads and writes cache or session data
                                        |                                       | when Redis is configured to use a Unix
                                        |                                       | socket.
   /run/postgresql/.s.PGSQL.5432       | psql or an app -> PostgreSQL         | Connects to the local PostgreSQL server.
   /var/run/docker.sock                | Docker CLI -> Docker daemon          | Sends commands such as listing,
                                        |                                       | starting, or stopping containers.
   /run/dbus/system_bus_socket         | Local applications -> D-Bus          | Lets local programs exchange messages
                                        |                                       | through the system bus.
```

To see which Unix sockets are listening on your Ubuntu machine, run:
```bash
sudo ss -xlpn
```

#### Finding the PID: Windows XAMPP vs a remote Ubuntu server

It depends on where the processes are running.

- **On your Windows laptop with XAMPP:** Open Task Manager -> Details. Look for `httpd.exe` (Apache) and `mysqld.exe` (MariaDB), and check the PID column. A standard XAMPP setup runs PHP through Apache, so you typically won't see a separate PHP-FPM process.
- **On a remote Ubuntu server:** Your Windows Task Manager only shows your local SSH client, while Apache, PHP-FPM, and MariaDB each have their own PIDs on Ubuntu. Connect over SSH and run this on the server:
```bash
ps -eo pid,comm | grep -E 'apache2|httpd|php-fpm|mariadbd|mysqld'
```
So if HolidayLandmark runs on a remote Ubuntu server, check its process IDs on THAT server, not on your laptop.

**Extension/naming of the PHP-FPM executable:** On Ubuntu, the PHP-FPM executable typically has no file extension - for PHP 8.4 it's commonly named `php-fpm8.4`:
```text
   Process        | php-fpm8.4
   Configuration   | php-fpm.conf
   Socket file     | php8.4-fpm.sock
```
On Windows XAMPP, PHP usually runs inside Apache's `httpd.exe`, so you typically won't see a separate PHP-FPM process in Task Manager at all.

**Do Apache and PHP-FPM show the same way in Task Manager?** No:
- On Windows XAMPP, Apache appears in Task Manager as `httpd.exe`; PHP normally runs inside Apache as a module, so there's no separate PHP-FPM entry.
- On Ubuntu, Apache (`apache2`) and PHP-FPM (e.g. `php-fpm8.4`) run as SEPARATE processes, and their executable names typically have no `.exe` extension (there is no such extension on Linux at all).

#### Identifying Unix sockets and TCP sockets with a command

**On Ubuntu**, use `ss` to see both Unix and TCP sockets:

1. Find the PHP-FPM Unix socket:
```bash
sudo ss -xlpn | grep -i php
```
Example output:
```text
u_str LISTEN ... /run/php/php8.4-fpm.sock ... users:(("php-fpm8.4",pid=24112,fd=8))
```
The `/run/php/php8.4-fpm.sock` path identifies the Unix socket; `24112` is an example PID. Apache can use this socket to communicate with PHP-FPM on the same server.

2. Find Apache or MariaDB TCP sockets:
```bash
sudo ss -ltnp
```
Example output:
```text
LISTEN ... 0.0.0.0:80     ... users:(("apache2",pid=24111,fd=4))
LISTEN ... 127.0.0.1:3306 ... users:(("mariadbd",pid=24113,fd=19))
```
The IP address and port identify the TCP listening endpoint - here Apache listens on port 80, and MariaDB listens on `127.0.0.1:3306`, which accepts local TCP connections only.

**On Windows XAMPP**, start Apache and MySQL in XAMPP, then run this in PowerShell:
```powershell
Get-NetTCPConnection -State Listen -LocalPort 80,443,3306 |
    Select-Object LocalAddress, LocalPort, OwningProcess
```
`OwningProcess` is the PID - look it up in Task Manager -> Details to see whether it belongs to `httpd.exe` or `mysqld.exe`. If XAMPP uses custom ports, substitute those in the command.

**What to look for:** a Linux Unix socket appears as a path such as `/run/php/php8.4-fpm.sock`; a TCP socket appears as an IP address and port such as `127.0.0.1:3306`. If PHP-FPM runs inside WSL, run the Ubuntu commands inside your WSL terminal, not plain PowerShell.

Interview one-liner: "A socket is the endpoint a process actually sends
and receives data through, while the PID just identifies the process
itself - they answer two different questions. A Unix socket is a file
path and only works between processes on the SAME machine (e.g. Apache
talking to PHP-FPM over /run/php/php8.4-fpm.sock); a TCP socket is an
IP:port pair and works locally or across a network (e.g. MariaDB on
127.0.0.1:3306). On Ubuntu, `ss -xlpn` lists Unix sockets and `ss -ltnp`
lists TCP sockets, each showing the owning process's PID; on Windows,
Get-NetTCPConnection shows TCP listeners, and the OwningProcess PID is
then matched back to httpd.exe or mysqld.exe in Task Manager."

### Q13. Explain the four necessary conditions for deadlock using two transactions that acquire locks in opposite order. Compare prevention, avoidance, and detection.

#### Deadlock

**Definition:** A situation where two or more processes wait forever, because each is holding a resource that the other one needs.
**Example:** Two cars meet on a narrow one-lane bridge from opposite sides; neither can move forward and neither backs up.

Two transactions locking in opposite order (bank transfer): T1: transfer Rs.100 from Account A to B  -> lock(A), then lock(B) T2: transfer Rs.50  from Account B to A  -> lock(B), then lock(A)

```text
   Time | T1                      | T2
   -----+-------------------------+-------------------------
   t1   | lock(A)  - got it       |
   t2   |                         | lock(B)  - got it
   t3   | lock(B)  - WAIT (T2 has)|
   t4   |                         | lock(A)  - WAIT (T1 has)
        |  ----> both wait forever = DEADLOCK
```

Wait-for graph:   T1 ---waits for---> T2 ---waits for---> T1   (cycle)

Four necessary conditions (Coffman) - ALL four must hold:
#### 1. Mutual exclusion

**Definition:** A resource can be used by only one process at a time.
**In example:** Only one transaction can hold the lock on account A.

#### 2. Hold and wait

**Definition:** A process holds at least one resource while waiting for another.
**In example:** T1 holds A and waits for B.

#### 3. No preemption

**Definition:** A resource cannot be forcibly taken away; it is released only voluntarily.
**In example:** The OS/DBMS cannot snatch lock A from T1.

#### 4. Circular wait

**Definition:** A closed chain of processes, each waiting for a resource held by the next.
**In example:** T1 waits for T2, T2 waits for T1.

Handling methods:
#### Prevention

**Definition:** Design the system so that at least one of the four conditions can NEVER happen.
**Example:** Always lock accounts in a fixed order (lower account number first) -> breaks circular wait. Or ask for all locks at once -> breaks hold and wait.

#### Avoidance

**Definition:** Before granting a resource, check whether the system will stay in a SAFE state; if not, make the process wait. (Banker's algorithm.)
**Example:** A bank gives a loan only if it can still satisfy all other customers' maximum needs afterwards.

#### Detection and recovery

**Definition:** Allow deadlocks to happen, detect them periodically (cycle in the wait-for graph), then recover by aborting or rolling back a process.
**Example:** MySQL / PostgreSQL detect the cycle and roll back one transaction ("deadlock victim"), which then retries.

```text
   Method     | Idea                     | Pros               | Cons
   -----------+--------------------------+--------------------+-------------------
   Prevention | Break a condition by     | Deadlock never     | Low resource use,
              | design                   | happens            | restrictive
   Avoidance  | Grant only if safe       | Better utilisation | Needs max needs in
              | (Banker's algorithm)     | than prevention    | advance, overhead
   Detection  | Let it happen, detect,   | Max concurrency    | Detection cost,
              | recover                  |                    | lost work on abort
```

##### Q13 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 13.1** -- To prevent deadlock, must we break all 4 conditions, or is breaking just one condition enough?

#### Answer: breaking ANY ONE condition is enough

**Definition:** A deadlock can happen only when ALL FOUR conditions (mutual exclusion, hold and wait, no preemption, circular wait) are true at the SAME time. So if even one of them can never happen, a deadlock can never happen.
**Simple:** Deadlock needs all 4 together - remove any one and deadlock is impossible.
**Example:** A fire needs fuel, oxygen, and heat together (fire triangle). Remove any ONE - pour water to remove heat, or cover it to remove oxygen - and the fire goes out. You don't need to remove all three.

Logic in one line: Deadlock  =>  C1 AND C2 AND C3 AND C4 So  NOT C1  OR  NOT C2  OR  NOT C3  OR  NOT C4  =>  NO deadlock

Important point (frequently asked):
The 4 conditions are NECESSARY, not SUFFICIENT. All 4 being true means a
deadlock is POSSIBLE, not guaranteed (e.g. if a resource has several
instances, a cycle may still get resolved). But if even one is false,
deadlock is IMPOSSIBLE. (When every resource has only one instance, a
cycle in the wait-for graph does mean deadlock.)

#### How to break each condition (prevention)

```text
   Condition         | How to break it               | Practical?           | Real-life / coding example
   ------------------+-------------------------------+----------------------+------------------------------
   1. Mutual         | Make resources shareable      | Rarely - many        | Read-only files can be read
      exclusion      | (no exclusive lock)           | resources (printer,  | by all; read locks shared by
                     |                               | account update)      | many readers
                     |                               | must be exclusive    |
   2. Hold and wait  | Ask for ALL resources at      | Sometimes - wastes   | Book flight + hotel + cab in
                     | once, or release what you     | resources, may cause | one transaction; or release
                     | hold before asking for more   | starvation           | lock A before requesting B
   3. No preemption  | If you can't get the next     | Yes - with timeouts  | lock.acquire(timeout=...),
                     | resource, give up (release)   | and retries          | DB rolls back a waiting
                     | what you hold and retry       |                      | transaction
   4. Circular wait  | Number all resources and      | YES - most used in   | Always lock the smaller
                     | always request them in the    | real code, simple    | account number first
                     | SAME order                    | and cheap            |
```

In practice: developers mostly break CIRCULAR WAIT (fixed lock order) and
NO PREEMPTION / HOLD AND WAIT (timeouts + retry). Mutual exclusion usually
cannot be removed, because some data must be changed by only one process
at a time.

Python - the bank transfer from Q13, deadlock and two fixes:

import threading, time, random

lock_A = threading.Lock()          # lock on account A
lock_B = threading.Lock()          # lock on account B

# 1. DEADLOCK: opposite lock order (all 4 conditions true)
def transfer(name, first, second, results): with first: time.sleep(0.1)                         # hold first lock ... got = second.acquire(timeout=2)         # ... and wait for second results[name] = "done" if got else "STUCK (deadlock)" if got: second.release()

# T1: transfer(..., lock_A, lock_B)   T2: transfer(..., lock_B, lock_A)
# Output: {'T1 A->B': 'STUCK (deadlock)', 'T2 B->A': 'STUCK (deadlock)'}
# (timeout=2 is used only so the demo ends; without it, both wait forever)

# 2. FIX - break CIRCULAR WAIT: everyone locks in the same order
def ordered_transfer(name, x, y, results): first, second = sorted([x, y], key=id)      # same global order with first: time.sleep(0.1) with second: results[name] = "done"

# Output: {'T1 A->B': 'done', 'T2 B->A': 'done'}

# 3. FIX - break HOLD AND WAIT / NO PREEMPTION: give up and retry
def polite_transfer(name, first, second, results): attempts = 0 while True: attempts += 1 with first: time.sleep(0.1) if second.acquire(timeout=0.05):    # don't wait forever try: results[name] = f"done after {attempts} attempt(s)" return finally: second.release() # first lock is released here, so the other thread can proceed time.sleep(random.uniform(0, 0.2))      # random wait, then retry

# Output (varies): {'T1 A->B': 'done after 2 attempt(s)',
#                   'T2 B->A': 'done after 1 attempt(s)'}

Why the random wait in fix 3? If both threads retry after the SAME delay,
they can keep colliding forever - this is called LIVELOCK (both are busy
but no progress, like two people in a corridor stepping to the same side
again and again). A random delay breaks the tie.

Interview one-liner: "Deadlock needs all four Coffman conditions at the
same time, so breaking any one is enough to prevent it. In real code we
usually break circular wait with a fixed lock order, or break hold-and-
wait / no-preemption with lock timeouts and retries - mutual exclusion
usually cannot be removed."

**FAQ 13.2** -- What is deadlock (simple definition)? What does Peterson's solution say, and how do its turn and flag variables guarantee mutual exclusion between two processes? How does this map to a developer's real pessimistic-locking code?

#### Deadlock (plain definition)

**Definition:** Two or more processes get stuck waiting forever for a resource that is held by one another, so none of them can continue.
**Example:** Process 0 holds Lock A and waits for Lock B; Process 1 holds Lock B and waits for Lock A. Both keep holding what they have while waiting - neither moves.

#### Mutual exclusion

**Definition:** Only ONE process may execute the critical section (the code that touches shared data) at a time; every other contender must wait outside it.
**Example:** Two people updating the same bank balance - one must finish its update before the other is allowed to start.

#### Peterson's solution

**Definition:** A software algorithm that lets exactly TWO processes share one critical section while guaranteeing mutual exclusion, using two shared variables - flag[] and turn - with no hardware lock needed.
**Example:** Two people wanting the same office printer at once - a simple "after you" / "no, after you" courtesy rule decides who goes first, every single time, without a fight.

```text
   Shared variables:
   Variable | Meaning
   ---------+--------------------------------------------------------------
   flag[i]  | Process i wants to enter (or is already inside). Both flags
            | start as false.
   turn     | If both want in at the same time, this says whose turn it is.
```

Pseudocode for process i (j is the other process):

flag[i] = true          // I want to enter
turn = j                // be polite - let the other one go first if // we both want in at the same time
while (flag[j] and turn == j): wait                 // busy-wait here

// ---- critical section ----

flag[i] = false          // I have left

#### Why only ONE process can be inside (3 cases)

1. **Only one wants to enter:** the other's flag is false, so the while condition is false immediately - it enters with no waiting.
2. **Both arrive together:** both flags are true. Whichever process writes turn LAST wins that race; say P1 writes turn = 0 last, so turn == 0. P0's while condition becomes false -> P0 enters, P1 waits because turn == 1 (false, wait turn==j where j=0 for P1... the point is only one value of turn can exist, so only one process's condition is false at a time).
3. **One is already inside:** the late arrival sets turn to the other's id, but the first process's flag is still true, so the late arrival waits until the first process clears its flag on exit.

(This textbook guarantee assumes atomic reads/writes and that memory
operations are seen in program order - true on the simple hardware
models used to teach Peterson's solution.)

#### How Peterson's solution avoids deadlock (link to the 4 conditions)

**Definition:** Peterson's solution never lets BOTH processes block on each other at the same time - whichever one loses the turn race still simply waits in a plain spin-loop for a flag that the winner is guaranteed to clear when it exits. There is no circular wait, because only one process ever "holds" the critical section; the other is just polling, not holding anything the first one needs.
**Simple:** Deadlock needs a CYCLE of waiting; Peterson's solution always decides a single winner, so no cycle can form.
**Example:** Compare with the Q13 bank-transfer deadlock, where T1 holds lock(A) and waits for lock(B) while T2 holds lock(B) and waits for lock(A) - a genuine cycle. In Peterson's solution, the loser holds nothing; it only waits for the winner's flag, so there is nothing to cycle with.

#### Developer perspective - how this shows up in real code

**Definition:** As a developer you rarely write flag/turn code directly; the database or framework gives you the same mutual- exclusion guarantee through PESSIMISTIC ROW LOCKING (e.g. SELECT ... FOR UPDATE, or Laravel's lockForUpdate()). You still have to avoid deadlock yourself by locking resources in a consistent order (see FAQ 13.1's bank-transfer fix).
**Simple:** Peterson's flags decide who enters a critical section in memory; a database row lock decides who enters a critical section on a row of data - same idea, different mechanism.

Real example - two customers booking the same seat at the same instant
(this is a textbook case of pessimistic locking):

```text
   Step | Customer A                        | Customer B
   -----+-----------------------------------+-----------------------------
   1    | Locks seat A12 inside a           | Tries to lock A12 -> WAITS
        | transaction (SELECT ... FOR       |
        | UPDATE / lockForUpdate())         |
   2    | Sees A12 is FREE, marks it BOOKED | still waiting
   3    | COMMITs - lock released           |
   4    |                                   | Gets the lock, reads BOOKED
   5    |                                   | Returns "seat unavailable"
```

Pseudocode: BEGIN TRANSACTION LOCK seat A12 FOR UPDATE IF seat A12 already BOOKED: ROLLBACK; return "seat unavailable" MARK seat A12 as BOOKED COMMIT   -- lock released here

Why this is not a deadlock: Customer B only WAITS for one lock; it never
holds a lock of its own while waiting for A's. A deadlock needs a CYCLE
(A waiting for a resource B holds, while B waits for a resource A
holds) - a single row lock being queued for is ordinary waiting, not a
cycle.

#### Peterson's solution vs a database row lock (lockForUpdate / SELECT ... FOR UPDATE)

```text
   Point              | Peterson's solution                | lockForUpdate() / FOR UPDATE
   -------------------+-------------------------------------+--------------------------------
   What decides who   | Two shared variables, flag[] and    | The database engine grants a
   goes first         | turn, checked in a software loop    | lock on the row; the loser's
                      |                                      | request simply queues
   Where it runs      | Inside a program's own memory, for  | Inside the database, across
                      | 2 threads/processes on one machine   | many app servers / requests
   Shared goal        | Mutual exclusion - only one in the  | Mutual exclusion - only one
                      | critical section at a time          | transaction holds the row
   Who writes it       | Rarely written by hand today (CPUs | Called directly in app code
                      | now use hardware instructions)      | (SELECT ... FOR UPDATE)
   Deadlock risk       | None between just these 2 - no      | Possible if two transactions
                      | process ever holds+waits in a cycle | lock rows in opposite order
                      |                                      | (fix: consistent lock order)
```

Interview one-liner: "Deadlock is a circular wait where everyone holds
something and waits for something else. Peterson's solution prevents it
between two processes by using flag and turn to always let exactly one
winner proceed while the other just polls, holding nothing. In real
code, the database gives us the same mutual exclusion through row-level
pessimistic locking like SELECT ... FOR UPDATE, and we still avoid
deadlock the same way as Q13 - by locking resources in a fixed, shared
order."

### Q14. Compare FCFS, SJF, and Round Robin. For processes P1=5, P2=3, and P3=1 with arrival time 0, draw the Gantt charts and calculate average waiting time. Use quantum 2 for Round Robin and initially queue processes in P1, P2, P3 order.

#### CPU scheduling

**Definition:** The OS deciding which ready process gets the CPU next.

#### FCFS (First Come First Serve)

**Definition:** The process that arrives first runs first, until it finishes (non-preemptive).
**Example:** A railway ticket counter queue.

#### SJF (Shortest Job First)

**Definition:** The process with the smallest burst (CPU) time runs first. Gives the minimum average waiting time.
**Example:** At a supermarket, letting the person with 1 item go before the person with a full trolley.

#### Round Robin (RR)

**Definition:** Each process gets the CPU for a fixed time slice (quantum); if not finished it goes to the back of the queue (preemptive).
**Example:** A teacher answering each student's doubt for 2 minutes in turn, so nobody waits too long.

Formulas: Turnaround Time (TAT) = Completion Time - Arrival Time Waiting Time (WT)     = Turnaround Time - Burst Time (All arrival times are 0 here, so TAT = Completion Time.)

Data: P1 = 5, P2 = 3, P3 = 1   (arrival time 0 for all)

1) FCFS (order P1, P2, P3) | P1            | P2      | P3 | 0               5         8    9

```text
     Process | Burst | Completion | TAT | Waiting
     --------+-------+------------+-----+--------
     P1      |   5   |     5      |  5  |   0
     P2      |   3   |     8      |  8  |   5
     P3      |   1   |     9      |  9  |   8
     Average waiting time = (0 + 5 + 8) / 3 = 13/3 = 4.33
     Average TAT          = (5 + 8 + 9) / 3 = 22/3 = 7.33
```

2) SJF (non-preemptive, shortest first: P3, P2, P1) | P3 | P2      | P1            | 0    1         4               9

```text
     Process | Burst | Completion | TAT | Waiting
     --------+-------+------------+-----+--------
     P3      |   1   |     1      |  1  |   0
     P2      |   3   |     4      |  4  |   1
     P1      |   5   |     9      |  9  |   4
     Average waiting time = (0 + 1 + 4) / 3 = 5/3 = 1.67
     Average TAT          = (1 + 4 + 9) / 3 = 14/3 = 4.67
```

3) Round Robin (quantum = 2, queue order P1, P2, P3) Step-by-step queue: 0-2 : P1 runs 2 (left 3)  -> queue: P2, P3, P1 2-4 : P2 runs 2 (left 1)  -> queue: P3, P1, P2 4-5 : P3 runs 1 (DONE at 5)        -> queue: P1, P2 5-7 : P1 runs 2 (left 1)  -> queue: P2, P1 7-8 : P2 runs 1 (DONE at 8)        -> queue: P1 8-9 : P1 runs 1 (DONE at 9)

| P1 | P2 | P3| P1 | P2| P1|
0    2    4   5    7   8   9

```text
     Process | Burst | Completion | TAT | Waiting
     --------+-------+------------+-----+--------
     P1      |   5   |     9      |  9  |   4
     P2      |   3   |     8      |  8  |   5
     P3      |   1   |     5      |  5  |   4
     Average waiting time = (4 + 5 + 4) / 3 = 13/3 = 4.33
     Average TAT          = (9 + 8 + 5) / 3 = 22/3 = 7.33
```

```text
Summary:
   Algorithm | Avg waiting | Preemptive? | Strength            | Weakness
   ----------+-------------+-------------+---------------------+-------------------
   FCFS      |    4.33     | No          | Simple, fair order  | Convoy effect: short
             |             |             |                     | jobs wait behind long
   SJF       |    1.67     | No*         | Minimum avg waiting | Needs burst time in
             |  (best)     |             |                     | advance; starvation
   RR (q=2)  |    4.33     | Yes         | Good response time, | More context
             |             |             | no starvation       | switches
   (* the preemptive version of SJF is called SRTF.)
   Real use: time-sharing systems and OS schedulers use RR-like methods so
   every app stays responsive.
```

### Q15. Explain paging, virtual memory, page faults, and thrashing. What happens from the moment a program accesses a page that is absent from RAM?

#### Paging

**Definition:** Memory management where a program's logical memory is split into fixed-size PAGES and physical RAM into same-size FRAMES; any page can go into any free frame. A page table maps pages to frames. Removes external fragmentation.
**Example:** A book (program) whose chapters (pages) can be placed on any empty shelf slot (frame); the index (page table) tells where each chapter is.

#### Virtual memory

**Definition:** A technique that lets a program use more memory than the physical RAM, by keeping only the needed pages in RAM and the rest on disk (swap space).
**Example:** Running a 10 GB game on an 8 GB laptop - only the current level's data is in RAM.

#### Page fault

**Definition:** An interrupt raised when a program accesses a page that is NOT currently in RAM.
**Example:** Asking the librarian for a book that is in the store room, not on the shelf - you must wait while it is fetched.

#### Thrashing

**Definition:** When the system spends more time swapping pages between RAM and disk than executing programs, because processes do not have enough frames - CPU use drops sharply.
**Example:** Opening 50 Chrome tabs on a 4 GB laptop - the disk light stays on and everything freezes.
**Fix:** Reduce the number of running programs, add RAM, use the working-set model / page-fault-frequency control.

What happens when a program accesses a page absent from RAM (page fault
handling):
1. CPU generates the address; MMU checks the TLB, then the page table.
2. The page table entry has valid bit = 0 -> PAGE FAULT trap to the OS.
3. OS checks the access is legal (if invalid address -> segmentation fault, process killed).
4. OS finds a free frame. If none is free, a page replacement algorithm (LRU, FIFO, Optimal) picks a victim page; if the victim is dirty (modified), it is written back to disk.
5. OS schedules a disk read to load the required page into the frame. The process is moved to WAITING state meanwhile (CPU runs others).
6. When the disk read completes, the OS updates the page table (frame number, valid bit = 1) and the TLB.
7. The process moves back to READY; the faulting instruction is RESTARTED and now succeeds.

Effective access time increases a lot with page faults, because a disk
access (milliseconds) is ~100,000 times slower than RAM (nanoseconds).

##### Q15 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 15.1** -- While coding, how does our program affect paging and virtual memory?

#### How a program uses virtual memory

**Definition:** Every variable, list, object, and function in your program lives in VIRTUAL memory. The OS splits it into pages (usually 4 KB) and keeps only the pages you are currently using in RAM. How much memory you use, and in what ORDER you access it, decides how many page faults happen.
**Simple:** The way you write code decides how much RAM you need and how often the OS must fetch pages from disk.
**Example:** Reading a book in page order is fast; jumping between page 5, page 900, page 12, page 640 means constantly flipping - same book, much slower.

(Page size on this machine: mmap.PAGESIZE = 4096 bytes = 4 KB)

Ways your code affects paging:
```text
   Coding choice                        | Effect on paging / memory
   -------------------------------------+------------------------------------------
   Loading a whole big file / dataset   | Needs many pages at once -> high RAM use,
   into memory                          | page faults, maybe swapping
   Processing data in chunks / streaming| Only a few pages needed at a time
   (generators, line by line)           |
   Accessing memory in order            | Good locality - next data is on the same
   (row by row, sequential loops)       | page / cache line -> few page faults
   Jumping around memory                | Poor locality - touches many different
   (column-wise on row-major data,      | pages -> more page faults and cache misses
   linked lists, random access)         |
   Memory leaks / unlimited caches      | Memory keeps growing -> pages pushed to
   (list keeps appending, global dicts) | disk -> slowdown, then thrashing
   Creating huge temporary copies       | Doubles memory for a moment
   (df.copy(), a + b on big lists)      |
   Many processes each loading the same | Each process has its own pages -> RAM
   big data / model                     | multiplied by number of processes
   Using compact types (array, NumPy,   | Fewer pages for the same data
   smaller dtypes) instead of objects   |
```

Python 1 - access order (locality) on a 3000 x 3000 array (~72 MB):

from array import array
N = 3000
grid = array("d", [1.0]) * (N * N)       # stored row by row (row-major)

def row_wise():                          # next item = next 8 bytes total = 0.0 for i in range(N): for j in range(N): total += grid[i * N + j] return total

def col_wise():                          # each step jumps 24,000 bytes total = 0.0 for j in range(N): for i in range(N): total += grid[i * N + j] return total

# Measured: row_wise 0.37 s, col_wise 0.54 s  (same answer, same work,
# only the ACCESS ORDER changed). In C / NumPy the gap is much bigger.

Python 2 - list vs generator (memory pages needed):

import tracemalloc
tracemalloc.start()
total = sum([x * x for x in range(1_000_000)])     # list: all in memory
print(tracemalloc.get_traced_memory()[1])          # peak ~40 MB

total = sum(x * x for x in range(1_000_000))       # generator: one at a time
# peak ~0.001 MB - same answer, almost no memory

Python 3 - load whole CSV vs stream it (500,000 rows):

import csv
with open("sales.csv") as f:                       # AVOID for huge files rows = list(csv.DictReader(f))                 # peak ~141 MB
total = sum(int(r["amount"]) for r in rows)

total = 0
with open("sales.csv") as f:                       # USE - streaming for r in csv.DictReader(f):                    # peak ~0.05 MB total += int(r["amount"])

# pandas version of streaming (not run here):
#   for chunk in pd.read_csv("sales.csv", chunksize=100_000):
#       total += chunk["amount"].sum()

Interview one-liner: "My code decides the working set. Streaming data,
accessing memory sequentially, using compact data types, and avoiding
leaks keep the working set small, so pages stay in RAM and page faults
stay low."

**FAQ 15.2** -- In what scenarios do we need virtual memory?

#### Need for virtual memory

**Definition:** Virtual memory gives every process its own large, private address space, separate from the actual RAM. We need it whenever programs together need more memory than RAM, or must be kept safely apart.
**Simple:** Virtual memory lets programs use more memory than the RAM has, and keeps each program in its own safe box.
**Example:** A hotel with 100 rooms takes 150 bookings because not every guest is in the room at the same time; luggage of absent guests goes to the cloak room (disk).

Scenarios:
```text
   Scenario                          | How virtual memory helps          | Real-life / coding case
   ----------------------------------+-----------------------------------+------------------------------
   1. Program bigger than RAM        | Only the needed pages are in RAM; | 10 GB game on 8 GB laptop;
                                     | rest stays on disk                | large ML dataset
   2. Many programs at once          | Each gets its own address space;  | Chrome + VS Code + Spotify +
                                     | inactive pages are swapped out    | Zoom together
   3. Isolation and security         | One process cannot read or        | A crashing tab does not
                                     | corrupt another's memory          | crash the whole browser
   4. Fast program start             | Demand paging - load pages only   | Large apps open quickly;
     (lazy loading)                  | when first used                   | unused features never loaded
   5. Memory-mapped files            | A file is mapped into memory and  | Databases (SQLite, MongoDB),
                                     | pages load only when touched      | reading a 5 GB log file
   6. Shared libraries               | One copy of a DLL/.so in RAM is   | Python runtime, system DLLs
                                     | shared by many processes          | used by all apps
   7. Creating child processes       | fork() uses copy-on-write - pages | Web servers, multiprocessing
                                     | are copied only when changed      | on Linux
   8. Large but sparse allocations   | Pages get real RAM only when      | Allocating a big buffer but
                                     | written                           | filling only part of it
   9. Simpler programming            | Each program sees memory from 0,  | Developers don't manage
                                     | contiguous, no clash with others  | physical addresses
```

Python - memory-mapped file (virtual memory in action):

import mmap

with open("big_sales.csv", "rb") as f: with mmap.mmap(f.fileno(), 0, access=mmap.ACCESS_READ) as mm: print(len(mm))                          # whole file size, e.g. 5.4 MB last = mm.rfind(b"\n", 0, len(mm) - 1) print(mm[last + 1:].strip())            # b'North,999'

# The file looks like one big bytes object in memory, but the OS loads
# only the pages we actually touch (here, just the last page). This is
# how databases and tools read GB-sized files quickly.

Interview one-liner: "We need virtual memory to run programs larger than
RAM, run many programs together, isolate processes, start programs fast
with demand paging, share libraries, and map files directly into memory."

**FAQ 15.3** -- When does thrashing happen? Connect with real life and with programming / coding cases.

#### Thrashing

**Definition:** Thrashing happens when the combined working set (pages actively needed) of all running processes is BIGGER than RAM. Pages are thrown out and needed again almost immediately, so the system spends most of its time swapping pages instead of doing real work.
**Simple:** Thrashing = too much work for too little RAM, so the computer is busy moving pages, not running programs.
**Example:** A student preparing 6 subjects on a tiny desk that holds only 2 books. Every few minutes they put one book back on the shelf and take another - they spend the whole day swapping books and hardly read anything.

Why it gets worse (the vicious cycle): RAM full -> page faults rise -> processes wait for disk -> CPU usage drops -> OS thinks "CPU is idle, start more processes" -> even less RAM per process -> more page faults -> system freezes.

```text
   Coding cases that cause thrashing:
   Coding case                               | Why it thrashes                 | Fix in code
   ------------------------------------------+---------------------------------+------------------------------------
   Loading a dataset bigger than RAM         | All rows needed at once         | Read in chunks / stream; use
   (pd.read_csv on a 20 GB file, 8 GB RAM)   |                                 | Dask / Polars / database queries
   Too many parallel processes, each loading | Memory = model size x workers   | Fewer workers; share the model;
   a big model (16 workers x 2 GB)           |                                 | use threads for I/O parts
   ML training with too large a batch size   | Tensors + gradients exceed RAM /| Smaller batch; smaller dtype
   or too many DataLoader workers            | GPU memory                      | (float32/16); fewer workers
   Memory leak in a long-running server      | Memory grows every request until| Bounded caches (lru_cache
   (global list/dict keeps growing)          | RAM is full                     | (maxsize=...)), close resources,
                                             |                                 | monitor memory
   Random access over a huge array / hash    | Touches a different page every  | Sort / group data first; access
   table larger than RAM                     | step                            | sequentially; process in blocks
   Recursion or nested loops creating huge   | Many large objects alive at the | Use generators; delete unused
   temporary lists                           | same time                       | data (del, gc.collect())
   Developer machine: IDE + Android emulator | Each needs GBs; total > RAM     | Close unused apps; limit Docker /
   + Docker + 40 browser tabs                |                                 | emulator memory
```

How to recognise thrashing:
- Computer freezes, mouse lags, disk usage ~100%, but CPU usage LOW.
- Windows: Task Manager -> Memory above ~90%; Resource Monitor shows high "Hard Faults/sec".
- Linux: `vmstat 1` shows large si/so (swap in/out); `top` shows high wa (I/O wait).

Python - bounded cache instead of an ever-growing one:

from functools import lru_cache

cache = {}
def get_user_bad(user_id):               # AVOID - grows forever -> leak if user_id not in cache: cache[user_id] = load_from_db(user_id) return cache[user_id]

@lru_cache(maxsize=10_000)               # USE - keeps only 10,000 recent
def get_user(user_id):                   # entries; oldest are removed return load_from_db(user_id)

OS-level fixes (from Q15): working-set model, page-fault-frequency
control, reduce the degree of multiprogramming (fewer processes), add
RAM.

Interview one-liner: "Thrashing happens when the working sets of running
programs do not fit in RAM. In code, I avoid it by streaming data in
chunks, limiting parallel workers, using bounded caches, fixing memory
leaks, and keeping memory access sequential."

**FAQ 15.4** -- In virtual memory, how does the OS decide which program (data) is not needed and should be moved to disk? For example, on a server running many products/services, how does it decide what to transfer?

#### First correction - the OS moves PAGES, not whole programs

**Definition:** The OS does not push a whole program to disk. It moves individual 4 KB pages. A busy service keeps its "hot" pages in RAM; only its unused (cold) pages go to disk.
**Simple:** The OS moves the least-used small pieces, not entire programs.
**Example:** A shop keeps fast-selling items on the front shelf and moves slow-selling items to the godown - it does not move a whole brand out.

#### Page replacement

**Definition:** When RAM is full and a new page is needed, the OS picks a VICTIM page to remove from RAM, using a page replacement algorithm.
**Simple:** Remove the page least likely to be needed soon.

How the OS knows a page is "not needed" - hardware bits in each page
table entry:
- Accessed (reference) bit : set by the CPU whenever the page is read or written. Not set for a long time = cold.
- Dirty (modified) bit     : set when the page is changed. A clean page can simply be dropped (a copy is already on disk); a dirty page must be written to disk first, which is costlier.

```text
   Algorithms:
   Algorithm     | Removes                        | Real-life example         | Used in practice?
   --------------+--------------------------------+---------------------------+------------------------
   FIFO          | The page loaded EARLIEST       | Removing the oldest item  | Rarely - may remove a
                 |                                | in the fridge even if you | busy page; Belady's
                 |                                | eat it daily              | anomaly
   Optimal (OPT) | The page not needed for the    | Knowing the future exam   | Impossible (needs the
                 | LONGEST time in the future     | timetable                 | future) - used only to
                 |                                |                           | compare others
   LRU           | The page not used for the      | Moving clothes you haven't| Ideal, but costly to
                 | LONGEST time in the past       | worn in a year to the loft| track exactly
   Clock /       | Like LRU using the accessed    | Teacher checks a register | YES - Linux, Windows use
   Second chance | bit: bit=1 -> clear it, give a | - recently present gets a | LRU-like variants of
                 | second chance; bit=0 -> remove | warning, absent is removed| this idea
   LFU           | The page used LEAST OFTEN      | Least-borrowed library    | Sometimes (caches)
                 |                                | book goes to the store    |
```

#### What a real OS considers (beyond the algorithm)

1. **Recency:** pages not accessed recently go first (LRU approximation, active / inactive lists in Linux).
2. **Clean before dirty:** clean pages are dropped cheaply; dirty pages need a disk write.
3. **Page type:** file cache pages (already on disk) are usually freed before program data ("anonymous" memory) that needs swap space.
4. **Working set:** each process keeps the pages it is actively using; Windows "trims" the working set of idle processes first.
5. **Process state:** background / minimized / idle processes lose pages before the foreground one.
6. **Limits and priority set by admins:** memory limits per service, swap preference (Linux vm.swappiness), and locked pages that can never be swapped (mlock).
7. **Last option:** if RAM AND swap are full, Linux's OOM killer kills a process (chosen by memory use and oom_score_adj).

#### Server example - one machine running many products

Suppose a server runs: Payment service (used every second), Search
service (used every second), and a monthly Report job (used once).

Python simulation - RAM holds only 3 pages:

from collections import OrderedDict, deque

def lru(refs, frames): ram, faults, evicted = OrderedDict(), 0, [] for p in refs: if p in ram: ram.move_to_end(p)                    # recently used -> keep else: faults += 1 if len(ram) == frames: victim, _ = ram.popitem(last=False)  # least recently used evicted.append(victim) ram[p] = True return faults, evicted

def fifo(refs, frames): ram, order, faults, evicted = set(), deque(), 0, [] for p in refs: if p not in ram: faults += 1 if len(ram) == frames: victim = order.popleft()          # oldest loaded ram.remove(victim) evicted.append(victim) ram.add(p) order.append(p) return faults, evicted

refs = ["PAY", "SEARCH", "REPORT1", "PAY", "SEARCH", "REPORT2", "PAY", "SEARCH", "REPORT3", "PAY", "SEARCH"]
print(fifo(refs, 3))
# (7, ['PAY', 'SEARCH', 'REPORT1', 'REPORT2'])  <- threw out busy pages!
print(lru(refs, 3))
# (5, ['REPORT1', 'REPORT2'])                   <- only report pages out

Result: LRU keeps the busy Payment and Search pages in RAM and moves only
the rarely used Report pages to disk - fewer page faults (5 vs 7).
(Clock behaves like LRU when pages have different access patterns, but in
very short runs where every page's bit is set it falls back to FIFO
order - which is why it is called an APPROXIMATION of LRU.)

#### How we (developers / admins) control it on a server

```text
   Control                           | What it does                         | Example
   ----------------------------------+--------------------------------------+--------------------------------
   Memory limit per service          | A service cannot take more than its  | Docker: --memory=2g;
   (cgroups / containers)            | share; its own pages are reclaimed   | Kubernetes: resources.limits
                                     | first                                |
   Memory requests / reservations    | Guarantees RAM for critical services | Kubernetes resources.requests
   Swap preference                   | How eagerly the OS swaps program     | Linux: vm.swappiness=10 (prefer
                                     | memory vs dropping file cache        | to keep app memory in RAM)
   Lock memory                       | Pages never go to swap               | Databases / low-latency apps
                                     |                                      | use mlock
   OOM priority                      | Which process is killed first when   | oom_score_adj = -1000 for the
                                     | memory runs out                      | database, +500 for batch jobs
   Separate machines                 | Heavy batch jobs don't steal RAM     | Run Reports on a separate
                                     | from live services                   | worker server
   Monitoring                        | Detect swapping early                | free -h, vmstat, Grafana alerts
                                     |                                      | on swap usage
```

Interview one-liner: "The OS swaps out pages, not programs. It uses the
hardware accessed and dirty bits to run an LRU approximation like the
Clock algorithm - cold, clean pages go first. On servers, we guide this
with per-service memory limits, swappiness, locked memory for critical
services, and OOM priorities, so live services like Payment stay in RAM
and rarely used jobs are the ones swapped out."

**FAQ 15.5** -- What is paging? Walk through, step by step, how the OS handles a page fault from the moment a program accesses a missing page - now seen as a DevOps engineer watching it happen on a real production server (PHP-FPM / Laravel), with the commands used to diagnose it and how swap is actually set up.

#### Paging and page fault - quick recap (full OS-internals steps are in Q15)

**Definition:** Paging splits a program's virtual memory into fixed-size PAGES and physical RAM into same-size FRAMES; a page table maps pages to frames. A PAGE FAULT is the CPU asking the OS to supply a page that currently has no RAM mapping. Q15 above already lists the full 7-step handling (MMU/TLB check -> trap -> validity check -> find a frame -> load contents -> update page table -> restart the instruction) - this FAQ does not repeat those steps; it adds the part Q15 does not cover: what this looks like in production, and how you watch and fix it as a DevOps engineer.

#### Minor fault vs major fault (the missing distinction)

**Definition:** A MINOR fault just needs a free RAM frame (e.g. a brand-new, zero-filled page for a growing array) - no disk I/O, cheap, and a normal part of memory allocation. A MAJOR fault needs data to be READ FROM DISK first (a swapped-out page, or an uncached file-backed page) - this is the slow, costly kind.
**Simple:** Minor fault = "just give me an empty page" (fast). Major fault = "go fetch that page from disk" (slow).
**Example:** A PHP-FPM worker writing into a newly allocated PHP array triggers minor faults as it grows - normal and fast. If that worker later needs a page Linux had swapped out, it triggers a major fault - slow.

#### Walk-through on a real server (Laravel export via PHP-FPM, 8 GB Ubuntu

box running Apache, PHP-FPM, MariaDB):
1. A worker builds a large array in memory (e.g. Model::all() for a CSV export). Each time it writes into a freshly allocated page, the CPU raises a page fault; Linux supplies a zero-filled RAM frame - a MINOR fault, no disk I/O yet.
2. Several exports run at once -> many workers doing this together -> RAM gets tight.
3. If swap is enabled, Linux moves some less-recently-used pages out of RAM into swap to free space (see FAQ 15.4 for HOW it picks which pages - clean/cold pages go first).
4. A worker later touches one of those swapped-out pages again -> a MAJOR fault - Linux must read it back from disk before the worker can continue, and the request/job gets slower.

#### Who implements what (virtual memory, paging, swap) and what you own as DevOps

```text
   Concept        | Who implements it                     | What you do in DevOps
   ---------------+----------------------------------------+------------------------------
   Virtual memory | Linux gives every PHP-FPM worker its   | Control how many workers run
                  | own private virtual address space      | and how much memory each uses
   Paging         | Linux maps virtual pages to RAM frames | Monitor memory pressure; look
                  | on demand, handling faults as above    | for it alongside slow requests
   Swap           | Linux MAY move some pages out of RAM   | Decide whether swap is
                  | into a swap file/partition when tight  | enabled and size it correctly
```

Paging itself always works, with or without swap; swap is just one
extra resource Linux can use when managing memory pressure.

#### Commands to run during a slowdown (page faults, swap, and OOM)

free -h                         # available RAM and swap totals
vmstat -y 1 10                  # si/so = swap in/out - see FAQ 15.3 for # how to read sustained si/so as thrashing
pidstat -r -C php-fpm 1 10      # per-process minflt/s (minor) and # majflt/s (major) fault rates
cat /proc/pressure/memory       # recent stalls caused by memory pressure
journalctl -k --since "1 hour ago" | grep -Ei 'oom|out of memory|killed'

```text
   What you see                                  | How to respond
   -----------------------------------------------+------------------------------------
   High minflt/s during worker startup / an export,| Usually normal memory allocation -
   with normal response times                      | no action needed
   High majflt/s with little swap activity          | Check if it follows a deploy/
                                                     | restart; likely uncached
                                                     | file-backed pages loading
   Repeated si/so in vmstat + rising memory          | Host is actively swapping - find
   pressure + slow requests                          | the top memory users and reduce
                                                      | their peak memory or concurrency
   Kernel log shows a process killed by OOM killer   | Check which process, and whether
                                                      | a container/service memory
                                                      | limit was hit
```

#### The actual code fix - batch instead of load-everything (framework example)

**Definition:** This is the same "stream it, don't load it all" principle as FAQ 15.1's Python examples, applied inside a Laravel export job, so each worker's peak memory stays small.
Before (AVOID) : Model::all() builds every record and the whole CSV string in memory at once - big working set, more page faults, more swap pressure under concurrent exports.
After (USE)    : chunkById(1000) fetches 1,000 rows at a time, and fputcsv() writes each row straight to the output file as it goes - only one chunk's worth of memory is ever held.

#### Sizing the worker pool to the memory you actually have (pm.max_children)

**Definition:** If PHP-FPM starts more workers than the server's memory budget allows, the extra memory demand is exactly what drives the swapping described above.
**Worked example:** measured ~120 MiB private RAM per worker under load, 3 GiB budgeted for the PHP-FPM pool (after MariaDB, other services, and OS headroom): 20 workers -> ~2.34 GiB  -> fits inside the 3 GiB budget 40 workers -> ~4.69 GiB  -> exceeds the budget -> memory pressure
Start pm.max_children at the value that fits your measured per-worker
RAM into the pool's budget, then confirm under real load whether
requests start queuing at that limit.

#### Setting up swap on Ubuntu (ext4 root, 2 GiB swap file)

Check first: swapon --show            # existing swap files/partitions free -h                  # RAM and swap totals df -h /                  # free disk space for the new file findmnt -no FSTYPE /     # confirm root filesystem is ext4

Create and enable it: sudo bash -c ' set -e umask 077 dd if=/dev/zero of=/swapfile bs=1M count=2048 conv=excl status=progress mkswap /swapfile swapon /swapfile ' # then add this line once via: sudoedit /etc/fstab /swapfile none swap sw 0 0

```text
   What each line actually does:
   Line                                    | What it does
   ----------------------------------------+-----------------------------------
   dd if=/dev/zero of=/swapfile ... count=2048 | Writes 2 GiB of zeros to
                                                | /swapfile, allocating its disk
                                                | space (conv=excl fails instead
                                                | of overwriting an existing file)
   mkswap /swapfile                            | Formats that file so Linux
                                                | recognises it as swap space
   swapon /swapfile                            | Activates it immediately - this
                                                | is the line that turns it ON
   the /etc/fstab line                         | Makes Linux activate the same
                                                | file again automatically after
                                                | a reboot
```

What actually gets swapped: not a whole program - small memory PAGES
belonging to a process (e.g. parts of a PHP worker's in-memory array)
get moved into the bytes of /swapfile when Linux is short on RAM, and
are read back into RAM if that worker touches them again (a major fault,
as above).

Verify it: `swapon --show` lists /swapfile with USED = 0B right after
enabling (active but empty); during real load, re-run `vmstat -y 1 10`
and watch si/so to see whether Linux is actually using it.

Interview one-liner: "A page fault is the CPU asking the OS for a page -
a minor fault just needs a free RAM frame, a major fault needs a disk
read and is the costly one. On a real server, I watch for this with
free, vmstat, pidstat, and /proc/pressure/memory, fix the root cause by
batching heavy jobs instead of loading everything into memory at once,
size the worker pool to the memory I actually measured, and only reach
for more swap - via dd/mkswap/swapon - as a safety margin, not a fix for
an undersized server."

**FAQ 15.6** -- Explain memory allocation strategies - first fit, best fit, and worst fit - and how each relates to internal and external fragmentation. How do you check which one Ubuntu / a Laravel server actually uses, and what do you control as DevOps?

#### Why this choice exists

**Definition:** When a program asks for one block of memory and SEVERAL free blocks are big enough to give it, the allocator needs a RULE to decide which one to hand out. That rule decides how much space is left over afterwards, and whether later requests can still be satisfied.
**Simple:** More than one free slot fits the request - which one do you give away?
**Example:** A parking attendant with three empty stretches of kerb must decide which stretch to park a car in - the choice changes how much usable kerb space is left for the next car.

#### First fit, best fit, worst fit

Free blocks (address order): 100 KB, 250 KB, 150 KB. Request: 120 KB
(contiguous). The allocator splits the chosen block exactly and returns
the remainder to the free list.

```text
   Strategy   | Rule                                  | Block chosen | Space left over
   -----------+----------------------------------------+--------------+----------------
   First fit  | First block big enough, scanned in     | 250 KB       | 130 KB
              | order (skips 100 KB, stops at 250 KB)  |              |
   Best fit   | Smallest block that still fits          | 150 KB       | 30 KB
   Worst fit  | Largest block available                 | 250 KB       | 130 KB
```

First fit and worst fit picked the same block only because of this
particular order. If the list were 150 KB, then 250 KB, then 100 KB,
first fit would stop at 150 KB while worst fit would still pick 250 KB.

#### Internal vs external fragmentation

Internal fragmentation
**Definition:** Wasted space TRAPPED INSIDE an allocated block, because the allocator rounded up or handed out a fixed-size block bigger than what was asked for.
**Example:** You request 120 KB; the allocator rounds up and gives you 128 KB. The extra 8 KB sits inside your allocation and nobody else can use it.
External fragmentation
**Definition:** Free space scattered in separate GAPS between allocated blocks, so no single gap is big enough even though the gaps add up to enough space in total.
**Example:** Two free gaps of 100 KB and 130 KB exist (230 KB total), but a request for one contiguous 200 KB block fails - neither gap alone is big enough.

#### How each strategy tends to fragment memory

```text
   Strategy   | Fragmentation tendency
   -----------+---------------------------------------------------------
   First fit  | Leaves small, hard-to-reuse gaps near the start of the
              | free list, which build up over time.
   Best fit   | Leaves the SMALLEST possible leftover each time (30 KB
              | above) - but that means it scatters many tiny, almost
              | useless gaps everywhere - often the worst long-term
              | external fragmentation despite "fitting well" each time.
   Worst fit  | Leaves the LARGEST leftover, but keeps cutting into the
              | biggest available block, so no large block survives for
              | a future big request.
   All three can ALSO cause internal fragmentation whenever the allocator
   rounds a request up instead of splitting the block exactly.
```

#### Who actually decides this on a real server (the layers)

```text
   Layer                | What it allocates          | Example rule
   ----------------------+-----------------------------+----------------------------------
   Linux kernel          | Physical RAM pages          | A buddy allocator - splits a
                         |                              | larger block into two equal
                         |                              | halves, or merges them back
   glibc malloc()        | Heap memory for C programs   | Several paths; some search for
                         |                              | the smallest suitable chunk
                         |                              | (best-fit-like), others serve
                         |                              | from a per-thread cache
   PHP's Zend Memory     | Ordinary PHP allocations     | PHP decides this for you when
   Manager               | (e.g. a Laravel array)       | Laravel builds an array/object
```

For a Laravel app: PHP's Zend Memory Manager decides how to allocate
space for a PHP array; Linux's buddy allocator then supplies the
physical RAM pages underneath that - two separate decisions, one layer
on top of the other.

#### How to check which rule is actually in play (commands)

getconf PAGE_SIZE                 # confirms the page size (e.g. 4096)
cat /proc/buddyinfo               # free PHYSICAL blocks by size right # now - Linux's buddy allocator
getconf GNU_LIBC_VERSION          # which glibc malloc() is installed
# inside a matching glibc source checkout, to see ITS rule:
grep -nE 'best fit|smallest chunk|tcache_get' malloc/malloc.c

Important distinction: `ps`/RSS (below) shows how much RAM a process is
USING right now - it does NOT tell you which allocation RULE chose its
blocks. For the rule itself, you read the allocator's own source code,
not a runtime command. There is no system-wide switch to SELECT first
fit / best fit / worst fit on Ubuntu - DevOps decides and sets things
one layer UP from that choice, in the two cases below.

#### Case 1 - Laravel server is running low on RAM (what DevOps decides)

Start with read-only commands: free -h vmstat 1 5 ps -eo pid,%cpu,%mem,rss,etimes,args --sort=-rss | head -20

```text
   Command        | What you look for
   ----------------+--------------------------------------------------------
   free -h        | The `available` column - memory actually free to start
                  | new work. Check it during peak load, not at idle.
   vmstat 1 5     | Sustained `si`/`so` (swap in/out) across several of the
                  | printed rows = ongoing swap I/O, not a one-off blip.
   ps --sort=-rss | Top processes by RSS (Resident Set Size, in KiB) - which
                  | workers/jobs actually hold the RAM right now. RSS can
                  | include shared pages, so summing it across many PHP
                  | workers double-counts some memory.
```

Example reading: a `php artisan queue:work` process shows rss=204800,
etimes=3600 -> it has held ~200 MiB of RAM for the last hour. If
`available` is low AND vmstat shows ongoing si/so while many such
workers are running, what DevOps actually SETS is PHP-FPM's
pm.max_children (worked sizing example in FAQ 15.5) or batching that
job's own memory use - never an allocation strategy, which Linux/PHP
already decide underneath and DevOps never touches directly.

#### Case 2 - Linux can't find one large enough CONTIGUOUS physical block

This shows up with workloads that need huge pages or large DMA/buffer
allocations, even while TOTAL free RAM looks fine - plenty of small
free pages, zero free big ones. getconf PAGESIZE cat /proc/buddyinfo

Example output: 4096

Node 0, zone   Normal   1200  640  180  80  36  15  6  2  1  0  0

Reading it - each column is one "order"; order N holds free blocks of
2^N pages, and the number is how many free blocks of that size exist: Order | Block size (4 KiB pages) | Count in the example ------+--------------------------+----------------------- 0     | 4 KiB                    | 1200 8     | 1 MiB                    | 1 9     | 2 MiB                    | 0 10    | 4 MiB                    | 0

-> Plenty of single 4 KiB pages free, but zero free 2 MiB+ blocks right now - a 2 MiB hugepage request would fail here even though free RAM elsewhere looks healthy. One snapshot alone doesn't prove this CAUSED a failure - also check overall memory pressure and the workload's own error before blaming fragmentation.

If a contiguous-allocation failure IS confirmed, this is the one place
DevOps can actively SET something: trigger one-time compaction (moves
movable pages together to free larger blocks; costs CPU, so run it in
a maintenance window, not under live peak load): sudo sysctl -w vm.compact_memory=1 cat /proc/buddyinfo        # compare higher-order counts, before vs after

Compaction can create larger free physical blocks. It does NOT reclaim
space wasted inside blocks already handed out (internal fragmentation) -
that memory is only freed when the owning process returns it.

#### What you actually control as DevOps (summary)

- One job's peak memory is too high -> batch it instead of loading everything at once (the chunkById()/fputcsv() fix is already covered in FAQ 15.5 - same idea, not repeated here).
- Too many workers running together -> tune pm.max_children to the memory budget you measured (worked sizing example also in FAQ 15.5).
- A worker fails with "Allowed memory size exhausted" -> that is PHP's memory_limit setting capping a single request/worker's allocations; first check WHY peak usage is that high before simply raising it.
- Contiguous physical-page allocation is failing (Case 2 above) -> the one knob that touches the allocator directly: `sysctl -w vm.compact_memory=1`, used sparingly and measured before/after.
None of these CHANGES first fit / best fit / worst fit itself - they
change how much work is demanded of whichever allocator already runs
underneath (PHP's Zend Memory Manager, glibc malloc, Linux's buddy
allocator).

#### When do you actually choose first fit / best fit / worst fit yourself?

**Definition:** Only when you are writing your OWN memory allocator or a custom memory pool. On a normal Laravel/Ubuntu deployment, PHP and Linux already make these choices for you - you use this knowledge to REASON about fragmentation and memory behaviour, then fix it by changing your application's code and configuration, not the allocator.

Interview one-liner: "First fit, best fit, and worst fit are rules for
picking a free block when several are big enough - best fit wastes the
least space per request but scatters tiny unusable gaps over time
(external fragmentation), worst fit keeps breaking up the biggest block,
and any of them can also waste space inside a block if it rounds up
(internal fragmentation). On a real server I don't choose the strategy -
PHP's Zend Memory Manager and Linux's buddy allocator already do - I use
ps/RSS and /proc/buddyinfo to see memory use, and fix real problems by
batching jobs, sizing the worker pool, and setting memory_limit
correctly."

### Q16. Solve the producer-consumer problem with a bounded buffer using semaphores. Explain the roles of empty, full, and mutex.

#### Producer-consumer (bounded buffer) problem

**Definition:** A producer puts items into a fixed-size buffer and a consumer takes them out; we must stop the producer when the buffer is full, stop the consumer when it is empty, and stop both from using the buffer at the same time.
**Example:** A restaurant kitchen (producer) puts dishes on a counter that holds 10 plates; waiters (consumers) pick them up. The cook waits if the counter is full; waiters wait if it is empty.

#### Semaphore

**Definition:** An integer variable used for synchronisation, changed only by two atomic operations: wait(S)   / P(S) : S = S - 1; if S < 0, block. signal(S) / V(S) : S = S + 1; wake a waiting process.
**Example:** Parking-lot display board showing free slots; a car enters only if count > 0.
is either a visual signaling system that transmits information over distance or a synchronization tool in computer science
that controls access to shared resources across multiple processes or threads.
#### Critical section

**Definition:** The part of the code that uses shared data and must be executed by only one process at a time.
**Example:** Updating the shared buffer and its index.

Semaphores used (buffer size N): mutex = 1   -> binary semaphore; only one process touches the buffer at a time (mutual exclusion). empty = N   -> counting semaphore; number of EMPTY slots. Producer waits on it, so it blocks when the buffer is full. full  = 0   -> counting semaphore; number of FILLED slots. Consumer waits on it, so it blocks when the buffer is empty.

Solution (pseudocode):

semaphore mutex = 1, empty = N, full = 0;

Producer:                         Consumer:
while (true) {                    while (true) { item = produce();                 wait(full);    // any item? wait(empty);   // free slot?      wait(mutex);   // lock buffer wait(mutex);   // lock buffer     item = remove_from_buffer(); add_to_buffer(item);              signal(mutex); // unlock signal(mutex); // unlock          signal(empty); // one more free slot signal(full);  // one more item   consume(item);
}                                 }

Walk-through with N = 2:
**Start:** empty = 2, full = 0
Producer adds item 1  : empty = 1, full = 1
Producer adds item 2  : empty = 0, full = 2
Producer tries item 3 : wait(empty) -> empty would go below 0 -> BLOCKS
**Consumer removes one:** full = 1, signal(empty) -> producer wakes up

Important point (order of wait matters): If the producer does wait(mutex) BEFORE wait(empty) and the buffer is full, it holds the lock while sleeping; the consumer can never get mutex to remove an item -> DEADLOCK. Always wait on empty/full first, then mutex.

Real use: print spooler (apps produce jobs, printer consumes), message
queues like Kafka/RabbitMQ, and video streaming buffers.

### Q17. Explain RAID levels (RAID 0, 1, 5, 10) and what problem each one solves.

#### RAID

**Definition:** RAID (Redundant Array of Independent Disks) combines several physical drives into one storage array so the OS sees a single device. The RAID level decides HOW data is placed across the drives and what happens when a drive fails.
**Example:** A Laravel app calls Storage::disk('local')->put(...) and writes the file once; the RAID layer below decides whether to split it across drives, mirror it, or add parity.

#### Why RAID exists (the problem it solves)

A single drive gives one drive's capacity, one drive's speed, and one
point of failure. Combining drives can improve:
- Speed      : several drives work on a read/write at the same time.
- Capacity   : drive space is pooled into one larger volume.
- Availability : with a redundant level, the server keeps serving requests after one drive fails, giving time to replace it.

Two building blocks used by every level below:
- Striping : splitting data into chunks spread across drives (speed).
- Parity   : stored recovery information; if a drive is lost, parity + the surviving data reconstruct what is missing (recovery).

#### RAID 0 - Striping only

**Definition:** Splits data across drives (e.g. Drive1 stores A,C and Drive2 stores B,D) with NO copy and NO parity.
**Tolerates:** 0 drive failures - losing either drive loses all the data.
**Why use it:** Pure speed + full combined capacity. Good for temporary, reproducible data (video render cache, build cache), not for anything that must survive a failure.

#### RAID 1 - Mirroring

**Definition:** Every write goes to two drives identically (a mirror).
**Tolerates:** 1 drive failure out of the pair; the surviving drive has a complete copy, and the array keeps running (degraded) until the failed drive is replaced and resynced.
**Why use it:** Availability for a small server, e.g. a 2-drive Ubuntu box running Apache + Laravel. Usable capacity = only 1 of the 2 drives (the other is the copy) - capacity is the cost paid for availability.

#### RAID 5 - Striping + distributed parity

**Definition:** Data AND parity are both striped across all drives (parity location rotates per stripe, not fixed to one drive).
**Tolerates:** 1 drive failure - parity + remaining drives rebuild it.
**Why use it:** More usable space than RAID 1 for the same drive count (4 drives -> ~3 drives' worth of usable space) with read- heavy, mostly-static data (shared docs, small NAS). Trade- off: every write also updates parity, and a second failure during rebuild loses the array.

#### RAID 10 - Mirrored pairs, then striped

**Definition:** Drives are first mirrored in pairs (like RAID 1), then data is striped across those pairs (like RAID 0). With 4 drives: Drive1+Drive2 = pair A, Drive3+Drive4 = pair B, data striped across pair A and pair B.
**Tolerates:** Any one drive, and often a second drive too - as long as it is not the SAME pair as the first failed drive (if both drives of one pair fail, that pair's data is gone).
**Why use it:** Write-heavy databases (MariaDB/PostgreSQL) that need both speed (striping) and resilience (mirroring). Usable capacity = half the raw drives, same cost trade-off as RAID 1.

#### Quick comparison (four 1 TB drives)

```text
   Level  | Min drives | Usable space | Failures tolerated | Best for
   -------+-----------+--------------+---------------------+------------------
   RAID 0 | 2          | All of it    | None                | Speed, disposable data
   RAID 1 | 2          | Half (1 TB)  | 1 (of the pair)      | Small server/boot volume
   RAID 5 | 3          | ~3 TB of 4   | 1                   | Read-heavy shared storage
   RAID 10| 4          | Half (2 TB)  | 1, sometimes 2       | Write-heavy databases
```

Easy way to remember: RAID 0 splits (speed, no safety). RAID 1 copies
(safety, half space). RAID 5 splits + spreads one parity value per
stripe (space-efficient safety). RAID 10 mirrors pairs, then splits
across the pairs (speed + safety, half space).

#### Where RAID 2, 3, 4, 6 fit (for completeness - rarely tested, but asked)

```text
   Level  | How it differs from 0/1/5/10
   -------+-----------------------------------------------------------------
   RAID 2 | Splits data bit-by-bit; extra drives store Hamming-code check
          | bits. Early design, basically obsolete.
   RAID 3 | Splits data byte-by-byte with ONE fixed dedicated parity drive.
          | Good for large sequential transfers; rare today.
   RAID 4 | Like RAID 3 but splits in larger blocks; still ONE fixed parity
          | drive, which becomes a write bottleneck (every write touches it).
   RAID 6 | Like RAID 5 but keeps TWO independent parity values per stripe
          | (on different drives) -> survives 2 drive failures, at the cost
          | of one extra drive's worth of usable space.
```

There are 7 basic levels (RAID 0-6); RAID 10/01/50/60 are combined
levels built by nesting the basic ones. For exams: know all 7 names.
For real DevOps work: RAID 0, 1, 5, 6, and 10 are what you'll actually see.

#### Developer perspective - what changes in my code?

Nothing. Storage::disk('local')->put('reports/monthly.csv', $csv) still
makes one write; Linux or the RAID controller handles striping/mirroring/
parity underneath the filesystem. What you ARE responsible for:
- Handle storage failures - a full disk or failed write can still happen; check the result and surface it to the job/request handler.
- Use DB transactions for logical consistency (e.g. create a booking and update its seat count together) - RAID protects drives, not logic.
- Know what's regenerable (thumbnails) vs what needs real backups (customer uploads, booking records) - RAID is not a backup.

#### DevOps perspective - checking and managing RAID on Linux (software RAID)

Setup order: physical drives -> partitions -> RAID array (/dev/mdX) ->
filesystem -> mount point.

```text
   How DevOps picks the level (decision table, 1 TB drives):
   Level  | Problem it solves          | Usable space | DevOps chooses it when...
   -------+-----------------------------+--------------+--------------------------
   RAID 0 | Need more space + parallel  | 2 TB from    | Data is temporary/
          | disk I/O, no need to survive| 2 drives     | reproducible (video
          | a failure                   |              | render cache, build cache).
   RAID 1 | Storage must stay available | 1 TB from    | Small 2-drive server, e.g.
          | if one drive fails          | 2 drives     | a Laravel uploads volume
          |                              |              | that must survive 1 failure.
   RAID 5 | Survive 1 failure but want  | 2 TB from    | Read-heavy shared storage
          | more usable space than      | 3 drives     | (docs, small NAS) where
          | RAID 1 gives                |              | usable space is a priority.
   RAID 10| Need write speed AND drive  | 2 TB from    | Write-heavy MariaDB/Postgres
          | failure protection together | 4 drives     | server where storage I/O is
          |                              |              | the measured bottleneck.
```

In short: pick the row whose "problem it solves" matches the workload,
then use its minimum drive count to size the array (see mdadm --create
commands below).

Inspect (read-only, safe anytime): lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS   # drives, partitions, mounts cat /proc/mdstat                             # array health, [UU]=healthy, # [U_]=degraded, shows rebuild % sudo mdadm --detail /dev/md0                  # which partition is which, # Active/Failed Devices count

Create a RAID 1 mirror (destructive - only on confirmed empty drives): sudo parted --script /dev/sdb mklabel gpt mkpart raid-data 1MiB 100% set 1 raid on sudo parted --script /dev/sdc mklabel gpt mkpart raid-data 1MiB 100% set 1 raid on sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb1 /dev/sdc1 sudo mkfs.ext4 /dev/md0 # then add the mdadm.conf ARRAY line + an /etc/fstab line with the # filesystem UUID (from blkid), and mount it.

$ cat /proc/mdstat
**Personalities:** [raid1]
md0 : active raid1 sdc1[1] sdb1[0] 976630336 blocks super 1.2 [2/2] [UU] [=====>...............]  resync = 29.7% (290112/976630) finish=5.8min speed=18200K/sec

unused devices: <none>
-> [2/2] [UU] = both drives healthy and in sync. The initial mirror resync runs once right after --create, same as RAID 5/10 below.

$ sudo mdadm --detail /dev/md0
/dev/md0:
**Raid Level:** raid1
**Raid Devices:** 2
**Total Devices:** 2
**State:** clean, resyncing
**Active Devices:** 2
**Working Devices:** 2
**Failed Devices:** 0
-> ~1 TB usable from two 1 TB drives (the second drive is a full copy, not extra capacity).

Create a RAID 0 stripe (2 drives, pure speed, no redundancy): sudo parted --script /dev/sdb mklabel gpt mkpart raid-data 1MiB 100% set 1 raid on sudo parted --script /dev/sdc mklabel gpt mkpart raid-data 1MiB 100% set 1 raid on sudo mdadm --create /dev/md0 --level=0 --raid-devices=2 /dev/sdb1 /dev/sdc1 sudo mkfs.ext4 /dev/md0

$ cat /proc/mdstat
**Personalities:** [raid0]
md0 : active raid0 sdc1[1] sdb1[0] 1953260928 blocks super 1.2 512k chunks

unused devices: <none>
-> No [UU] health marker at all - RAID 0 has nothing to mirror, so there is no "degraded" state; a single drive failing loses md0.

$ sudo mdadm --detail /dev/md0
/dev/md0:
**Raid Level:** raid0
**Raid Devices:** 2
**Total Devices:** 2
**State:** clean
**Active Devices:** 2
**Working Devices:** 2
**Failed Devices:** 0
-> ~2 TB usable from two 1 TB drives (both drives hold real data, no copy and no parity).

Create a RAID 5 array (3 drives, striping + distributed parity): sudo parted --script /dev/sdb mklabel gpt mkpart raid-data 1MiB 100% set 1 raid on sudo parted --script /dev/sdc mklabel gpt mkpart raid-data 1MiB 100% set 1 raid on sudo parted --script /dev/sdd mklabel gpt mkpart raid-data 1MiB 100% set 1 raid on sudo mdadm --create /dev/md0 --level=5 --raid-devices=3 /dev/sdb1 /dev/sdc1 /dev/sdd1 sudo mkfs.ext4 /dev/md0

$ cat /proc/mdstat
**Personalities:** [raid6] [raid5] [raid4]
md0 : active raid5 sdd1[2] sdc1[1] sdb1[0] 1953260544 blocks super 1.2 level 5, 512k chunk, algorithm 2 [3/3] [UUU] [=====>...............]  resync = 28.4% (277984/976630) finish=4.1min speed=11199K/sec

unused devices: <none>
-> [3/3] [UUU] = all 3 drives healthy. The initial parity build/resync runs once right after --create, even with no failed drive yet.

$ sudo mdadm --detail /dev/md0
/dev/md0:
**Raid Level:** raid5
**Raid Devices:** 3
**Total Devices:** 3
**State:** clean, resyncing
**Active Devices:** 3
**Working Devices:** 3
**Failed Devices:** 0
-> ~2 TB usable from three 1 TB drives (1 drive's worth of space is spent on distributed parity).

Simulate a drive failure and watch the rebuild: sudo mdadm /dev/md0 --fail /dev/sdc1 cat /proc/mdstat # [3/2] [U_U] -> array degraded, still serving reads/writes sudo mdadm /dev/md0 --remove /dev/sdc1 sudo mdadm /dev/md0 --add /dev/sde1        # new/replacement partition watch -n 5 cat /proc/mdstat # recovery = 42.1% ... -> rebuilding parity onto sde1 # eventually back to [3/3] [UUU]

Create a RAID 10 array (4 drives, mirrored pairs + striping): sudo parted --script /dev/sdb mklabel gpt mkpart raid-data 1MiB 100% set 1 raid on sudo parted --script /dev/sdc mklabel gpt mkpart raid-data 1MiB 100% set 1 raid on sudo parted --script /dev/sdd mklabel gpt mkpart raid-data 1MiB 100% set 1 raid on sudo parted --script /dev/sde mklabel gpt mkpart raid-data 1MiB 100% set 1 raid on sudo mdadm --create /dev/md0 --level=10 --raid-devices=4 \ /dev/sdb1 /dev/sdc1 /dev/sdd1 /dev/sde1 sudo mkfs.ext4 /dev/md0

$ cat /proc/mdstat
**Personalities:** [raid10]
md0 : active raid10 sde1[3] sdd1[2] sdc1[1] sdb1[0] 1953260544 blocks super 1.2 512K chunks 2 near-copies [4/4] [UUUU]

unused devices: <none>
-> [4/4] [UUUU] = all 4 members healthy. Internally sdb1+sdc1 form one mirrored pair and sdd1+sde1 form the other; data is striped across the two pairs.

$ sudo mdadm --detail /dev/md0
/dev/md0:
**Raid Level:** raid10
**Raid Devices:** 4
**Total Devices:** 4
**State:** clean
**Active Devices:** 4
**Working Devices:** 4
**Failed Devices:** 0
-> ~2 TB usable from four 1 TB drives (half the raw capacity, same mirroring cost as RAID 1, but striped across the pairs for speed).

If sdb1 fails: [4/3] [_UUU] - degraded but still fully readable because
its mirror partner sdc1 is still up. If sdb1 AND sdc1 BOTH fail (the
same pair), that pair's data is gone and the whole array fails - this
is why RAID 10 tolerates "any one drive, sometimes two" (two is only
safe when the second failure is in a DIFFERENT pair).

RAID 6 only changes the create flags (needs 2 extra parity drives'
worth of tolerance): --level=6 --raid-devices=4 - same read/output
pattern as RAID 5 above, but /proc/mdstat shows raid6 and the array
survives 2 simultaneous drive failures instead of 1.

Replacing a failed drive: mark it failed and remove it, physically swap
the disk, partition the new one, then re-add it; Linux rebuilds the
mirror/parity automatically: sudo mdadm /dev/md0 --fail /dev/sdb1 --remove /dev/sdb1 sudo mdadm /dev/md0 --add /dev/sdd1 watch -n 5 cat /proc/mdstat        # wait for [2/2] [UU] again

Practical rule of thumb: 2 drives + want to survive 1 failure -> RAID 1.
4 drives + a write-heavy database -> RAID 10. Either way, RAID is not a
backup - keep separate, versioned backups, because a deleted table or a
bad write is replicated/striped by RAID too, not undone by it.

Interview one-liner: "RAID 0 stripes for speed with no redundancy, RAID 1
mirrors for availability at half the capacity, RAID 5 stripes data and
parity together for a good space/safety balance, and RAID 10 mirrors
pairs of drives and then stripes across those pairs for both speed and
safety. I check array health with /proc/mdstat and mdadm --detail, and I
still keep separate backups because RAID protects against drive failure,
not against deleted data or bad writes."

### Q18. Explain file allocation methods - contiguous, linked, and indexed allocation.

#### File allocation - the problem it solves

**Definition:** When a file needs several blocks on disk, the filesystem must decide which physical blocks to use and how to record that mapping so it can find the data again later. The three classic methods differ only in HOW that mapping is stored and looked up.
**Example:** Laravel's Storage::disk('public')->put('reports/booking.csv', $csv) hands ext4 a path and some bytes; ext4 decides which blocks hold those bytes and how to record the mapping.

#### Contiguous allocation

**Definition:** All of a file's blocks sit next to each other. The filesystem remembers only {start block, length}; block N of the file = start + N (pure arithmetic, no lookup).
Example 1  : Cinema seats - a family of 4 booked together at seats 20-23. To find seat 3 you just compute 20 + 3 = 23.
Example 2  : A large MP4 recording on a fresh HDD - keeping its blocks in one run lets the disk head read a long stretch without jumping around, which matters most on spinning disks.
Example 3  : ext4 "extents" - a modern filesystem still allocates contiguous RANGES (extents) for speed. filefrag -v prints "1 extent found" when a file is one contiguous run.
**Trade-off:** Fastest lookup and fastest sequential read. Hard to grow in place if the very next block is already taken - the file may need to move, or gain a second extent.

#### Linked allocation

**Definition:** Blocks can sit anywhere free; each block stores a pointer to the next block. The filesystem remembers only the starting block, then walks the chain.
Example 1  : A treasure hunt - clue 1 tells you where clue 2 is, clue 2 tells you where clue 3 is, and so on to the prize. You can't skip straight to clue 5 without walking the chain.
Example 2  : A camera's growing video file on a FAT32 SD card - as more footage is recorded, the next free cluster (wherever it happens to be on the card) gets linked onto the end of the chain; no need to find one giant free run up front.
Example 3  : An append-only application log - each new block of entries links onto the end of the existing chain; the earlier blocks never move, so writes stay cheap.
**Trade-off:** Easy to grow (link in any free block, anywhere). Slow random access - reaching block 10,000 means following 10,000 pointers; one corrupted pointer breaks everything after it in the chain.

#### Indexed allocation

**Definition:** Blocks can sit anywhere free; a separate index block (or structure) stores the list of block numbers for the file. To reach block N, the filesystem looks up entry N in the index and jumps straight there.
Example 1  : A book's table of contents - look up "Chapter 4" and jump straight to its page instead of flipping through every earlier page.
Example 2  : A MariaDB table file - the DB engine asks for a page from the middle of a large data file. ext4's extent map (an index of ranges, not individual blocks) lets it jump straight to the right range instead of scanning from the start.
Example 3  : A Unix inode - the inode stores direct block pointers (and pointers to indirect blocks for very large files), so the OS reads the inode once and can then reach any block of the file directly.
**Trade-off:** Fast random access even when blocks are scattered across the disk. The index itself takes extra storage and is one more thing to read before the real data.

#### Quick comparison

```text
   Method     | Finds a block by        | Grows how            | Best at
   -----------+--------------------------+-----------------------+------------------
   Contiguous | start + offset (math)    | hard (needs free run) | Sequential read
   Linked     | follow the pointer chain| easy (link anywhere)  | Append-only write
   Indexed    | look up the index entry | easy (extend index)   | Random access
```

Easy way to remember: Contiguous CALCULATES the block. Linked FOLLOWS
the chain. Indexed LOOKS UP the block.

#### Developer perspective - what do I control in Laravel?

You choose what to write, how to read it, and which disk/path to use;
the filesystem decides the actual block placement. Storage::disk('public')->put('reports/bookings.csv', $csv);
- Exporting a large CSV -> stream rows instead of building the whole file in memory. A sequential write, which plays to contiguous/extent layouts.
- Serving a large video -> use a server/CDN that supports HTTP Range requests so a viewer can jump to the middle. Random access from the app's point of view, which an indexed/extent map serves well.
- Writing application logs -> append and rotate rather than rewrite, matching how linked- and extent-based filesystems extend a growing file cheaply.

#### DevOps perspective - how do you choose and set the allocation method?

**Key point:** You don't pick "contiguous / linked / indexed" directly. You pick a FILESYSTEM when provisioning storage (ext4, XFS, FAT32, ...), and that filesystem's own design decides which allocation strategy it uses internally.
**Who decides:** A DevOps engineer or sysadmin, at provisioning time - either the OS installer picks one for the root filesystem, or the engineer picks one manually for an added drive or RAID volume (see Q17 for the RAID layer underneath it).

What each real filesystem choice implies: ext4 / XFS (Linux server volumes) -> extent-based: contiguous ranges of blocks indexed by an extent tree. Good default for Laravel uploads, application logs, and database data files. FAT32 / exFAT (USB sticks, SD cards, camera/IoT media) -> classic linked allocation via the File Allocation Table. Simple and portable across OSes, but slower on random access and has no journaling. A database engine's own B-tree index (MariaDB/Postgres) is a SEPARATE indexed layer built on top of whatever the filesystem does underneath - don't confuse the DB's index with the filesystem's block map; they solve the same idea at two layers.

Setting it up (new empty RAID array /dev/md0, mount ext4 at /srv/data): lsblk -f                                   # confirm it's empty/unused sudo mkfs.ext4 /dev/md0                    # format = choose the # allocation strategy sudo mkdir -p /srv/data sudo mount /dev/md0 /srv/data findmnt --mountpoint /srv/data -o SOURCE,TARGET,FSTYPE sudo blkid /dev/md0                        # get UUID, for fstab # /etc/fstab line to persist across reboot: # UUID=<filesystem-uuid> /srv/data ext4 defaults 0 2

Diagnosing allocation/fragmentation on an existing file: file=/srv/data/uploads/video.mp4 findmnt -T "$file" -o SOURCE,TARGET,FSTYPE  # which filesystem: ext4 df -h "$file"                               # how much free space filefrag -v "$file"                         # the file's own extents

"1 extent found"  -> the file sits in one contiguous range - fast sequential read, nothing to diagnose.
"3 extents found" -> the file is split into 3 ranges; each extent still records {start, length}, so ext4 is really doing indexed allocation OVER a set of contiguous extents - arithmetic inside an extent, lookup across extents.

**Rule of thumb:** Default to ext4/XFS for general Linux server storage (Laravel uploads, DB files, logs) - extent-based gives contiguous- style performance with indexed flexibility. Only reach for FAT32/ exFAT when the data must be read on Windows, cameras, or embedded devices, and accept its linked-allocation performance trade-off in exchange for that compatibility.

Interview one-liner: "Contiguous allocation stores a file's blocks
together and finds any block by arithmetic; linked allocation scatters
blocks and follows pointers to the next one, which FAT-style
filesystems still use today; and indexed allocation keeps a separate
map of block locations, which modern filesystems like ext4 implement
as an extent tree, so one file can have a few contiguous ranges that
are looked up directly instead of walked one block at a time. As a
DevOps engineer I don't choose the allocation method directly - I
choose ext4/XFS for Linux server volumes and FAT32 only when cross-
platform or device compatibility is required, then use findmnt, df,
and filefrag to see how a real file is actually laid out."

### Q19. How does a DevOps engineer configure and troubleshoot swap, virtual memory, software RAID, and file allocation on Ubuntu? List 20 useful Linux commands - for each, show sample output, explain what it means, and say when to use it.

#### How to read this answer

This is the "cheat sheet" version of FAQ 15.5 (swap), FAQ 15.6 (memory
allocation), Q17 (RAID), and Q18 (file allocation) - 20 commands, in
the order you'd actually reach for them, grouped into the 4 areas the
question names. Each entry gives the command, a sample output, what
that output means, and the real situation that makes you run it. Go to
the matching FAQ/Q number for the full walkthrough behind any of them.

#### Area 1 - Swap and virtual memory (commands 1-6)

1. free -h $ free -h total   used   free  shared  buff/cache  available Mem:          16Gi    8.1Gi  1.9Gi  420Mi   6.0Gi       7.2Gi Swap:         2.0Gi   256Mi  1.7Gi
**Means:** `available` is RAM Linux can still hand to new work right now, after accounting for reclaimable cache.
Use it when: Checking headroom during real/peak traffic, not idle.

2. vmstat 1 5 $ vmstat 1 5 procs -----memory---- ---swap-- -----io---- -system-- ------cpu----- r  b   free   buff  cache   si   so    bi    bo   in   cs us sy id 2  0  1.9G   120M   5.8G    0    0     4    12  180  310  8  3 89 3  1  1.7G   118M   5.8G  512 2048     8    40  210  340 15  6 72
**Means:** si/so > 0 across several rows = Linux is actively moving pages to/from swap right now, not a one-off.
Use it when: `free` shows swap in use and the app feels slow - this confirms whether swapping is ONGOING or settled down.

3. swapon --show $ swapon --show NAME       TYPE SIZE USED PRIO /swapfile  file   2G 256M   -2
**Means:** Lists every active swap area, its size, and how much of it currently holds swapped-out pages (USED).
Use it when: Confirming a swap file exists and is actually enabled, before or after creating one.

4. sudo mkswap /swapfile $ sudo mkswap /swapfile Setting up swapspace version 1, size = 2 GiB (2147479552 bytes) no label, UUID=3f1c2e6a-....
**Means:** Formats an already-sized file (from `dd`, see FAQ 15.5) so the kernel recognises it as swap space.
Use it when: Step 2 of creating new swap - after sizing the file, before turning it on.

5. sudo swapon /swapfile $ sudo swapon /swapfile          # no output on success $ swapon --show                  # re-run #3 to verify NAME       TYPE SIZE USED PRIO /swapfile  file   2G    0   -2
**Means:** Activates the swap file immediately - this is the command that actually turns swap ON.
Use it when: Final step of adding swap. Add the matching line to /etc/fstab so it's enabled again after reboot.

6. sudo sysctl -w vm.swappiness=20 $ sysctl vm.swappiness            # check current value first vm.swappiness = 60 $ sudo sysctl -w vm.swappiness=20 vm.swappiness = 20
**Means:** swappiness is a 0-100 POLICY, not a percentage of RAM used - lower values make Linux prefer reclaiming file cache over swapping process pages.
Use it when: Swap activity (from #2) is hurting latency on a memory-sensitive service; test a lower value and compare #1/#2 before and after. Persist a tested value in /etc/sysctl.d/99-local-memory.conf.

#### Area 2 - Memory allocation and fragmentation (commands 7-8)

7. cat /proc/buddyinfo $ getconf PAGESIZE 4096 $ cat /proc/buddyinfo Node 0, zone   Normal   1200  640  180  80  36  15  6  2  1  0  0
**Means:** Each column is one "order" - order N holds free blocks of 2^N pages. Here order 8 (1 MiB) has 1 free block; orders 9-10 (2/4 MiB) have 0 - no large contiguous free regions right now, even though many 4 KiB pages are free.
Use it when: A workload needing huge pages or a large contiguous buffer fails to allocate even though `free -h` looks fine - this checks CONTIGUOUS free space, not total.

8. sudo sysctl -w vm.compact_memory=1 $ sudo sysctl -w vm.compact_memory=1 vm.compact_memory = 1 $ cat /proc/buddyinfo            # re-run #7, compare higher orders
**Means:** Triggers one-time compaction - Linux moves movable pages together to free up larger contiguous blocks.
Use it when: #7 confirmed a contiguous-allocation failure. Costs CPU and can affect latency, so run it in a maintenance window, then retry the allocation that failed.

#### Area 3 - Software RAID (commands 9-14)

9. lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS $ lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS sdb      931.5G disk sdb1     931.5G part linux_raid_member sdc      931.5G disk sdc1     931.5G part linux_raid_member md0      931.5G raid1 ext4         /srv/data
**Means:** Shows every disk, its partitions, what's already on them, and where things are mounted.
Use it when: Before creating an array - confirming which partitions are genuinely empty vs. already in use.

10. cat /proc/mdstat $ cat /proc/mdstat
**Personalities:** [raid1]
md0 : active raid1 sdc1[1] sdb1[0] 976630336 blocks super 1.2 [2/2] [UU]
unused devices: <none>
**Means:** [2/2] [UU] = both members healthy. [2/1] [U_] would mean the array is degraded - one member is down.
Use it when: Routine health check, and the first thing to check after any failure alert.

11. sudo mdadm --detail /dev/md0 $ sudo mdadm --detail /dev/md0 /dev/md0:
**Raid Level:** raid1
**Active Devices:** 2
**Failed Devices:** 0
**Means:** Confirms the actual RAID level and which physical partition sits in which slot.
Use it when: Verifying what level an existing array really is, or identifying which drive to physically replace.

12. sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb1 /dev/sdc1 $ sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 \ /dev/sdb1 /dev/sdc1 mdadm: Note: this array has metadata at the start and ... mdadm: array /dev/md0 started.
**Means:** Creates a new array and writes RAID metadata onto the member partitions - destructive on anything but confirmed-empty partitions.
Use it when: Provisioning new redundant storage. Swap --level=0/5/10 and the partition count per Q17's decision table.

13. sudo mdadm /dev/md0 --fail /dev/sdb1 --remove /dev/sdb1 $ sudo mdadm /dev/md0 --fail /dev/sdb1 --remove /dev/sdb1 mdadm: set /dev/sdb1 faulty in /dev/md0 mdadm: hot removed /dev/sdb1 from /dev/md0
**Means:** Marks a bad member faulty, then detaches it from the array so it can be physically swapped out.
Use it when: A drive has failed or is about to, before replacing the physical disk.

14. sudo mdadm /dev/md0 --add /dev/sdd1 $ sudo mdadm /dev/md0 --add /dev/sdd1 mdadm: added /dev/sdd1 $ watch -n 5 cat /proc/mdstat        # re-run #10 until [2/2] [UU]
**Means:** Adds the new/replacement partition; Linux starts rebuilding the mirror/parity onto it automatically.
Use it when: Right after #13, once the new disk is partitioned and ready - then watch #10 until recovery finishes.

#### Area 4 - Filesystem, mounting, and file allocation (commands 15-20)

15. sudo mkfs.ext4 /dev/md0 $ sudo mkfs.ext4 /dev/md0 Creating filesystem with 244157440 4k blocks and 61054976 inodes ...
**Means:** Formats the empty array with ext4 - this is where you pick the allocation strategy (ext4's extent-based scheme, see Q18), not something chosen at mount time.
Use it when: Once, right after creating a brand-new array - never on a volume that already holds data you want to keep.

16. sudo mount /dev/md0 /srv/data $ sudo mkdir -p /srv/data $ sudo mount /dev/md0 /srv/data      # no output on success
**Means:** Attaches the filesystem on /dev/md0 to the directory /srv/data - files written under /srv/data now live on that RAID array.
Use it when: Making a newly formatted (or existing) volume usable by an app like Laravel.

17. findmnt --mountpoint /srv/data -o SOURCE,TARGET,FSTYPE,OPTIONS $ findmnt --mountpoint /srv/data -o SOURCE,TARGET,FSTYPE,OPTIONS SOURCE    TARGET     FSTYPE OPTIONS /dev/md0  /srv/data  ext4   rw,relatime
**Means:** Proves WHAT is actually mounted WHERE right now - device, filesystem type, and read/write mode.
Use it when: Verifying a mount succeeded, or diagnosing "files are going somewhere unexpected" (see scenario below).

18. sudo blkid /dev/md0 $ sudo blkid /dev/md0 /dev/md0: UUID="3f1c2e6a-9b7d-4e21-8f0a-123456789abc" TYPE="ext4"
**Means:** Reports the filesystem's UUID - a stable identifier that doesn't change if device names shuffle (/dev/sdb could become /dev/sdc after a reboot, but the UUID won't).
Use it when: Writing the /etc/fstab line so this volume mounts automatically, and correctly, after every reboot.

19. filefrag -v /srv/data/uploads/video.mp4 $ filefrag -v /srv/data/uploads/video.mp4 Filesystem type is: ef53 ext  logical_offset  physical_offset  length 0        0..255        8000..8255      256 /srv/data/uploads/video.mp4: 1 extent found
**Means:** This file sits in ONE contiguous range on the ext4 filesystem - block 100 of the file = device block 8000 + 100 = 8100 (see Q18 for the 2-extent example).
Use it when: Diagnosing slow large sequential reads and checking whether a file's blocks are fragmented across extents.

20. sudo umount /srv/data $ sudo umount /srv/data              # no output on success $ sudo umount /srv/data              # if something is still using it: umount: /srv/data: target is busy.
**Means:** Detaches the filesystem from /srv/data. "target is busy" means a process still has an open file or its working directory there (check with `lsof +D /srv/data`).
Use it when: Before physically removing a drive, or any maintenance that needs the volume offline.

#### Practical scenario - RAID 1 for Laravel uploads, start to finish

**Setup:** #12 create /dev/md0 (RAID 1) -> #15 mkfs.ext4 /dev/md0 -> #16 mount /dev/md0 /srv/data -> #17 findmnt to confirm it's really ext4 on /dev/md0, not just an empty directory.
**Persist across reboot:** #18 blkid /dev/md0 to get the UUID, then add one line to /etc/fstab: UUID=3f1c2e6a-9b7d-4e21-8f0a-123456789abc /srv/data ext4 defaults 0 2 Test it without rebooting: `sudo mount -a` (mounts anything in fstab not already mounted) then re-run #17 to confirm.
Confirm uploads use the RAID filesystem : Point Laravel's upload disk at /srv/data/uploads, then run #17 again with /srv/data/uploads as the target - it still reports /dev/md0, because a subdirectory of a mounted filesystem is on that same filesystem.
If Laravel writes while /srv/data is UNMOUNTED : /srv/data is just an ordinary empty directory on the ROOT filesystem at that point - the write still succeeds, but the file lands on the root disk, not on the RAID array. When someone later mounts /dev/md0 back onto /srv/data, that file becomes invisible (mount "shadows" whatever was already in the directory) even though it's still sitting on the root filesystem. This is why #17/findmnt is run to CONFIRM the mount before pointing an app at a path, not just before creating it.

Interview one-liner: "I check RAM/swap health with free, vmstat, and
swapon --show, and only create new swap or tune swappiness after
confirming sustained si/so activity. For memory allocation I don't
change the allocator - I use /proc/buddyinfo to see if contiguous
physical blocks exist and vm.compact_memory as the one lever if they
don't. For RAID I pick the level from the workload (Q17's table), then
use lsblk/mdstat/mdadm --detail to build and monitor the array. For
filesystems I format with mkfs.ext4, mount it, and always verify with
findmnt and the UUID in /etc/fstab - because an app writing to an
unmounted mount point silently writes to the wrong disk, which findmnt
is what catches."

### Q20. Explain user mode and kernel mode. What is the use of having two modes? Give a real-time application example of a mode switch.

#### User mode and kernel mode (simple definition first)

**Definition:** These are the two privilege levels (settings) a CPU can run in. In USER MODE a program can only touch its own memory and cannot directly use hardware - it is restricted. In KERNEL MODE (also called supervisor mode) the OS runs with full access to hardware, memory, and every other process. A hardware bit (the mode bit) tells the CPU which one is active right now.
**Simple:** User mode = a restricted guest. Kernel mode = the owner with full keys to the whole building.
**Example:** A bank - customers (user mode) can use the lobby and ATM but cannot enter the vault; only bank staff (kernel mode) can open the vault, move cash, or change the safe's settings. A customer who needs vault access must ask staff to do it for them.

#### Why two modes exist (the use of having them)

**Definition:** Without this separation, a single buggy or malicious program could directly write to another program's memory, crash a device driver, or stop the whole OS, because it would have the same hardware power as the OS itself. The two-mode design PROTECTS the system: user programs are boxed in, and only the trusted kernel code can touch hardware and shared resources.
**Simple:** The use is protection and stability - one crashing app should not take down the whole computer or read another app's private data.
**Example:** Chrome running one tab (user mode) cannot directly read WhatsApp Desktop's memory or your disk's raw sectors. If a tab crashes, only that tab closes - Windows and your other apps keep running, because the tab never had direct hardware access to break.

#### What a user-mode program must do to get kernel work done

**Definition:** A user-mode program cannot read a file, use the network, or allocate memory by itself - it must ask the kernel through a SYSTEM CALL (e.g. open(), read(), write(), malloc() internally calling the kernel). The CPU's mode bit flips from user to kernel, the kernel does the work on the program's behalf, then flips back to user mode and returns the result.
**Simple:** The app politely asks the OS to do the risky part; it cannot do it directly itself.
**Example:** Clicking "Save" in MS Word - Word (user mode) cannot write bytes to the disk controller itself; it calls a system call, the kernel takes over in kernel mode, writes the file safely, then control returns to Word in user mode.

Mode switch - step by step (e.g. reading a file):
1. Program runs in USER MODE, calls read(fd, buf, size).
2. CPU executes a special trap/syscall instruction -> mode bit flips to KERNEL MODE.
3. Kernel validates the request (is fd valid? does this process own it?), then talks to the disk driver to fetch the data.
4. Kernel copies the data into the program's buffer.
5. Mode bit flips back to USER MODE; the program's read() call returns with the data, as if nothing special happened.

```text
   Feature              | User mode                     | Kernel mode
   ---------------------+--------------------------------+---------------------------
   Who runs here        | Normal apps (browser, Word,    | OS core, device drivers
                        | your code)                     |
   Hardware access      | None directly                  | Full - CPU, memory, disks,
                        |                                 | network cards
   Memory access        | Only its own process memory    | All memory, all processes
   A crash here         | Only that program crashes      | Can crash the whole system
   How you get kernel   | System call (trap)              | -
   work done            |                                  |
   Example instruction  | Ordinary arithmetic, app logic  | Privileged instructions
                        |                                  | (disk I/O, interrupt
                        |                                  | control, page table edits)
```

#### Real-time application example - a web server handling a request

**Definition:** Even a single HTTP request flips between the two modes several times, because each piece of real work (network, disk, memory) must go through the kernel.
**Walk-through:** A Laravel/Node server receiving one API request -
1. Network card receives the request -> kernel mode handles the interrupt and hands the bytes to the server process.
2. Server code (user mode) parses the request and decides what to do.
3. Server queries the database -> this needs a network/socket system call -> kernel mode sends the query and waits for the reply.
4. Database driver reads data from disk -> kernel mode again (disk I/O is privileged).
5. Server code (user mode) builds the JSON response.
6. Sending the response back -> another system call -> kernel mode writes it onto the network card.
**Why it matters here:** If step 3 or 4 could be done directly in user mode with no check, a bug in the app could corrupt the disk or another tenant's data on a shared server - the mode switch is what keeps one request isolated from everything else running on that machine.

Other everyday real-time examples:
- Opening a file in a text editor -> open()/read() system calls.
- Playing a video -> user-mode player app asks the kernel-mode GPU/ audio drivers to actually push frames and sound to hardware.
- A mobile app checking GPS location -> it cannot read the GPS chip itself; it calls an OS API, which runs in kernel mode to talk to the hardware, then returns the coordinates to the app.

Interview one-liner: "User mode is restricted - apps can only touch
their own memory and must ask the kernel for anything involving
hardware. Kernel mode has full access and does that privileged work on
the app's behalf through a system call, then switches back. The use of
having two modes is protection and stability: a crash or bug in one
user-mode app cannot corrupt hardware, another process's memory, or
bring down the whole system. Even a single web request flips modes
several times - for the network interrupt, the database I/O, and the
disk read - each time trusting only the kernel with the risky part."

##### Q20 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 20.1** -- On a real Ubuntu/Laravel server, where exactly do user mode and kernel mode sit, and how do I observe the switch with DevOps commands (ps, strace, top, namei)?

#### The Linux layer stack (where the mode boundary actually sits)

**Definition:** User mode sits ABOVE the system call interface; kernel mode sits BELOW it. The same physical CPU runs both - it just flips its privilege bit depending on which layer is currently executing.
**Simple:** Everything above "system call interface" in the stack below is user mode; everything at or below it is kernel mode.

```text
   Layer (top to bottom)            | Role on an Ubuntu server
   ----------------------------------+--------------------------------------
   Applications (PHP-FPM, Apache,    | PHP-FPM runs your Laravel code;
   Bash)                             | application logic, e.g. decoding
                                     | JSON, runs here - USER MODE.
   Runtime and libraries (PHP,       | PHP's own engine and glibc prepare
   glibc)                            | the request but still run as the
                                     | process's own code - USER MODE.
   System call interface             | The boundary itself - calls like
                                     | openat(), read(), write() are how
                                     | user mode asks for kernel work.
   Linux kernel (filesystem, memory, | Checks permissions, manages memory,
   scheduler, networking) + drivers  | schedules CPU, talks to devices -
                                     | KERNEL MODE.
   Hardware (CPU, RAM, SSD, NIC)     | The CPU enforces the privilege
                                     | rules; RAM holds data; the SSD
                                     | stores files.
```

Where Ubuntu fits: Ubuntu IS both layers together - the Linux kernel
plus user-space software (Bash, systemd, PHP, your app). Even a command
run with `sudo` still executes its own code in user mode; `sudo` only
changes WHICH account's permissions the kernel checks when that code
asks for something.

#### Walk-through - a Laravel file read through the layers

**Code:** file_get_contents('/var/www/app/config.json');
1. **USER MODE:** PHP-FPM runs your Laravel code and requests to open the file.
2. **KERNEL MODE:** the CPU enters the kernel via a system call. Linux checks the PHP-FPM worker's file permissions and returns a file descriptor if access is allowed.
3. **KERNEL MODE:** PHP requests the file's contents (another system call); Linux supplies the bytes from the page cache, or reads them from disk if not cached.
4. **USER MODE:** PHP resumes and processes the bytes - e.g. your json_decode() call runs entirely in user mode, no kernel involvement.

#### DevOps commands to actually see this happening

1. ps - see what runs in user space, and as which account $ ps -eo pid,user,args | grep '[p]hp-fpm' 1204 root      php-fpm: master process (/etc/php/8.4/fpm/php-fpm.conf) 1290 www-data  php-fpm: pool www 1291 www-data  php-fpm: pool www
**Means:** Both master and workers run PHP-FPM code in user mode. The USER column is the Linux account the kernel checks permissions against whenever that process asks for a file, socket, or other resource.
Use it when: Confirming which account actually owns a running worker, before checking file permissions for it.

2. strace - watch a process cross into kernel mode $ sudo apt install strace php-cli $ demo_file=$(mktemp) $ printf 'Hello from Linux\n' > "$demo_file" $ strace -e trace=openat,read -P "$demo_file" \ php -r 'echo file_get_contents($argv[1]);' "$demo_file" openat(AT_FDCWD, "/tmp/tmp.ABC123", O_RDONLY) = 3 read(3, "Hello from Linux\n", 8192)          = 17 Hello from Linux

```text
        What you see              | What happens
        ---------------------------+-----------------------------------
        php -r ...                | PHP executes your code in USER MODE.
        openat(...) = 3           | CPU enters KERNEL MODE; Linux checks
                                   | access and returns file descriptor 3.
        read(3, ...) = 17         | CPU enters KERNEL MODE again; Linux
                                   | returns 17 bytes (maybe from page
                                   | cache, maybe from disk).
        Hello from Linux          | PHP resumes in USER MODE and prints
                                   | the text via another (hidden) syscall.
      Use it when: You need direct proof of exactly which line of code
                   triggers a mode switch, and what the kernel returned.
```

3. top - see how much CPU time goes to each mode $ top -b -d 1 -n 2 | grep '^%Cpu' | tail -n 1 %Cpu(s): 12.0 us, 4.0 sy, 0.0 ni, 82.0 id, 2.0 wa, 0.0 hi, 0.0 si, 0.0 st
**Means:** `us` = CPU time running ordinary USER-MODE code (e.g. PHP application logic). `sy` = CPU time spent on KERNEL-MODE work (handling system calls). `wa` = time counted as I/O wait - a separate bucket from `sy`.
Use it when: Checking whether a slow server is busy in application code (high `us`) or spending unusually heavy time inside the kernel (high `sy`), e.g. from excessive syscalls or interrupts.

4. namei - diagnose a real permission problem along the path $ file=/var/www/myapp/storage/app/uploads/example.pdf $ sudo -u www-data -- namei -l "$file" $ sudo -u www-data -- test -r "$file" && echo "Readable by PHP-FPM user"
**Means:** `namei -l` prints the permissions at EVERY level of the path. The worker account needs search (x) permission on every parent directory and read permission on the file itself.
Use it when: PHP-FPM reports "Permission denied" reading an upload - this is the mode boundary in action: PHP asks to open the file in user mode, and Linux enforces access in kernel mode, directory by directory.

Interview one-liner: "On Linux, user mode is everything above the
system call interface - my application, PHP, and its libraries;
kernel mode is everything at or below it - the kernel's filesystem,
memory, scheduler, networking, and drivers. The same CPU runs both; it
just flips privilege at each syscall. I can see this directly: `ps`
shows which account a user-mode process runs as, `strace` shows the
exact syscalls where it enters kernel mode, `top`'s us/sy/wa columns
show how much CPU time went to each side, and `namei -l` shows exactly
which permission check the kernel is enforcing when a request like a
file read fails."
