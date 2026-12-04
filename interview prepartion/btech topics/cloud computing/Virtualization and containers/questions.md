# TOPIC: VIRTUALIZATION AND CONTAINERS - FREQUENTLY ASKED INTERVIEW QUESTIONS

How each answer is written: Definition -> 1 to 3 simple lines (the line you can say directly in interview) Example    -> a real-life example that connects to the definition Then a table / diagram / command output wherever the question needs it.

## INDEX - ALL QUESTIONS AND FOLLOW-UP FAQs

- **Q1.** In simple terms, what is the difference between a VM, a container, a PID, and a port? Explain with one real-life building/flat/room/door analogy, and tie it to a real application.
  - **FAQ 1.1** -- In one container, how many ports or PIDs can there actually be - just one of each, or more?
  - **FAQ 1.2** -- Why is PID 1 often "supervisord", and what does Supervisor actually DO once it IS PID 1?

- **Q2.** What is PID 1 inside a container? Explain why Supervisor sometimes becomes PID 1, and why it does not have to be.
  - **FAQ 2.1** -- Why does it matter who PID 1 is? What goes wrong if you get it wrong?
  - **FAQ 2.2** -- Supervisor vs a tiny init (tini/dumb-init) - which should PID 1 actually be?
  - **FAQ 2.3** -- How do you actually SEE PID 1 and the process tree inside a running container?

- **Q3.** How do you check whether one physical server is hosting 2 or more virtual machines? What command do you use, per hypervisor?
  - **FAQ 3.1** -- From INSIDE a VM, with no access to the hypervisor host, how can you tell you're even running on a VM, and roughly how many "neighbour" VMs might be sharing that physical server?
  - **FAQ 3.2** -- What's the practical difference between "shut off" and "running" VMs when you're counting how many VMs a server hosts - does a shut-off VM still use resources?
  - **FAQ 3.3** -- Can a single physical server run MORE than one hypervisor type at once - e.g. KVM AND Hyper-V together

- or mixed VM + container workloads?

### Q1. In simple terms, what is the difference between a VM, a container, a PID, and a port? Explain with one real-life building/flat/room/door analogy, and tie it to a real application.

#### The four terms, one at a time (simple definitions)

VM (Virtual Machine)
**Definition:** A full virtual computer with its OWN operating system, created by a hypervisor out of a slice of a physical server's hardware.
**Example:** One Ubuntu EC2 instance - it boots its own kernel and behaves like a separate physical computer.

Container
**Definition:** An isolated environment for ONE application, which SHARES the host's OS kernel instead of carrying its own.
**Example:** A Laravel app packaged as a Docker image and run as a container on that same Ubuntu VM.

PID (Process ID)
**Definition:** A number the OS kernel gives to each running process, so it can track, schedule, and manage it.
**Example:** When PHP-FPM starts inside a container, the kernel hands it a PID - e.g. PID 10 - inside that container's own PID namespace (see Q2's PID 1 explanation below).

Port
**Definition:** A numbered "door" a running process listens on, so network traffic headed for one specific application knows exactly where to go, on a machine that can run many applications at once.
**Example:** Apache/PHP-FPM listening on port 80 inside the container - traffic for the website knocks on door 80, not any other door.

#### One real-life analogy that ties all four together - building, flat, room, door

Building   = the PHYSICAL SERVER - one piece of real hardware (CPU, RAM, disk, network card).
Flat       = a VM - a separate, self-contained home inside the building, with its OWN kitchen and plumbing (its own OS/kernel). A hypervisor is the landlord who divides the building into flats and keeps every flat isolated from the others.
Room       = a container - a room INSIDE one flat. Every room in that flat shares the SAME kitchen and plumbing (the flat's one kernel), but each room holds a different activity.
Resident   = a PID - the actual "person" doing work inside a room. Every resident gets a resident number so the building's office (the kernel) knows who is who and can check on them. The FIRST resident to move into a room is "resident 1" of that room (this is exactly Q2's PID 1).
Numbered   = a port - visitors knocking for a SPECIFIC resident must
door         use THAT resident's numbered door; knocking on the wrong door reaches nobody. "Deliver to door 80" is how a visitor (a network request) finds the web app's room specifically, instead of wandering the whole flat.

