# revisions

- **Q1.** What is cloud computing? Explain its essential characteristics (as per NIST) with real-life examples.

- **Q2.** Explain the three cloud service models - IaaS, PaaS, and SaaS - with examples. Who manages what in each model?

- **Q3.** Explain the cloud deployment models - public, private, hybrid, and community cloud - with when to use each.

- **Q4.** Explain virtualization and hypervisors (Type 1 vs Type 2). How does a virtual machine differ from a container?

Q5 How do AWS and the operating system (OS) share responsibility for managing physical hardware, CPU, memory, and storage on an EC2 instance?
- **Q6.** Compare Docker and Kubernetes. What problem does each one solve?

- **Q7.** How can a DevOps engineer configure and manage memory and storage on an Ubuntu AWS EC2 instance without logging in over SSH? Use a Laravel server as the example. Explain what you configure in the AWS Console, what you configure inside Ubuntu through AWS Systems Manager, and what Linux manages automatically.

Cover these areas:
1. EC2 and EBS — How do you choose an EC2 instance type for CPU and RAM, then create and attach an EBS volume with suitable capacity, IOPS, and throughput?
2. Filesystems and mounting — How do you identify the correct EBS device, format a new empty volume as ext4, mount it at /srv/data, and configure /etc/fstab so it mounts after reboot? How do you verify that Laravel uploads are going to the mounted volume?
3. Swap and virtual memory — How do you check memory pressure, create and enable a swap file, set swappiness, and verify that the settings persist after reboot?
4. Software RAID — How do you create RAID 0, 1, 5, or 10 from multiple EBS volumes using mdadm? What problem does each level solve, when is a single EBS volume sufficient, and how do you check array health and rebuild progress?
5. Memory and file allocation — Can DevOps select first fit, best fit, or worst fit on EC2? How do you inspect memory fragmentation and see how a filesystem places a file’s blocks? Explain how contiguous, linked, and indexed allocation relate to the choice of filesystem.
6. Automation — How do you apply these settings to an existing server using AWS Systems Manager Run Command, and how do you automate them on new servers using EC2 user data?
For each practical step, show where to click, the Linux command, sample output, and how to verify the result. Identify commands that can overwrite data and explain how to confirm the correct volume before running them.

Q1-FAQ-Compare the 5 NIST characteristics - on-demand self-service, broad network access, resource pooling, rapid elasticity, and measured service - with a simple example for each  What are virtual machines and virtualization, and how are  they related?
Q4-FAQ What are virtual machines and virtualization, and how are they related?
Q4-FAQ How does a VM differ from a container - with a simple  real-life analogy, and how do you define a container  technically?
Q4-FAQ In simple words, what exactly does the hypervisor GIVE to a   VM (CPU, memory, storage)? How are virtualization and the   hypervisor related? And what are the actual steps to  create a VM on AWS using it?
Q4-FAQ How do Docker and Kubernetes BOTH fit under the   "containerization" concept? Define containerization in  simple terms, and explain it using the class/object  analogy.

`R:\rakesh_interview\interview prepartion\btech topics\cloud computing\Virtualization and containers\questions.txt`
- **Q1.** In simple terms, what is the difference between a VM, a container, a  PID, and a port? Explain with one real-life building/flat/room/door  analogy, and tie it to a real application.
  - **FAQ 1.1** -- In one container, how many ports or PIDs can there   actually be - just one of each, or more?
  - **FAQ 1.2** -- Why is PID 1 often "supervisord", and what does  Supervisor actually DO once it IS PID 1?

---

## Detailed revision notes

### Q1. What is cloud computing? Explain its essential characteristics (as per NIST) with real-life examples.

**Definition:** Delivering computing resources (servers, storage, databases, networking, software) over the internet, on demand, instead of buying and running your own hardware (AWS, data center).

**NIST's 5 essential characteristics:**

- **On-demand self-service** — get service in minutes, no human call needed
- **Broad network access** — available over the internet
- **Resource pooling** — provider's hardware is shared across many customers (multi-tenancy) using virtualization
- **Rapid elasticity** — can be scaled up or down quickly
- **Measured service** — usage is metered and billed, electricity-meter style ("pay only for what you use")

