# revision

`R:\rakesh_interview\interview prepartion\btech topics\operating systems\operating systems.txt`
1.What is deadlock (simple definition)? What does Peterson's  solution say, and how do its turn and flag variables guarantee   mutual exclusion between two processes?
**FAQ 20.1** -- On a real Ubuntu/Laravel server, where exactly do user  mode and kernel mode sit, and how do I observe the  switch with DevOps commands (ps, strace, top, namei)?

**FAQ 13.1** -- To prevent deadlock, must we break all 4 conditions, or  is breaking just one condition enough?

**FAQ 13.2** -- What is deadlock (simple definition)? What does   Peterson's solution say, and how do its turn and flag  variables guarantee mutual exclusion between two  processes? How does this map to a developer's real  pessimistic-locking code?

2.How does a DevOps engineer configure and troubleshoot swap, virtual memory, software RAID, and file allocation on Ubuntu? List 20 useful Linux commands.  For each command, show sample output, explain what it means,  and describe when to use it.
3.Explain paging, virtual memory, page faults, and thrashing. What happens from the moment a program accesses a page that is absent from RAM?
**FAQ 15.1** -- While coding, how does our program affect paging and virtual memory?

**FAQ 15.2** -- In what scenarios do we need virtual memory?

**FAQ 15.3** -- When does thrashing happen? Connect with real life and with programming / coding cases.

**FAQ 15.4** -- In virtual memory, how does the OS decide which program (data) is not needed and should be moved to disk? For example, on a server running many products/services, how does it decide what to transfer?

**FAQ 15.5** -- What is paging? Walk through, step by step, how the OS handles a page fault from the moment a program accesses a missing page - now seen as a DevOps engineer watching it happen on a real production server (PHP-FPM / Laravel), with the commands used to diagnose it and how swap is actually set up.

**FAQ 15.6** -- Explain memory allocation strategies - first fit, best fit, and worst fit - and how each relates to internal and external fragmentation. How do you check which one Ubuntu / a Laravel server actually uses, and what do you control as DevOps?

5.Explain RAID levels (RAID 0, 1, 5, 10) and what problem each one  solves
6.Explain file allocation methods - contiguous, linked, and indexed  allocation
- **Q12.** Explain processes and threads. Draw a process-state diagram showing ready, running, and waiting states, with the events that cause each transition.
  - **FAQ       How** -- do you check what process is running using its PID on a normal laptop? How do you check PIDs inside a container and inside a VM? Who actually assigns the PID
  - **FAQ 12.1** -- From a developer's perspective, in what scenarios do we use processes and in what scenarios do we use threads while coding?
  - **FAQ 12.2** -- What are the considerations and precautions while handling processes and threads?
  - **FAQ 12.3** -- While coding, how do process state transitions actually happen?
  - **FAQ 12.4** -- How do training an ML model and image processing keep the CPU busy all the time? (Why are they CPU-bound?)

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

- **Q17.** Explain RAID levels (RAID 0, 1, 5, 10) and what problem each one solves.

- **Q18.** Explain file allocation methods - contiguous, linked, and indexed allocation.

- **Q19.** How does a DevOps engineer configure and troubleshoot swap, virtual memory, software RAID, and file allocation on Ubuntu? List 20 useful Linux commands - for each, show sample output, explain what it means, and say when to use it.

- **Q20.** Explain user mode and kernel mode. What is the use of having two modes? Give a real-time application example of a mode switch.

====  =====================================================================================================================
1.Explain processes and threads. Draw a process-state diagram showing  ready, running, and waiting states, with the events that cause each  transition.
**FAQ 12.6** -- PRACTICAL ASSIGNMENT - Open an app, find its PID and  thread count, watch its CPU, memory, and network  usage, then end it and see what changes.

Open Task Manager and check PIDs
Show the thread count
Understand why Chrome has multiple PIDs
Understand how multiple threads work
Understand what threads share
How Does Each Thread Keep Its Own Local Variables, Stack, and CPU Registers?
HolidayLandmark processes and PIDs
File uploads and email notifications
Slow queries and heavy calculations
Threads and shared memory
Running and Idle states
1. Processes and PIDs
Q1 In computer organization, what are the stack, CPU registers, and the program counter? Where is each located, and what role does it play during program execution?
- **Q2.** Why does Google Chrome have multiple PIDs?

- **Q3.** Does a PID change when a process becomes idle?

- **Q4.** What is the difference between PID and PPID?

- **Q5.** Can a PHP-FPM worker be busy even when its CPU usage is low?

2. Threads

- **Q5.** If Chrome process PID 4200 shows 23 threads in Task Manager, what does that mean?

- **Q6.** What do threads inside the same process share, and what does each thread have of its own?

- **Q7.** Can two threads execute at the same time on one CPU core?

- **Q8.** Does a slow HolidayLandmark request block every other request?

3. Containers and PIDs

- **Q9.** Does a Docker container have a PID?

- **Q10.** Why can two containers on the same Linux host both show PID 1?

- **Q11.** What happens when PID 1 exits inside a container?

- **Q12.** Can one container run multiple processes and threads?

- **Q13.** What is the relationship between a Container ID and the host PID of its main process?

- **Q14.** How can you explain the difference between a Container ID and a PID using a restaurant kitchen example?

15.How are process IDs (PIDs) assigned in an AWS virtual machine and its Docker containers?
How does this compare with how Windows assigns PIDs and displays them in Task Manager?
16.What is the difference between a host PID and a namespace-local PID, and why can the same process have both?
4. Practical Docker Questions

- **Q15.** How do you find a running container's ID and name?

- **Q16.** How do you find the host PID of a container's main process?

- **Q17.** How do you check which process is PID 1 inside a container?

- **Q18.** How do you verify that host PID 28740 and container PID 1 identify the same running process?

- **Q19.** How do you check the thread count of a process on the Ubuntu host?

OS Defination=what is-what manages,Example
Practical assignment
Open an app, find its PID and thread count, watch its CPU, memory, and network usage, then end it and see what changes.
Program===defination,examples
Process=defination,examples
Process states
Process-state diagram:
Transitions and the events that cause them:
Real-life analogy: patients in a clinic

2.From a developer's perspective, in what scenarios do we use processes and in what scenarios do we use threads while coding?
Two kinds of work (decides the choice)==each one defination with example
cpu bound work =defination and example
input and output bound work==defination and example
When to use THREADS ==define,simple,example
When to use PROCESSES
Developer scenarios for threads:==downloading file and calling api
python example
I/O bound== sleep
Cpu bound==for loop

**FAQ 12.1** -- From a developer's perspective, in what scenarios do we  use processes and in what scenarios do we use threads .while coding?

**FAQ 12.2** -- What are the considerations and precautions while   handling processes and threads?

**FAQ 12.3** -- While coding, how do process state transitions actually  happen?

**FAQ 12.4** -- How do training an ML model and image processing keep  the CPU busy all the time? (Why are they CPU-bound?)

**FAQ 12.5** -- How do you check what process is running using its PID  on a normal laptop? How do you check PIDs inside a container and inside a VM? Who actually assigns the  PID?

**FAQ 12.6** -- PRACTICAL ASSIGNMENT - Open an app, find its PID and  thread count, inspect individual threads (TIDs) with  Process Explorer, watch its CPU, memory, and network   usage, then end it and see what changes.