Table version of the same analogy:
```text
   Real-world idea         | Computing term   | What it actually is
   --------------------------+--------------------+----------------------------------
   The whole building       | Physical server    | Real CPU, RAM, disk, network card
   One self-contained flat  | Virtual Machine     | Own OS/kernel, created by a hypervisor
   One room inside a flat   | Container           | Isolated app, shares the flat's kernel
   A resident in a room     | Process (PID)       | A running program, tracked by the OS
   A numbered door          | Port                | Where network traffic for that app arrives
```

#### Putting it together with one real application - a Laravel website

1. AWS's hypervisor gives you one FLAT - an Ubuntu EC2 VM, with its own kernel, CPU, memory, and storage (see the cloud-computing file's Q4/FAQ C.8 for exactly how a hypervisor hands these out).
2. Inside that flat, Docker creates one ROOM - a container - for your Laravel app, and another room for Redis; both share the flat's Ubuntu kernel but stay isolated from each other.
3. Inside the Laravel room, PHP-FPM starts as a RESIDENT - it gets a PID (say PID 10) in that container's own process list, so the kernel can track, schedule, and if needed stop it.
4. PHP-FPM listens on a numbered DOOR - port 9000 (or Apache/Nginx on port 80) - so incoming website requests know exactly which door to knock on to reach Laravel, instead of reaching Redis's door, or no door at all.

```text
   Quick comparison table:
   Term       | Isolates / identifies WHAT         | Given by
   ------------+---------------------------------------+---------------------------------
   VM         | A whole virtual computer              | The hypervisor
   Container  | One application's environment         | The container runtime (Docker),
              |                                        | using the host kernel's features
   PID        | One running process                   | The OS kernel
   Port       | One network "address" for an app      | The application itself (it binds/
              | on that machine                       | listens on the port it chooses)
```

Interview one-liner: "A VM is a separate flat with its own kernel, a
container is a room inside that flat sharing the same kernel, a PID is
the resident number the kernel gives to one running process inside a
room, and a port is the numbered door that lets network traffic find
that one application specifically - so a Laravel container can run as
PID 10 inside its room, listening on port 80, inside a VM that AWS's
hypervisor carved out of the physical building."

##### Q1 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 1.1** -- In one container, how many ports or PIDs can there actually be - just one of each, or more?

#### Short answer - both can be more than one

**Definition:** A container is NOT limited to one PID or one port. A container can run several processes (several PIDs), and those processes together can listen on several ports - "one app, one container" is a common BEST PRACTICE, not a hard rule the kernel or Docker enforces.

```text
   Resource | Can a container have more than one? | What actually limits it
   ---------+----------------------------------------+------------------------------
   PID      | Yes - many processes can run inside     | The container's own PID
            | one container (e.g. a web process and   | namespace, the kernel's
            | a worker process together)              | pid_max, and Docker's
            |                                          | --pids-limit, if you set one
   Port     | Yes - a container can listen on many    | The normal TCP/UDP port range
            | ports at once (e.g. app traffic on one  | (0-65535); only ONE process
            | port, metrics on another)                | inside that container can
            |                                          | bind to a given port at a time
```

**Example:** one "room" (container) with Supervisor as PID 1, running a
Laravel web process AND a metrics exporter together:

Container start
└── PID 1  -> supervisord ├── PID 10 -> php-fpm          (listens on port 9000) └── PID 20 -> metrics-exporter (listens on port 9100)

To make a port actually reachable from OUTSIDE the container, it also
needs to be published with `-p hostPort:containerPort` (Docker) or
declared in the Pod/Service spec (Kubernetes) - just listening inside
the container is not enough on its own.

Interview one-liner: "Neither PIDs nor ports are capped at one per
container - a container can run several processes, each with its own
PID, and those processes can together listen on several ports. 'One
process per container' is a design practice for clean scaling and
failure isolation, not a technical limit."

**FAQ 1.2** -- Why is PID 1 often "supervisord", and what does Supervisor actually DO once it IS PID 1?

#### Why Supervisor ends up as PID 1

**Definition:** Supervisor becomes PID 1 only because the container's CMD/ENTRYPOINT starts it FIRST - e.g. `CMD ["supervisord", "-n"]`. It is a deliberate choice for containers that need to run several processes together, not something the kernel or Docker forces on every container (the full walkthrough of this is in Q2 above).

#### What Supervisor actually does, once it is PID 1