### Q2. Explain the three cloud service models - IaaS, PaaS, and SaaS - with examples. Who manages what in each model?

- **IaaS** (renting an empty flat — bring your own furniture) — AWS EC2, Azure VMs, Google Compute Engine. Provider gives raw virtual machines, storage, and networking; you install and manage the OS, runtime, and application.
- **PaaS** (renting a furnished flat — bring your own clothes) — Heroku, AWS Elastic Beanstalk, Google App Engine, Azure App Service. Provider installs and manages the OS and runtime; you only bring your application code.
- **SaaS** (staying in a hotel room — everything is ready) — Gmail, Google Docs. Provider manages everything, including the application.

Steps: AWS EC2 / Azure VMs — how to choose the OS. AWS Elastic Beanstalk — how to choose and manage the OS.

**FAQ — who manages what (application, data, runtime, OS, middleware, virtualization, server, storage, networking):**

- AWS EC2 gives you the OS, but you manage and update patches
- How do AWS Elastic Beanstalk and Azure App Service give and manage the OS, step by step?
- Steps to create an EC2 server for HolidayLandmark: AWS Console → pick a Region → EC2 → Instances → Launch instances
- EC2 vs Elastic Beanstalk — both "give" an OS; the difference is who maintains it afterward: EC2 gives the OS only, Elastic Beanstalk gives and manages the OS too

**FAQ:**

- Does Gmail run on its own data centers the way AWS does? — Yes
- When using Amazon EC2 (IaaS), who is responsible for installing, configuring, and updating PHP on the server? — User
- When using AWS Elastic Beanstalk (PaaS), who is responsible for installing, configuring, and updating PHP? — Cloud provider

**Must see:** one-line objective FAQs on who manages the OS/PHP in EC2 vs Elastic Beanstalk vs Azure App Service.

### Q3. Explain the cloud deployment models - public, private, hybrid, and community cloud - with when to use each.

**Tabular — deployment model / when to use / example:**

| Deployment model | When to use | Example |
|---|---|---|
| Public cloud | Rent resources | HolidayLandmark |
| Private cloud | Reserved for exclusive use | Hospitals |
| Hybrid cloud | Share workload/data | Run public booking app |
| Community cloud | Shared, common requirements | Universities sharing a cloud |

- **Public cloud** — shared across many organizations over the public internet, e.g. Cotocus's products.
- **Private cloud** — infrastructure dedicated to a single organization, e.g. a bank keeping core-banking systems.
- **Hybrid cloud** — a mix of private (or on-prem) and public cloud, connected so workloads can move between them, e.g. a hospital.
- **Community cloud** — shared by organizations with common requirements (compliance, industry), e.g. several government departments sharing a common e-governance cloud.

**Comparison table for deployment models:** cost, control, scalability, typical users.

**FAQ:**

- Which deployment model has less/more control? — Less control: public; more control: private
- Which deployment model costs less/more? — Less cost: public; more cost: private

**Where to assign IP addresses in AWS EC2 — quick steps:**

- A. Public IPv4 for a web server
- B. Private IPv4 for an internal server
- C. Fixed public IPv4 for an existing EC2 instance

