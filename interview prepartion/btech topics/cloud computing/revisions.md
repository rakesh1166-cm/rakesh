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