**Definition:** Supervisor reads a config file listing the CHILD programs to run, then does four jobs continuously:
1. Starts each configured child process.
2. Monitors whether each child is still alive.
3. Restarts any child that crashes, if `autorestart=true` for it.
4. Because it happens to be PID 1, it ALSO takes on the kernel's two PID-1 duties: forwarding signals like SIGTERM to its children on shutdown, and reaping any orphaned/zombie child process (see FAQ 2.1 for why PID 1 specifically has these two extra duties).

Example supervisord.conf for the Laravel container above:

[program:laravel]
command=php-fpm
autostart=true
autorestart=true

[program:worker]
command=php artisan queue:work
autostart=true
autorestart=true

With this config, if `php artisan queue:work` crashes, Supervisor (PID
1) notices it died, and restarts it as a NEW PID - the container itself
keeps running the whole time; only the one crashed child is replaced.

Interview one-liner: "Supervisor is PID 1 only when the container's
start command launches it first. Once it is PID 1, it reads a config
of child processes, starts them, watches them, restarts any that
crash, and - because PID 1 carries extra kernel responsibilities -
also forwards shutdown signals and reaps zombie processes on behalf of
everything it started."

### Q2. What is PID 1 inside a container? Explain why Supervisor sometimes becomes PID 1, and why it does not have to be.

#### PID 1 (inside a container)

**Definition:** In every container, the FIRST process that starts gets process ID 1. It acts like the container's own init process - it can start other processes, it receives the container's shutdown signals (e.g. SIGTERM on `docker stop`), and it becomes responsible for any orphaned child processes left behind.
**Example:** A container is like a brand-new room with nobody in it; whoever walks in FIRST gets the badge "resident 1" and is now in charge of that room, whether they wanted the job or not.

How it happens:

```text
     Container starts
          |
          v
     First command becomes PID 1
          |
          v
     PID 1 can start other processes
```

#### Why Supervisor becomes PID 1 (only when you tell it to)

**Definition:** PID 1 is NOT automatically Supervisor. It becomes PID 1 only when your Dockerfile's CMD/ENTRYPOINT starts Supervisor first. PID 1 is always whatever the FIRST process is - Supervisor just happens to be a common choice when a container needs to run several processes.

# Dockerfile
CMD ["supervisord", "-n"]

Container start
└── PID 1  -> supervisord ├── PID 10 -> HolidayLandmark web app └── PID 20 -> background worker

Supervisor is PID 1 here only because it is the first program Docker
runs - not because every container must use it.

#### If there is no Supervisor

**Definition:** If the Dockerfile starts the application directly, THAT application becomes PID 1 - there is no separate init process at all.

# Dockerfile
CMD ["python", "app.py"]

Container start
└── PID 1 -> python app.py

Here HolidayLandmark's own app.py process IS PID 1. No Supervisor is
involved.

#### Real-life analogy

```text
   Setup                              | Room analogy
   -------------------------------------+----------------------------------
   One product/process only            | One person works in the room -
                                        | that person is "resident 1"
   Multiple products, with Supervisor  | A room manager enters first and
                                        | assigns work to others
   Supervisor is PID 1                 | The room manager is resident ID 1
   Web app is PID 10                   | The web app is another resident/
                                        | worker the manager brought in
```

#### Why use Supervisor at all

**Definition:** Supervisor is a process-control system for Unix-like systems - it starts, monitors, restarts, and stops multiple CHILD processes. It is useful whenever one container must run more than one process at once.
**Example:** One container running all three together: HolidayLandmark website, a background worker, a log processor - Supervisor keeps all three alive and restarts any one of them if it crashes.

#### Important point - PID 1 depends entirely on the start command

```text
   Docker start command                        | PID 1 becomes
   ----------------------------------------------+----------------------------
   CMD ["python", "app.py"]                      | The Python/app process
   CMD ["nginx", "-g", "daemon off;"]             | Nginx
   CMD ["supervisord", "-n"]                      | Supervisor
   CMD ["sh", "-c", "app1 & app2"]                | The shell (`sh`) itself
```

The first process in a new PID namespace always receives PID 1 and
acts as that namespace's init process - this is a Linux kernel rule,
not something Docker invents.

Practical rule to say in an interview: "PID 1 is whatever process
Docker starts first. If that first process happens to be Supervisor,
Supervisor is PID 1 - but nothing forces a container to use Supervisor
at all."

##### Q2 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 2.1** -- Why does it matter who PID 1 is? What goes wrong if you get it wrong?

#### Why PID 1 is a special process, not just "the first one"