Reference: [Launch an Amazon EC2 instance step by step](https://medium.com/@achuthancareers/launch-an-amazon-ec2-instance-step-by-step-screenshots-b1ce4a7705f2)

See also: AWS EC2 IP Addresses — 10 Practical MCQs.

### Q4. Explain virtualization and hypervisors (Type 1 vs Type 2). How does a virtual machine differ from a container?

- **Virtualization** — the process of using/creating software to create virtual machines (VMs) that run on a physical computer, each with its own OS, sharing the computer's hardware resources.
- **Hypervisor** — the software layer that creates and runs VMs, allocating physical resources such as CPU, RAM, storage, and networking to them.

See diagram: virtualization (hypervisor) sits as the interface between the physical hardware and the VMs.

**FAQ:** How many VMs can a single hypervisor create? — Multiple.

**VM vs container:**

| | What it virtualizes | Analogy |
|---|---|---|
| VM | Hardware | A separate house with its own kitchen and plumbing |
| Container | OS | A separate apartment sharing the building's plumbing (kernel) but with its own furniture |

**Comparison table:** what is virtualized, size, boot time, isolation, typical use, density.

**What are virtual machines and virtualization, and how are they related?**

- **Virtualization** — the technology that creates VMs.
- **VM** — a software-defined computer running on a physical server, with virtual CPUs, memory, storage, and a network interface.

**Flat analogy:**

- Physical server = the apartment building
- Virtualization = how the building is divided into separate flats
- VM = one flat you rent

**What does the hypervisor GIVE to a VM (CPU, memory, storage)?**
You → EC2 → hypervisor → the 4 resources.

FAQ C.14 — Assignment: run three microservices in Docker from scratch.

### Q5. What is the difference between a container and containerization?

- **Container** — a lightweight software package that bundles an application's code along with everything it needs to run: libraries, dependencies, runtimes, and configuration files. It is an instance of a container image (e.g. a "Bookings" container runs the PHP booking service).
- **Containerization** — the process/technology of packaging an application along with its code, libraries, and dependencies into a single image, so it can be run as a container, using a Dockerfile (e.g. writing a Dockerfile and building an image for the Bookings service).

**FAQ:**

- Can a single image run multiple containers? — Yes
- Do you need a Docker image to create and run a new container? What if the image isn't available locally?
- To create and start a Docker container, do you need an image or a Dockerfile?

**Remember:**

- Dockerfile → build → image → run → container
- Image = class; container = a running instance of an image (an object). The same way we can create multiple objects from one class, a single image can run multiple containers.

Assignment: build a Docker image and identify what goes inside it (a HolidayLandmark Trips API, with the Dockerfile commented to show where the code, runtime, libraries, dependencies, and configuration come from).

### Q6. What is the difference between containerization and container orchestration?

- **Containerization** — packaging an app and its dependencies into an image using a Dockerfile (e.g. use a Dockerfile to build separate images for Trips, Bookings, and Payments).
- **Orchestration** — automating how containers are deployed, scaled, and kept running (e.g. use Kubernetes to run three copies of Bookings and replace a failed copy automatically).

### Q7. Compare Docker and Kubernetes. What problem does each one solve?

- **Docker** — a tool/platform to package an application with all its dependencies into a portable image. Key pieces: Dockerfile (recipe to build an image) → Image (built, read-only template) → Container (a running instance of an image).
- **Kubernetes** — a tool/platform that automatically deploys, scales, heals, and manages many containers across a cluster of machines.

**Problem Docker alone does not solve:** keeping containers running across many servers, recovering from crashes, handling updates without downtime.

**How Kubernetes solves it:** restarts crashed containers, runs multiple containers across many servers, performs zero-downtime updates, and its scheduler places pods on suitable nodes.

**The three layers — concept, tool, orchestrator:**
Containerization is the TECHNIQUE. Docker is a TOOL. Kubernetes is an ORCHESTRATOR.

Simple version: Containerization = the idea. Docker = how you build and run one container. Kubernetes = how you manage many containers across many servers.

### Q8. Explain horizontal vs vertical scaling, and elasticity vs scalability.

- **Vertical scaling (scale up)** — adding more power (CPU, RAM) to the same existing machine (a bigger machine), e.g. upgrading a database server from 8 GB to 64 GB RAM.
- **Horizontal scaling (scale out)** — adding more machines/instances and distributing load across them.

**Comparison:** how it's done, limits, downtime, cost pattern, cloud fit.

**Scalability vs elasticity:**

- **Scalability** — the system's ability to handle growing load by adding resources (whether the system *can* grow).
- **Elasticity** — resources are added or removed *quickly and automatically* to match demand (the system grows and shrinks automatically and quickly).

### Q9. Explain load balancing - what it does, common algorithms, and where it sits in a cloud architecture.

- Distributes incoming traffic across multiple backend servers.
- **Advantage:** ensures consistent and optimal resource utilization.
- **Algorithms:** round robin, least connections, etc.

A load balancer spreads traffic across healthy backend instances using an algorithm like round robin or least connections.

Reference: [Setting up an Application Load Balancer with AWS EC2](https://medium.com/@sayalishewale12/setting-up-an-application-load-balancer-with-aws-ec2-39f7a74d89a)

---

**Remember:** OS manages what happens inside the flat. CN (computer networking) explains how traffic gets to and from the flat.