**Definition:** The Linux kernel treats PID 1 differently from every other process. Two behaviours only PID 1 has:
1. **Signal handling:** PID 1 does NOT get the kernel's default signal behaviour. If your app would normally stop on SIGTERM, but it is running as PID 1 and never explicitly handles SIGTERM, the signal can simply be ignored - `docker stop` then waits out its timeout and has to SIGKILL the container instead of a clean shutdown.
2. **Zombie reaping:** when any process's parent dies or never calls wait() on it, the orphaned/zombie process is "re-parented" to PID 1. PID 1 is expected to reap it (call wait() so the kernel can free its entry). If PID 1 does not do this, zombie processes pile up inside the container.
**Example:** `CMD ["python", "app.py"]` where app.py has no SIGTERM handler - `docker stop myapp` sends SIGTERM, Python (as PID 1) ignores it, Docker waits ~10s, then force-kills the container. Logs often show the app was mid-request when it died.

```text
   What fixes this in practice:
   Approach                               | How it helps
   -----------------------------------------+---------------------------------
   Use `exec` form, not shell form, for CMD  | Avoids wrapping your app in an
   (`CMD ["python","app.py"]` not            | extra shell process that
   `CMD python app.py`)                      | becomes PID 1 instead of your app
   Add a tiny init process (tini, dumb-init) | A minimal init designed only to
   as PID 1, your app runs as its child      | forward signals correctly and
                                              | reap zombies - CMD becomes
                                              | `["tini", "--", "python", "app.py"]`
   Use Supervisor as PID 1                   | Supervisor already handles
                                              | signal forwarding and process
                                              | monitoring for multiple children
   Handle SIGTERM in your own app            | Works, but you must remember to
                                              | do it in every language/app you
                                              | containerize
```

Interview one-liner: "PID 1 matters because the kernel gives it two
special jobs - it doesn't get default signal handling, and it's
responsible for reaping orphaned/zombie processes. If your app is PID
1 and ignores SIGTERM, `docker stop` ends up force-killing it instead
of shutting down cleanly - which is why people run a tiny init like
tini, or Supervisor, as PID 1 instead of the app itself."

**FAQ 2.2** -- Supervisor vs a tiny init (tini/dumb-init) - which should PID 1 actually be?

#### The real choice

**Definition:** Both solve the "something sane needs to be PID 1" problem, but at different scopes. A tiny init (tini, dumb-init) ONLY forwards signals correctly and reaps zombies - it does nothing else. Supervisor does that AND actively manages multiple named processes (start order, auto-restart on crash, logs per process).
**Simple:** tini/dumb-init = a thin, silent PID 1 for ONE main process. Supervisor = a PID 1 that is also a small process manager for SEVERAL processes.

```text
   Scenario                                  | Better PID 1 choice
   ---------------------------------------------+-----------------------------
   One container, one main process (most        | tini / dumb-init - minimal,
   "one app per container" best-practice setups)| just fixes signals/zombies
   One container, several cooperating processes | Supervisor - you WANT one
   (web app + worker + log shipper together)    | thing managing/restarting
                                                 | all of them
   One container, several processes, but you    | A tiny init as PID 1,
   want Kubernetes/Docker to restart the WHOLE  | running a single foreground
   container on any crash (not restart one      | process - let the orchestrator
   process quietly and hide the failure)        | restart the container, don't
                                                 | mask failures inside it
```

**Important nuance:** if Supervisor silently restarts a crashing worker
forever, `docker ps` / Kubernetes still shows the container as
healthy - the crash is hidden from your orchestration layer's health
checks. This is the main argument for "one process per container" with
a tiny init, over "many processes under Supervisor," in a Kubernetes
world.

Interview one-liner: "If a container truly needs several processes
together, Supervisor as PID 1 is fine and gives you restart/monitoring
for free. If it's really one main process, I prefer a minimal init
like tini as PID 1 so signals and zombie reaping are handled, without
hiding crashes from Docker/Kubernetes health checks."

**FAQ 2.3** -- How do you actually SEE PID 1 and the process tree inside a running container?

#### Commands to check it

```text
   Command                                   | What it shows
   ---------------------------------------------+-----------------------------
   docker exec -it <container> ps -ef            | Full process list inside
                                                  | the container, including PID
   docker top <container>                        | Process list from the HOST's
                                                  | view, without exec-ing in
   docker inspect --format '{{.State.Pid}}'      | The container's PID 1, as
   <container>                                   | seen from the HOST's PID
                                                  | namespace (a different
                                                  | number than inside)
   cat /proc/1/status   (run inside the          | Confirms the process's own
   container)                                    | name and that its Pid is 1
   docker exec -it <container> ps -ef --forest   | Same list, drawn as a tree
   (if `--forest` is supported) or pstree -p 1   | so you can see what PID 1
                                                  | actually spawned
```

Example output (Supervisor as PID 1):

$ docker exec -it myapp ps -ef
UID   PID  PPID  CMD
root    1     0  supervisord -n
root   10     1  python app.py
root   20     1  python worker.py

**Reading it:** PPID (parent PID) of both app.py and worker.py is 1 -
confirming Supervisor (PID 1) is their direct parent, exactly matching
the process tree described in Q2.

Interview one-liner: "`docker exec ... ps -ef` or `docker top` shows
me the container's own process tree, and PPID=1 on every other process
confirms what's actually running as PID 1 and managing them."

### Q3. How do you check whether one physical server is hosting 2 or more virtual machines? What command do you use, per hypervisor?

#### The short answer

**Definition:** There is no single universal command - you run the command for whichever HYPERVISOR that physical server uses. Each hypervisor keeps its own list of registered VMs (running and powered-off), and has its own CLI to query it.
**Simple:** Find out which hypervisor the box runs, then ask THAT hypervisor's tool "list all your VMs."

```text
   Hypervisor / platform        | Command                              | What it shows
   --------------------------------+-----------------------------------------+-------------------------------------
   Linux KVM / libvirt - all       | virsh list --all                        | Every VM, running AND shut off
   Linux KVM / libvirt - running   | virsh list                               | Only currently running VMs
   VMware ESXi - all               | vim-cmd vmsvc/getallvms                  | Every registered VM, with VM IDs
                                   |                                           | and datastore paths
   VMware ESXi - running only      | esxcli vm process list                   | Only VMs currently powered on
   Windows Hyper-V - all           | Get-VM                                   | Every VM on that Hyper-V host
   Windows Hyper-V - running only  | Get-VM | Where-Object {$_.State -eq      | Only VMs in the Running state
                                   | 'Running'}                               |
```

#### Example - Linux KVM

Run this ON the physical host:

$ virsh list --all Id   Name          State
1    vm-web        running
2    vm-db         running
- vm-backup     shut off

This server is hosting THREE VMs total - two running, one shut off.
`virsh list --all` matters because plain `virsh list` only shows
running VMs and would under-count this server to 2.

#### Example - VMware ESXi

SSH into the ESXi host:

$ vim-cmd vmsvc/getallvms
Vmid  Name     File                      Guest OS       Version  Annotation
1     vm-web   [datastore1] vm-web/...   ubuntu64Guest  vmx-19
2     vm-db    [datastore1] vm-db/...    ubuntu64Guest  vmx-19
3     vm-dr    [datastore2] vm-dr/...    windows9Guest  vmx-19

Lists every REGISTERED VM, with its VMID, name, and datastore
location - even ones that are currently powered off. To see only
powered-ON VMs:

$ esxcli vm process list

#### Example - Windows Hyper-V

Open PowerShell AS ADMINISTRATOR on the Windows host:

PS> Get-VM
Name      State    CPUUsage(%) MemoryAssigned(M) Uptime
----      -----    ----------- ----------------- ------
vm-web    Running  5           2048              1.02:30:00
vm-db     Running  12          4096              1.02:30:00
vm-backup Off      0           0                 00:00:00

For only running VMs:

PS> Get-VM | Where-Object {$_.State -eq 'Running'}

Microsoft documents `Get-VM` as the command that retrieves VMs from
one or more Hyper-V hosts - it always lists ALL of them unless you
filter, like the `Where-Object` example above.

#### Quick check when you don't know which hypervisor it is

Try these in order - whichever one WORKS tells you the hypervisor
type, and its output tells you how many VMs are on that server:

virsh list --all              # if this works -> it's Linux KVM/libvirt
vim-cmd vmsvc/getallvms       # if this works -> it's VMware ESXi
Get-VM                        # if this works -> it's Windows Hyper-V

Interview one-liner: "To find out how many VMs one physical server
hosts, I run that server's own hypervisor CLI - `virsh list --all` on
KVM/libvirt, `vim-cmd vmsvc/getallvms` on VMware ESXi, or `Get-VM` on
Hyper-V - always the 'all' / unfiltered form first, since the plain
'running only' versions under-count any VM that's currently powered
off."

##### Q3 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ 3.1** -- From INSIDE a VM, with no access to the hypervisor host, how can you tell you're even running on a VM, and roughly how many "neighbour" VMs might be sharing that physical server?

#### Detecting virtualization from inside the guest

**Definition:** A guest OS cannot directly query the hypervisor's VM list (that information belongs to the host, not the guest) - but it CAN detect that it is virtualized at all, and sometimes which hypervisor is managing it.
Commands (run inside the guest): systemd-detect-virt      # e.g. prints "kvm", "vmware", "microsoft" cat /sys/hypervisor/type # Xen-specific lscpu | grep Hypervisor  # shows "Hypervisor vendor: KVM" etc. dmesg | grep -i hypervisor

**What you CANNOT get this way:** the exact number of sibling VMs on the
same physical host - that is host-side information, deliberately not
exposed to guests for isolation/security reasons (the same isolation
Q4's hypervisor answer in the cloud-computing file describes).

Interview one-liner: "From inside a guest I can confirm I'm
virtualized at all - with systemd-detect-virt or lscpu's hypervisor
line - but I can't see how many other VMs share the physical host;
that's deliberately host-only information, and you'd need the
commands in Q3 run ON the hypervisor host itself."

**FAQ 3.2** -- What's the practical difference between "shut off" and "running" VMs when you're counting how many VMs a server hosts

- does a shut-off VM still use resources?

#### Running vs shut off

**Definition:** A RUNNING VM is actively using CPU cycles and holding its assigned RAM on the host. A SHUT OFF (powered-off) VM still exists as a REGISTERED VM - its virtual disk file and its configuration are still there - but it is not consuming CPU or RAM right now.
Why the distinction matters for "how many VMs does this server host":
- If someone asks "how many VMs does this server run RIGHT NOW" (capacity planning, current load) -> use the "running only" commands (virsh list, esxcli vm process list, Get-VM | Where State -eq Running).
- If someone asks "how many VMs does this server HOST / OWN / contain" (inventory, billing, migration planning) -> use the "--all" / unfiltered commands, since a shut-off VM still occupies disk space on that host's storage and is still "there."
**Example:** `vm-backup` in the KVM example above is shut off - it uses 0% CPU and 0 MB of active RAM right now, but its virtual disk is still sitting on the host's storage, and `virsh list --all` is the only one of the two commands that reports its existence at all.

Interview one-liner: "A shut-off VM still exists on that host - its
disk and config are there, it's just not using CPU/RAM right now.
That's exactly why I always reach for the unfiltered command first
(`virsh list --all`, not `virsh list`) when the question is how many
VMs a server HOSTS, not how many are currently running."

**FAQ 3.3** -- Can a single physical server run MORE than one hypervisor type at once - e.g. KVM AND Hyper-V together - or mixed VM + container workloads?

#### Mixing hypervisors on one box

**Definition:** Running two Type-1 (bare-metal) hypervisors directly on the SAME hardware at the same time is not how any of these products work - a Type-1 hypervisor expects to own the hardware itself. In practice a given physical server runs exactly ONE hypervisor platform (one of KVM, ESXi, Hyper-V, Xen) at a time; if you need a different hypervisor, you reinstall/repurpose that physical box or buy another one.
What IS common instead:
- Nested virtualization : running a Type-2 hypervisor (e.g. VirtualBox) INSIDE a VM that itself runs on a Type-1 hypervisor - mainly used for testing/labs, rarely for production.
- Mixed VM + container workloads on the SAME hypervisor : very common. One ESXi/KVM/Hyper-V host runs several VMs; some of those VMs then run Docker containers inside them (exactly the EC2 -> Ubuntu VM -> Docker containers layering covered in the cloud- computing file's Q4/FAQ C.8).
**Example:** A KVM server hosting `vm-web` and `vm-db` (from the example above) - `vm-web` might itself be running three Docker containers inside it (Laravel, Redis, a worker). `virsh list --all` on the host still only shows 2 VMs; the containers are invisible to `virsh` entirely, because they are the guest OS's concern, not the hypervisor's.

Interview one-liner: "One physical server runs one hypervisor
platform at a time - you don't mix KVM and Hyper-V on the same bare
metal. What you DO commonly see is VMs on that hypervisor each running
their own Docker containers inside them; the hypervisor's own VM-list
command only ever counts the VMs, never the containers running inside
any of them."
