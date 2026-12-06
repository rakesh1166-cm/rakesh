# TOPIC: CLOUD COMPUTING - FREQUENTLY ASKED INTERVIEW QUESTIONS

How each answer is written: Definition -> 1 to 3 simple lines (the line you can say directly in interview) Example    -> a real-life example that connects to the definition Then a table / diagram / code wherever the question needs it.

## INDEX - ALL QUESTIONS AND FOLLOW-UP FAQs

- **Q1.** What is cloud computing? Explain its essential characteristics (as per NIST) with real-life examples.
  - **FAQ C.5** -- Compare the 5 NIST characteristics - on-demand self-service, broad network access, resource pooling, rapid elasticity, and measured service - with a simple example for each.

- **Q2.** Explain the three cloud service models - IaaS, PaaS, and SaaS - with examples. Who manages what in each model?
  - **FAQ C.10** -- Does Gmail have its own data center, like AWS has its own data center?
  - **FAQ C.11** -- How do AWS Elastic Beanstalk and Azure App Service give and manage the OS, step by step?
  - **FAQ C.12** -- What does AWS EC2 give, step by step, and why does that make it IaaS? How does that compare with Elastic Beanstalk?
  - **FAQ C.13** -- One-line objective FAQs on who manages the OS/PHP in EC2 vs Elastic Beanstalk vs Azure App Service (rapid-fire).

- **Q3.** Explain the cloud deployment models - public, private, hybrid, and community cloud - with when to use each.

- **Q4.** Explain virtualization and hypervisors (Type 1 vs Type 2). How does a virtual machine differ from a container?
  - **FAQ C.6** -- What are virtual machines and virtualization, and how are they related?
  - **FAQ C.7** -- How does a VM differ from a container - with a simple real-life analogy, and how do you define a container technically?
  - **FAQ C.8** -- In simple words, what exactly does the hypervisor GIVE to a VM (CPU, memory, storage)? How are virtualization and the hypervisor related? And what are the actual steps to create a VM on AWS using it?
  - **FAQ C.14** -- Assignment: install Docker from scratch, run your first container, then build and run three HolidayLandmark microservices (Trips, Bookings, Payments) as separate containers that talk to each other.
  - **FAQ C.15** -- What is the difference between a container and containerization?
  - **FAQ C.18** -- Assignment: build a Docker image and identify what goes inside it (a HolidayLandmark Trips API, with the Dockerfile commented to show where the code, runtime, libraries, dependencies, and configuration come from).
  - **FAQ C.17** -- Do you need a Docker image to create and run a new container? What if the image isn't available locally? And do you need an image or a Dockerfile to create and start a container?
  - **FAQ C.16** -- What is the difference between containerization and container orchestration?

- **Q5.** Compare Docker and Kubernetes. What problem does each one solve?
  - **FAQ C.9** -- How do Docker and Kubernetes BOTH fit under the "containerization" concept? Define containerization in simple terms, and explain it using the class/object analogy.

- **Q6.** Explain horizontal vs vertical scaling, and elasticity vs scalability.

- **Q7.** Explain load balancing - what it does, common algorithms, and where it sits in a cloud architecture.

- **Q8.** Explain auto-scaling, high availability, and fault tolerance with real-life examples. How do they work together?
  - **FAQ C.2** -- What is the difference between Availability Zones and Regions? Why does this matter for designing a highly available system?

- **Q9.** Explain the CAP theorem. How does it relate to the choice of cloud databases?

- **Q10.** Explain serverless computing / Function as a Service (FaaS). What are its pros, cons, and the "cold start" problem?
  - **FAQ C.1** -- As a developer, when do we actually choose VM vs container vs serverless for deploying something? Give a decision table.

- **Q11.** Explain cloud storage types - object, block, and file storage - with examples.

- **Q12.** Explain a CDN (Content Delivery Network) and how it reduces latency.

- **Q13.** Explain cloud security basics - the shared responsibility model, IAM, and encryption at rest vs in transit.

- **Q14.** Explain multi-tenancy and cloud-native design (12-factor apps, microservices).
  - **FAQ C.3** -- While coding an application for the cloud, what precautions should a developer actually take (so it scales and survives failures)?

- **Q15.** Explain SLA, availability percentages, RTO/RPO, and disaster recovery strategies.

- **Q16.** Explain cloud cost models - CapEx vs OpEx, on-demand vs reserved vs spot instances.

- **Q17.** Explain cloud migration strategies (the "6 R's") and hybrid/multi-cloud.

- **Q18.** Explain basic cloud networking - VPC, subnets, and security groups.

- **Q19.** Explain CI/CD and DevOps in the context of cloud deployments.

- **Q20.** Explain monitoring and observability (logs, metrics, and traces) for cloud systems.
  - **FAQ C.4** -- Compare the major AWS, Azure, and Google Cloud (GCP) services for the same core needs - a quick cross- reference table.

- **Q21.** How can a DevOps engineer configure and manage memory and storage on an Ubuntu AWS EC2 instance without logging in over SSH? Use a Laravel server as the example - what do you configure in the AWS Console, what do you configure inside Ubuntu via Systems Manager, and what does Linux manage automatically?

- **Q22.** How do AWS and the operating system (OS) share responsibility for managing physical hardware, CPU, memory, and storage on an EC2 instance?

### Q1. What is cloud computing? Explain its essential characteristics (as per NIST) with real-life examples.

#### Cloud computing

**Definition:** Delivering computing resources (servers, storage, databases, networking, software) over the internet, on demand, paid for as you use them - instead of buying and running your own hardware.
**Example:** Netflix does not own a data centre in every country; it rents compute and storage from AWS and scales up during a new season's release.

NIST's 5 essential characteristics:
1. **On-demand self-service:** You provision a server yourself in minutes, no human call needed (AWS/Azure console or API).
2. **Broad network access:** Available over the internet from laptop, phone, anywhere.
3. **Resource pooling:** The provider's hardware is shared across many customers (multi-tenancy) using virtualization, while keeping each customer's data isolated.
4. **Rapid elasticity:** Resources can be scaled up or down quickly, almost automatically (an e-commerce site adds servers before a sale and removes them after).
5. **Measured service:** Usage is metered and billed - electricity-meter style ("pay only for what you use").

Interview one-liner: "Cloud computing gives on-demand, self-service access
to pooled, elastic, metered computing resources over the network - you pay
for usage, not for hardware you own."

##### Q1 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ C.5** -- Compare the 5 NIST characteristics - on-demand self-service, broad network access, resource pooling, rapid elasticity, and measured service - with a simple real-life example for each, so it's easy to remember and not confuse one with another.

#### Why people mix these up

**Definition:** All 5 sound like generic "cloud is good" phrases, but each one answers a DIFFERENT question about the cloud. Once you tie each one to its own simple real-life example, they stop blending together.
**Simple:** Think of ordering from a food delivery app - that one everyday example touches all 5 ideas, each at a different moment of the experience.

Comparison table:
```text
   Characteristic          | Simple one-line meaning                 | Question it answers        | Real-life example (food delivery app)
   --------------------------+--------------------------------------------+-------------------------------+------------------------------------------------
   1. On-demand             | You get the resource the MOMENT you ask   | "Do I need to ask a human  | You tap "order now" in the app and your
   self-service             | for it, yourself, with no human approval  | or wait for a human to     | order starts immediately - no need to call
                            | needed (just a click/API call)             | act first?"                 | the restaurant manager and request a table
   2. Broad network         | The service is reachable from anywhere,   | "Can I reach it from       | You can order from the same app whether
   access                   | from any device, over the internet         | anywhere, on any device?"   | you're on your phone, laptop, or a friend's
                            |                                             |                              | tablet - same menu, same access
   3. Resource              | Many customers SHARE the same underlying  | "Whose hardware/kitchen     | The restaurant's one kitchen cooks orders
   pooling                  | hardware, but each customer's own data/   | am I actually using, and    | for hundreds of different customers at the
                            | work stays separate (multi-tenancy)        | is it only mine?"            | same time - you share the kitchen, but your
                            |                                             |                              | order never gets mixed into someone else's
   4. Rapid                 | Capacity can be added or removed QUICKLY  | "Can it grow/shrink FAST    | On a festival night, the restaurant brings
   elasticity                | and automatically to match demand going   | when demand suddenly        | in extra cooks within the hour because
                            | up or down                                  | changes?"                    | orders spiked - then sends them home once
                            |                                             |                              | the rush is over, automatically adjusting
   5. Measured              | Usage is tracked precisely, and you're    | "Do I pay only for what I  | Your bill shows exactly what you ordered
   service                  | billed/metered for exactly what you used  | actually consumed, like a   | and its price - you don't pay a flat fee
                            | (like an electricity meter)                | utility meter?"              | whether you order once or ten times a month
```

```text
   Side-by-side, so they don't blend together:
   Easy to confuse with...                    | How to tell them apart
   ---------------------------------------------+-----------------------------------------------------------
   On-demand self-service vs Rapid elasticity  | Self-service = getting the FIRST resource instantly,
                                                | yourself, without asking anyone. Elasticity = the AMOUNT
                                                | of resource automatically growing/shrinking afterward as
                                                | load changes. (Ordering the first pizza yourself = self-
                                                | service. The kitchen adding more cooks as more orders
                                                | pour in = elasticity.)
   Broad network access vs Resource pooling     | Network access is about WHERE/HOW you reach it (any
                                                | device, anywhere). Resource pooling is about WHO ELSE is
                                                | sharing the same backend hardware behind the scenes while
                                                | you reach it. One is about the "front door", the other is
                                                | about what's shared in the "back kitchen".
   Rapid elasticity vs Measured service         | Elasticity is about CAPACITY changing automatically.
                                                | Measured service is about BILLING being tracked precisely
                                                | for whatever capacity you actually used. Elasticity can
                                                | happen even in a free/flat-rate system; measured service
                                                | is specifically about the pay-per-use metering.
```

```text
   One more real-life mapping, using Netflix (so it's reinforced with a
   second example):
   Characteristic          | How Netflix shows it
   --------------------------+------------------------------------------------------------
   On-demand self-service   | You click "Watch Now" yourself - no call to a Netflix
                            | employee needed to "turn on" your stream
   Broad network access     | You watch the same account on your TV, phone, laptop, or a
                            | hotel's smart TV - any device, anywhere with internet
   Resource pooling         | Your stream runs on AWS servers SHARED with millions of
                            | other Netflix viewers worldwide, but your account/
                            | watchlist/data never mixes with theirs
   Rapid elasticity         | When a big new show drops and millions watch it at once,
                            | Netflix's backend automatically adds server capacity within
                            | minutes, then scales back down once the rush passes
   Measured service         | Netflix (as AWS's customer) is billed by AWS for exactly the
                            | compute/storage/bandwidth it used that month - not a flat,
                            | guessed amount
```

Interview one-liner: "All 5 are easiest to remember through ONE example
end-to-end: self-service is getting it yourself instantly, network
access is reaching it from anywhere/any device, resource pooling is
safely sharing the same backend hardware with other customers,
elasticity is capacity auto-adjusting to demand, and measured service is
being billed precisely for exactly what was used - each answers a
different question, so walking through one real example (food delivery,
Netflix) end-to-end keeps them from blurring together."

### Q2. Explain the three cloud service models - IaaS, PaaS, and SaaS - with examples. Who manages what in each model?

#### IaaS (Infrastructure as a Service)

**Definition:** The provider gives raw virtual machines, storage, and networking; you install and manage the OS, runtime, and application yourself.
**Example:** AWS EC2, Azure VMs, Google Compute Engine - like renting an empty flat; you bring your own furniture.

#### PaaS (Platform as a Service)

**Definition:** The provider also manages the OS, runtime, and middleware; you only bring your application code.
**Example:** Heroku, AWS Elastic Beanstalk, Google App Engine, Azure App Service - like renting a furnished flat; you just move in with your clothes.

#### SaaS (Software as a Service)

**Definition:** The provider manages everything, including the application; you just use it through a browser/app.
**Example:** Gmail, Google Docs, Salesforce, Zoom - like staying in a hotel room; everything is ready, you just use it.

```text
   "Who manages what" table:
   Layer              | IaaS (you manage) | PaaS (you manage) | SaaS (you manage)
   -------------------+--------------------+--------------------+-------------------
   Application        | You                | You                | Provider
   Data               | You                | You                | You (your content)
   Runtime            | You                | Provider           | Provider
   Middleware         | You                | Provider           | Provider
   Operating System   | You                | Provider           | Provider
   Virtualization     | Provider           | Provider           | Provider
   Servers/Storage    | Provider           | Provider           | Provider
   Networking         | Provider           | Provider           | Provider
```

Real-life analogy ladder: IaaS = empty plot (you build the house), PaaS =
built house (you just decorate and live), SaaS = hotel room (fully
serviced, you just check in).

#### Extra comparison angle - a parameters table interviewers also ask for

```text
   Parameter          | IaaS                         | PaaS                        | SaaS
   --------------------+--------------------------------+-------------------------------+---------------------------
   Potential users    | Network/infra architects,    | Mainly developers           | End users
                       | sysadmins                     |                              |
   Technical knowledge| Basic technical knowledge     | Requires advanced technical | Does not need technical
   needed              | is needed                     | knowledge                   | knowledge
   Conception (what's | Abstracts only the underlying | Abstracts the underlying    | Total abstraction - the
   hidden from you)    | hardware resources            | hardware, software, and     | whole stack is hidden
                       |                                | application services        |
   Level of control    | HIGHEST - you manage the OS,  | Moderate - you control only | LOWEST - you only
                       | runtime, middleware, and app   | your app code and its config| configure the app's
                       |                                |                              | settings, nothing underneath
   Typical cost shape  | Pay for raw infra; cost scales| Pay for the managed platform;| Pay per user/subscription -
                       | with what YOU provision/run    | less ops effort than IaaS   | cheap to start, can add up
                       |                                |                              | at real scale
   Examples            | AWS EC2, Azure VMs, Google     | Heroku, AWS Elastic         | Slack, Google Docs/Forms,
                       | Compute Engine                 | Beanstalk, Google App Engine| Dropbox, Microsoft Office
```

Watch out for a common wrong version of this table (a popular
"StrideFuture"-style graphic circulating online): it lists the "Level
of control" row BACKWARDS, claiming SaaS has "total control" and IaaS
has "minimum control". That is the opposite of reality - IaaS gives
you the MOST control (you manage everything from the OS upward), and
SaaS gives you the LEAST control (you can only use/configure a
finished app), exactly matching the "Who manages what" table above.
If an interviewer or a source shows it that way round, it's wrong -
say so and explain why using the layer table, don't just repeat it.

#### Visual - the inverted pyramid (who uses each layer)

In 3 lines : SaaS is the wide TOP layer, used directly by End Users -
most visible, least technical. PaaS is the middle layer, used by
Application Developers who build on top of infrastructure someone
else runs. IaaS is the narrow BOTTOM layer, used by Network/Infra
Architects - the least visible to end users, but the foundation
everything else sits on.

As a diagram (narrower = fewer, more technical people touch it
directly; visibility to the end user increases going UP):

```text
     Visibility to          ____________________________________
     end users               |               SaaS                |  <- End Users
     increases going          --------------------------------
     UP   ^                      |        PaaS          |          <- Application
          |                       --------------------               Developers
          |                           |   IaaS   |                 <- Network/Infra
                                        -----------                   Architects
```

Reading it: SaaS sits on top of PaaS, which sits on top of IaaS - each
layer is built using the one below it, but the people who directly
touch IaaS (network/infra architects) are far fewer and far less
visible to the end user than the people who just open Slack or Gmail
(SaaS) every day.

#### Practical example - the same feature, built three ways

**Scenario:** HolidayLandmark needs a trip-enquiry form. Build the SAME feature as IaaS (EC2), PaaS (Elastic Beanstalk), and SaaS (Google Forms) to feel the difference in what YOU do vs. what the provider does.

```text
   Model             | What you actually do                      | What the provider handles
   -------------------+---------------------------------------------+--------------------------------
   IaaS - EC2        | Create a VM, configure Ubuntu, install      | Physical hardware, virtualization,
                     | Apache + PHP, deploy the Laravel app,       | and the underlying cloud infra
                     | maintain the server                        |
   PaaS - Elastic    | Prepare the Laravel app, pick the PHP       | Provisioning the environment and
   Beanstalk         | platform, upload the code, configure the   | supplying the OS, web server, and
                     | application                                 | PHP runtime
   SaaS - Google     | Add questions, choose who can respond,     | The ready-to-use form app and its
   Forms             | publish the form, manage responses          | underlying infrastructure
```

1. IaaS - build and host the form on EC2
1. EC2 -> Instances -> Launch instances: choose Ubuntu, an instance type, a key pair, storage, and network settings.
2. Select the running instance -> Connect -> SSH client, then run the SSH command it shows you.
3. On the VM, install the whole stack yourself: sudo apt update sudo apt install apache2 php-fpm php-cli php-mbstring php-xml \ php-curl php-mysql php-zip composer unzip
4. Deploy the Laravel code, run composer install, configure .env + the database, and point Apache at Laravel's public/ directory through PHP-FPM.
5. Open the form in a browser, submit a test enquiry, confirm it was saved.
**Extra work you own:** Apache/PHP-FPM configuration, OS and package updates, deployment, and server troubleshooting - plus the database and its backups if MariaDB runs on the same VM.

2. PaaS - deploy the same form to Elastic Beanstalk
1. Elastic Beanstalk -> Create application -> Web server environment, selecting the PHP platform.
2. Choose Sample application to test, or upload your own source bundle - Beanstalk provisions the environment and deploys it.
3. For Laravel: package the app, set the document root to /public, and configure app settings + database connectivity (provision a separate database if you use one).
4. Open the environment URL, submit a test enquiry, confirm it was saved.
**Work you still own:** Laravel code, dependencies, secrets, database setup, and app errors - Beanstalk supplies the server stack, but you still pick the platform version and how updates are applied.

3. SaaS - collect the same enquiries with Google Forms
1. Google Forms -> Blank form.
2. Name it (e.g. "HolidayLandmark Trip Enquiry"), add fields - destination, travel dates, group size, email.
3. Publish -> set who can respond -> copy the responder link.
4. Submit a test enquiry, check Responses (optionally link it to a Google Sheet).
**Work you still own:** the form's questions, sharing permissions, who sees responses, and how you handle the collected data - Google runs the application itself.

Practical takeaway: Same feature, three very different amounts of
ownership - with IaaS I set up the server AND deploy my app; with PaaS
I only deploy my app to a runtime someone else maintains; with SaaS I
just configure and use an app the provider already built.

Interview one-liner: "As you move from IaaS to PaaS to SaaS, the provider
takes over more of the stack and you get less control but less
operational work."

##### Q2 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ C.10** -- Does Gmail have its own data center, like AWS has its own data center?

#### Short answer

**Definition:** Yes. Gmail runs on Google's infrastructure, which includes data centers that Google owns and operates - AWS also owns and operates data centers for its cloud services. The difference is only in what a customer actually touches.
**Simple:** Gmail is the app; Google's data centers are just the physical facilities that help run it.

```text
   Company | Data center infrastructure | What you use
   --------+------------------------------+-----------------------------------------
   Google  | Google data centers         | Gmail is a ready-to-use email app (SaaS);
           |                              | Google Cloud Compute Engine lets you rent
           |                              | virtual servers (IaaS)
   Amazon  | AWS data centers            | Amazon EC2 lets you rent virtual servers
           |                              | (IaaS)
```

**Interview one-liner:** "Gmail and EC2 can sit on the SAME company's data centers and still land in different service models - Gmail is SaaS because Google also manages the application, while EC2 is IaaS because AWS stops at the virtual machine and you manage everything above it."

**FAQ C.11** -- How do AWS Elastic Beanstalk and Azure App Service give and manage the OS, step by step?

#### Why this matters

**Definition:** Both are PaaS, so BOTH provide AND maintain the OS - the difference from IaaS (Q2 above) is that you never pick a bare AMI/image yourself; you pick a platform branch (or a runtime stack) that already bundles an OS with a language runtime, and the provider keeps patching that OS for you.

**AWS Elastic Beanstalk - choosing the OS:**
1. AWS Console -> search "Elastic Beanstalk".
2. Applications -> select/create an application -> Actions -> Create environment.
3. Choose "Web server environment".
4. Platform -> Managed platform -> PHP.
5. Platform branch -> pick the branch matching your PHP version, e.g. "PHP 8.4 running on 64bit Amazon Linux 2023" - the branch name tells you which OS AWS provides.
6. Keep the recommended platform version, finish the wizard - Beanstalk provisions the EC2 instances with that platform.

**AWS Elastic Beanstalk - managing OS/platform updates:** Environments -> your environment -> Configuration -> Monitoring and updates -> Edit -> under Managed updates, enable updates, choose a Weekly update window, select Patch only or Minor and patch -> Save changes -> Apply changes. (Switching to a different OS/PHP branch entirely is a separate platform migration, not a managed update.)

**Azure App Service - choosing the OS:**
1. Azure portal -> search "App Services" -> Create -> Web App.
2. Basics tab -> set Publish to Code.
3. Runtime stack -> pick the PHP version matching your app.
4. Operating System -> select Linux (Azure's built-in PHP stack runs on Linux).
5. Choose Region + App Service Plan -> Review + create -> Create.

**Azure App Service - managing OS updates:** Nothing to click - Microsoft patches the host OS automatically. You only manage the PHP runtime version and app configuration in the portal.

**For a HolidayLandmark Laravel app:**
```text
   Aspect                | AWS Elastic Beanstalk                 | Azure App Service
   -----------------------+------------------------------------------+-------------------------------------------
   Where you choose OS   | Platform branch -> PHP on Amazon Linux | Basics -> Operating System -> Linux
   Who applies OS patches| AWS publishes updates; Beanstalk       | Microsoft patches the host OS
                          | applies them when managed updates are  | automatically
                          | enabled                                 |
   What you still manage | Laravel code, app configuration,       | Laravel code, app configuration, PHP
                          | platform branch upgrades               | runtime selection
```

**Interview one-liner:** "Both Elastic Beanstalk and Azure App Service give you an OS AND keep patching it - you only pick the platform branch or runtime stack, never a bare image, and the heaviest thing you still manage is your own application code."

**FAQ C.12** -- What does AWS EC2 give, step by step, and why does that make it IaaS? How does that compare with Elastic Beanstalk?

#### Why EC2 is IaaS even though it also "gives" an OS

**Definition:** Amazon EC2 gives you a virtual server - AWS runs the physical hardware, networking, and virtualization; you choose the server's CPU, RAM, disk, network settings, and its STARTING OS image. After it boots, YOU manage the OS and everything installed inside it. That split of responsibility - AWS hands you a preinstalled OS but stops maintaining it there - is exactly why EC2 is IaaS, not PaaS.

**Step by step - create an EC2 server for HolidayLandmark** (AWS Console -> pick a Region -> EC2 -> Instances -> Launch instances):
```text
   Step                  | Where to click                     | What AWS provides / you choose
   -----------------------+---------------------------------------+-------------------------------------------
   1. Name the server    | Name and tags                      | e.g. holidaylandmark-web
   2. Choose the OS      | Application and OS Images (AMI)    | e.g. Ubuntu Server 24.04 LTS - AWS boots
                          |                                     | the VM with this OS pre-installed
   3. Choose CPU/RAM     | Instance type                      | picks vCPUs + RAM
   4. Set up login       | Key pair (login)                   | select/create an SSH key pair
   5. Set up networking  | Network settings -> Edit           | VPC, subnet, public IP, security group
                          |                                     | (allow port 22 from My IP for SSH;
                          |                                     | 80/443 if hosting a public site)
   6. Choose the disk    | Configure storage                  | size/type of the EBS volume
   7. Start the server   | Launch instance                    | AWS creates/boots the VM; Instances ->
                          |                                     | Connect to log in
```
**What happens after launch:** you SSH in, apply Ubuntu updates, install Nginx/Apache, PHP, and Composer, deploy HolidayLandmark, and configure its database connection - and you keep maintaining OS security patches and every service you installed.

**EC2 vs Elastic Beanstalk - both can "give" an OS, the difference is who maintains it afterward:**
```text
   Question               | Amazon EC2 (IaaS)                              | Elastic Beanstalk (PaaS)
   ------------------------+---------------------------------------------------+---------------------------------------------------
   How do I get the OS?   | Choose an AMI, e.g. Ubuntu - EC2 boots a VM    | Choose a platform branch, e.g. PHP on
                           | with it already installed                       | Amazon Linux - Beanstalk sets up EC2
                           |                                                  | instances with OS + PHP ready
   Who maintains it?      | You manage the guest OS, including security    | AWS publishes OS/runtime updates as
                           | patches, and install/maintain PHP + the web     | part of the platform; Beanstalk can
                           | server yourself                                 | apply them automatically (managed
                           |                                                  | updates)
```

**Interview one-liner:** "IaaS can still hand you a preinstalled OS - what makes EC2 IaaS is that I still maintain that OS afterward; PaaS gives me a managed application platform on top of it, and keeps patching that platform for me."

**FAQ C.13** -- One-line objective FAQs on who manages the OS/PHP in EC2 vs Elastic Beanstalk vs Azure App Service (rapid-fire).

```text
Question                                                                      | Answer
--------------------------------------------------------------------------------+----------------------------------------------------------
Is Gmail SaaS or IaaS?                                                          | SaaS
Are EC2 and Google Compute Engine IaaS or SaaS?                                 | IaaS
Does Gmail run on Google's own data centers, same as AWS runs on its own?       | Yes - both own/operate their own data centers
On EC2, who installs, configures, and updates PHP on the server?               | The user (you)
On Elastic Beanstalk, who installs, configures, and updates PHP?               | The cloud provider (AWS), via the platform branch +
                                                                                 | managed updates
On EC2, who chooses the instance's starting OS image?                          | The user, via the AMI
On EC2, who patches the guest OS after launch?                                  | The user
On Elastic Beanstalk, who patches the OS/runtime?                              | AWS, when managed updates are enabled
On Azure App Service, who patches the host OS?                                  | Microsoft (Azure), automatically
Where do you pick the OS in Elastic Beanstalk?                                 | Platform -> Managed platform -> Platform branch
Where do you pick the OS in Azure App Service?                                 | Create Web App -> Operating System (Linux/Windows)
Does choosing an AMI on EC2 mean EC2 isn't "really" IaaS?                      | No - IaaS can hand you a preinstalled OS; what makes it
                                                                                 | IaaS is that YOU still maintain that OS afterward
```

### Q3. Explain the cloud deployment models - public, private, hybrid, and community cloud - with when to use each.

#### Cloud deployment models and when to use them

```text
   Model           | When to use it                                   | Example
   -----------------+-----------------------------------------------------+---------------------------------------------------
   Public cloud     | When you want to rent resources from a provider   | Host HolidayLandmark on AWS. The website is
                    | and scale without running your own data center.   | internet-facing, while the database is
                    |                                                     | reachable privately.
   Private cloud    | When one organization needs cloud infrastructure  | A hospital group operates its own private
                    | reserved for its exclusive use.                    | cloud for internal applications.
   Hybrid cloud     | When you need workloads or data to move between   | Run the public booking app on AWS and
                    | two distinct cloud environments.                   | connect it to a private cloud that hosts
                    |                                                     | internal systems.
   Community cloud  | When several organizations with shared security,  | Several universities share a cloud for
                    | compliance, or operational needs want to share    | research that only their member institutions
                    | dedicated cloud infrastructure.                    | can use.
```

#### Public cloud

**Definition:** Infrastructure owned by a third-party provider and shared across many organisations over the public internet.
**Example:** A startup running its whole app on AWS/Azure/GCP - no upfront hardware cost, pay as you grow.

#### Private cloud

**Definition:** Infrastructure dedicated to a single organisation, either on its own data centre or a provider's isolated environment.
**Example:** A bank keeping core-banking systems in its own private cloud for strict compliance and control.

#### Hybrid cloud

**Definition:** A mix of private (or on-prem) and public cloud, connected so workloads and data can move between them.
**Example:** A hospital keeps patient records on a private cloud (data regulation) but runs its public website and analytics on a public cloud.

#### Community cloud

**Definition:** Shared by several organisations with common requirements (compliance, industry), e.g. several government departments sharing one cloud.
**Example:** State government departments sharing a common e-governance cloud.

```text
   Comparison table:
   Model      | Cost        | Control          | Scalability | Typical user
   -----------+-------------+------------------+-------------+---------------------
   Public     | Low (OpEx)  | Low              | Very high   | Startups, web apps
   Private    | High (CapEx)| Very high        | Limited     | Banks, government
   Hybrid     | Medium      | Shared           | High        | Enterprises with
              |             |                  |             | compliance needs
   Community  | Shared      | Shared           | Medium      | Industry consortiums
```

Interview one-liner: "Public cloud trades control for cost and scale;
private cloud trades cost and scale for control; hybrid cloud lets an
organisation keep sensitive workloads private while bursting everything
else into the public cloud."

#### Practical example - same HolidayLandmark stack, three deployment models

**Scenario:** Same stack - Laravel (web) + MariaDB (database) - deployed three ways, to see WHERE each piece runs and WHO operates the infrastructure underneath it.

```text
   Model    | Where Laravel runs       | Where MariaDB runs             | When to use it
   ----------+----------------------------+-----------------------------------+--------------------------------
   Public   | AWS EC2                   | AWS EC2, in a private subnet     | Launch fast, no physical servers
   Private  | A VM in your own private  | Another VM in the same private   | Need dedicated infra and more
            | cloud                      | cloud                             | control over where it runs
   Hybrid   | AWS EC2                    | Your company's own                | Keep the DB on-prem (policy or
            |                            | infrastructure, on-prem           | phased migration) while the
            |                            |                                    | website runs in AWS
```

1. Public cloud - the whole stack on AWS
1. Build a VPC with a way for users to reach the web app and a PRIVATE subnet for the database.
2. Launch an Ubuntu EC2 instance, deploy Laravel with Apache + PHP-FPM.
3. Run MariaDB on a separate EC2 instance inside the private subnet; allow DB connections from the app server's security group only.
4. Point holidaylandmark.com at the web server; set Laravel's DB_HOST to the database's private address/DNS name.
**Means:** users can only reach the website; only the app can reach the database. Both servers are still "public cloud" - both run on AWS infrastructure - a private SUBNET controls network access, it doesn't change the deployment model.

2. Private cloud - dedicated infrastructure end to end
1. Stand up a private cloud platform (e.g. OpenStack) on servers dedicated to your org, or have a provider host/operate one for you.
2. Use its dashboard to create two Ubuntu VMs - one for Laravel, one for MariaDB.
3. Keep MariaDB on an internal network only; if customers need access, expose just the web entry point through a firewall + reverse proxy.
4. Deploy the app, then configure DB access, backups, monitoring, and updates yourself - a self-hosted setup also means your team maintains the physical servers and the cloud platform itself.
**Means:** a single company-owned Ubuntu box running Laravel is on-prem hosting; a private cloud adds self-service VM provisioning from a resource pool still dedicated to your org alone.

3. Hybrid cloud - AWS connected to your private infrastructure
1. Keep the existing MariaDB database where it already lives, in your company's data centre.
2. Deploy Laravel on AWS EC2.
3. Connect the AWS network to the company network with a site-to-site VPN; configure routes/firewalls so the app can reach MariaDB at its private address.
4. Set Laravel's DB_HOST to the internal DB hostname; test connectivity, query latency, and what happens to bookings if the VPN link drops.
**Means:** you move the web app to AWS now while keeping the database on-prem for a policy reason or a phased migration - every query now crosses that VPN link, so its speed/reliability directly affects the website.

**Remember:** IaaS/PaaS/SaaS (Q2) tell you WHICH LAYERS you manage.
Public/private/hybrid (this Q) tell you WHERE and on WHOSE
infrastructure the workload runs. An AWS EC2 VM is still IaaS in the
PUBLIC cloud even when it only has a private IP address.

#### Practical IP addressing - public cloud (AWS EC2)

```text
   What you need               | What to set            | Example use
   ------------------------------+----------------------------+-----------------------------
   A specific internal address | Primary private IPv4      | Laravel connects to MariaDB
                                |                            | at 10.0.2.20
   A public address for a      | Auto-assign public IP      | SSH into a temporary Ubuntu VM
   quick lab                   |                            |
   A fixed public address      | Elastic IP                 | Point a domain's DNS A record
                                |                            | at an EC2 web server
```

1. Set a specific private IP at launch EC2 -> Instances -> Launch instances -> name it (e.g. holidaylandmark-web) -> pick Ubuntu + instance type + key pair -> Network settings -> Edit -> pick your VPC and Subnet -> expand Advanced network configuration -> enter an available address in Primary IP (e.g. 10.0.1.10 on a 10.0.1.0/24 subnet) -> Launch instance. Leave Primary IP blank to let AWS choose one for you.

2. Assign a public IP for a quick lab Same launch screen -> Network settings -> Edit -> Auto-assign public IP -> Enable (pick a public subnet whose route table sends traffic through an internet gateway) -> add an inbound rule for SSH (TCP 22) from My IP. After launch, read Public IPv4 address from the instance's details.

3. Attach a fixed public IP to an EXISTING instance EC2 -> Network & Security -> Elastic IPs -> Allocate Elastic IP address -> Allocate -> select it -> Actions -> Associate Elastic IP address -> Resource type: Instance -> choose the instance (and its private IP if prompted) -> Associate. Confirm under EC2 -> Instances -> Public IPv4 address.

Verify from inside Ubuntu: ip -4 -br addr
-> shows the PRIVATE IP on the interface (e.g. 10.0.1.10) - AWS maps the public/Elastic IP to that private IP from outside; the instance itself never sees the public address directly.

**For HolidayLandmark:** point the domain at the web server's Elastic
IP; set DB_HOST=10.0.2.20 (MariaDB's private IP); allow TCP 3306 on
the database's security group from the web server's security group
only - never open 3306 to the internet.

#### Practical IP addressing - private cloud and hybrid

```text
   Example        | Laravel web server         | MariaDB server
   -----------------+--------------------------------+--------------------------------
   Private cloud   | OpenStack VM 192.168.50.10    | OpenStack VM 192.168.50.20
   Hybrid          | AWS EC2 10.0.1.10              | Private cloud VM 192.168.50.20
   (addresses above are examples - always pick unused IPs from your own
   real subnets)
```

1. Private cloud - set the IP in OpenStack (Horizon dashboard) Project -> Network -> Networks -> pick/create an internal network and subnet (e.g. 192.168.50.0/24) -> either let OpenStack assign an IP when launching the instance, or open the network's Ports tab -> Create Port -> pick the subnet -> set a specific Fixed IP Address (e.g. 192.168.50.20) -> select that port under Launch Instance -> Networks -> Network Ports for the MariaDB VM (repeat with 192.168.50.10 for the Laravel VM). Allow TCP 3306 to the MariaDB VM from the Laravel VM only. In Laravel's .env: DB_HOST=192.168.50.20 DB_PORT=3306
**Verify:** on the DB VM, `ip -4 -br addr` confirms its IP; from the
Laravel VM, `nc -vz -w 5 192.168.50.20 3306` tests reachability - a
successful TCP connect proves the network path is open before you
even look at the application layer.

2. Hybrid - connect AWS EC2 to your private database Needs an IPsec-capable router/firewall on the private side and NON-OVERLAPPING ranges (here AWS VPC = 10.0.0.0/16, private subnet = 192.168.50.0/24).
1. Set the EC2 IP as in the public-cloud steps above (e.g. 10.0.1.10 on 10.0.1.0/24); MariaDB stays at 192.168.50.20 on the private side.
2. VPC console -> Customer gateways -> Create customer gateway -> enter the public IP AWS should use to reach your VPN router.
3. VPC console -> Virtual private gateways -> Create -> select it -> Actions -> Attach to VPC -> pick the EC2 VPC.
4. VPC console -> Site-to-Site VPN connections -> Create VPN connection -> select the virtual private gateway + customer gateway -> Static routing -> enter 192.168.50.0/24 as the private-side network -> Download configuration and apply it on your private-side router.
5. VPC -> Route tables -> the EC2 subnet's route table -> enable Route propagation for the virtual private gateway. On the private side, add the return route to 10.0.0.0/16 via the VPN. Allow DB traffic from 10.0.1.10 to 192.168.50.20 on TCP 3306 through both firewalls.
6. **Verify:** confirm the VPN tunnel shows UP, then from the EC2 instance run `nc -vz -w 5 192.168.50.20 3306`. Set DB_HOST=192.168.50.20 in Laravel and test the app end to end.

**The practical difference:** in the private-cloud example both VMs
share one internal network - a single hop. In the hybrid example
Laravel uses the SAME kind of private database IP, but every query
now leaves AWS, crosses the VPN, and arrives at the private network -
an extra hop whose latency and reliability you now own.

#### Where to assign IP addresses in AWS EC2 - quick steps

**A. Public IPv4 for a web server**
1. Open AWS Console -> EC2 -> Instances -> Launch instances.
2. Under Network settings, click Edit.
3. Select your VPC and a public subnet. The subnet's route table should have `0.0.0.0/0` pointing to an Internet Gateway.
4. Set Auto-assign public IP -> Enable.
5. For a directly hosted website, allow inbound HTTPS (443) in the security group, then click Launch instance.
6. Open Instances -> select the instance -> Networking and check Public IPv4 address.

**B. Private IPv4 for an internal server**
1. Go to EC2 -> Instances -> Launch instances -> Network settings -> Edit.
2. Select your VPC and a private subnet.
3. Set Auto-assign public IP -> Disable. EC2 still assigns a private IPv4 address from that subnet.
4. To choose the private IP yourself, expand Advanced network configuration -> Primary IP and enter an available address from the subnet - for example, use `10.0.2.20` if the subnet is `10.0.2.0/24` and that address is available.
5. Launch the instance and check Instances -> select the instance -> Networking -> Private IPv4 addresses.

**C. Fixed public IPv4 for an existing EC2 instance**
1. Go to EC2 -> Network & Security -> Elastic IPs.
2. Click Allocate Elastic IP address -> Allocate.
3. Select the new address, then click Actions -> Associate Elastic IP address.
4. Choose Instance, select your EC2 instance, and click Associate.

Reference: https://medium.com/@achuthancareers/launch-an-amazon-ec2-instance-step-by-step-screenshots-b1ce4a7705f2

#### AWS EC2 IP Addresses - 10 Practical MCQs

1. Which setting gives a new EC2 instance a public IPv4 address automatically?
A. Primary IP
B. Auto-assign public IP -> Enable
C. Security group -> Add HTTPS

2. Which route makes an AWS subnet public in a standard IPv4 setup?
A. 0.0.0.0/0 -> NAT Gateway
B. 10.0.0.0/16 -> Local
C. 0.0.0.0/0 -> Internet Gateway

3. HolidayLandmark runs HTTPS on port 443. Which inbound security group rule allows visitors from any IPv4 address?
A. TCP 443 from 0.0.0.0/0
B. TCP 22 from 0.0.0.0/0
C. TCP 3306 from 0.0.0.0/0

4. You launch a database server in an IPv4 subnet with Auto-assign public IP disabled. What address does EC2 assign?
A. A public IPv4 address
B. A private IPv4 address from the subnet
C. No IPv4 address

5. Where do you enter 10.0.2.20 to assign it as the primary private IP during launch?
A. Elastic IPs -> Allocate
B. Security group -> Source
C. Network settings -> Advanced network configuration -> Primary IP

6. In the AWS subnet 10.0.0.0/24, which address can you assign to an EC2 instance if it's unused?
A. 10.0.0.3
B. 10.0.0.20
C. 10.0.1.20

7. How many IPv4 addresses are available for resources in a standard AWS /24 subnet after AWS reservations?
A. 256
B. 254
C. 251

8. Where can you check the public and private IPv4 addresses of an existing instance?
A. EC2 -> Instances -> Select instance -> Networking
B. EC2 -> AMIs -> Details
C. EC2 -> Key Pairs

9. You want a fixed public IPv4 address for an existing EC2 web server. What should you do?
A. Add a secondary private IP
B. Allocate an Elastic IP and associate it with the instance
C. Add an inbound HTTPS rule

10. HolidayLandmark's database runs on AWS EC2 and uses only a private IP. Which deployment model does this example use?
A. Private cloud
B. Hybrid cloud
C. Public cloud with private networking

**Answer key:** 1. B · 2. C · 3. A · 4. B · 5. C · 6. B · 7. C · 8. A · 9. B · 10. C

### Q4. Explain virtualization and hypervisors (Type 1 vs Type 2). How does a virtual machine differ from a container?

#### Virtualization

**Definition:** Creating a software-based (virtual) version of hardware - CPU, RAM, disk, network - so one physical machine can run several isolated "computers" at once.
**Alternative definition:** Virtualization is the process of using software to create virtual machines (VMs) that run on a physical computer, each with its own operating system and a share of the computer's hardware resources.
**Example:** Running Windows and Ubuntu at the same time on one laptop using VirtualBox.

#### Hypervisor

**Definition:** The software layer that creates and manages virtual machines, sharing the physical host's resources among them.
**Alternative definition:** A hypervisor is a software layer that creates and runs virtual machines (VMs) by allocating physical resources such as CPU, RAM, storage, and networking to them. Each VM runs its own operating system, which can be preinstalled from an image or installed separately.

Type 1 (bare-metal) hypervisor : Runs directly on the hardware, no host
OS underneath - faster, used in data centres. Example: VMware ESXi, Microsoft Hyper-V, Xen (what AWS/Azure/GCP use).

Type 2 (hosted) hypervisor : Runs as an application on top of a host OS -
simpler, used on personal laptops. Example: VirtualBox, VMware Workstation, Parallels.

How the layers stack up (Type 1 style - hypervisor directly on hardware):

```text
        +-----------+   +-----------+   +-----------+
        |   VM 1    |   |   VM 2    |   |   VM 3    |
        | (OS + App)|   | (OS + App)|   | (OS + App)|
        +-----+-----+   +-----+-----+   +-----+-----+
              ^               ^               ^
              |               |               |
        +-----+---------------+---------------+-----+
        |       Virtualization Layer (Hypervisor)     |
        +------------------------+---------------------+
                                 ^
                                 |
        +--------------------------------------------+
        |  Physical Hardware (CPU, Memory, Storage,   |
        |  Network)                                   |
        +--------------------------------------------+
```

**Reading it:** each VM has its own OS + App sitting on top; the
hypervisor sits directly on the physical hardware and is the ONLY
layer that touches CPU/memory/storage/network directly - every VM
goes through it, never straight to the hardware. (A Type 2 hypervisor
draws the same way, except there is one more box - a host OS - between
the hypervisor and the physical hardware.)

#### Virtual Machine (VM) vs Container

**Definition:** A VM virtualizes the HARDWARE and includes a full guest OS; a container virtualizes the OPERATING SYSTEM and shares the host kernel, packaging only the app and its dependencies.
**Example:** A VM is like a separate house with its own kitchen and plumbing; a container is like a separate apartment sharing the building's plumbing (kernel) but with its own furniture.

```text
   Comparison table:
   Feature          | Virtual Machine                  | Container
   -----------------+-----------------------------------+--------------------------
   What it virtualizes | Hardware (own full OS/kernel)  | OS (shares host kernel)
   Size             | GBs (includes whole OS)           | MBs (just app + libs)
   Boot time        | Minutes                            | Seconds (often < 1s)
   Isolation        | Strong (separate kernel)           | Weaker (shared kernel)
   Density per host | Fewer (10s)                        | Many more (100s-1000s)
   Typical use      | Running different OSes, legacy apps| Microservices, CI/CD,
                    |                                    | fast scaling
```

Real use: Cloud providers run thousands of customer VMs on physical
servers using hypervisors; inside those VMs (or directly), teams run
Docker containers for their applications.

Interview one-liner: "A VM virtualizes hardware and carries a full OS, so
it is heavier but strongly isolated; a container virtualizes the OS and
shares the host kernel, so it is lightweight and starts in seconds - which
is why containers are the default packaging for cloud-native microservices."

##### Q4 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ C.6** -- What are virtual machines and virtualization, and how are they related?

#### Why this is asked

**Definition:** Interviewers want you to separate the LAYER (virtualization
- the technology) from the THING it produces (a VM - one
virtual computer), then tie that back to who manages which
layer on AWS EC2 (connects Q2's IaaS table with Q4's
hypervisor section above).

#### Virtual machine (VM)

**Definition:** A software-defined computer running on a physical server. It has its own OS and gets virtual CPUs, memory, storage, and a network interface - you log in and use it much like a real computer.
**Example:** A typical EC2 instance - you manage the OS and install Apache/PHP/your application on it (same VM described in Q4 above).

#### Virtualization

**Definition:** The TECHNOLOGY that makes VMs possible. A hypervisor layer gives each VM a slice of the physical hardware and keeps VMs isolated from each other, so one physical server can run several VMs, each with its own OS (Type 1 vs Type 2 hypervisors are covered in Q4 above).

#### How they relate - three layers, one on top of the other

```text
   Layer           | Simple meaning                          | AWS EC2 example
   -----------------+-------------------------------------------+----------------------------------
   Physical server | The real computer - CPUs, RAM, network HW | AWS runs it in its data center
   Virtualization   | The tech that lets one physical server    | AWS manages this layer (the
                    | run several isolated virtual computers    | hypervisor)
   Virtual machine  | ONE virtual computer, with its own OS     | Your EC2 instance - YOU manage
                    |                                            | the OS and apps inside it
```

**Flat analogy:** the physical server is the apartment building.
Virtualization is how the building is divided into separate flats with
shared utilities. A VM is one flat you rent.

Ties back to Q2 : this is exactly why Q2's IaaS table lists AWS as
managing "Virtualization" while YOU manage "Operating System" - AWS
provides the virtual computer (the VM); the OS inside it then decides
how your applications use its CPU, memory, and storage.

#### Practical AWS lab - create a VM and see virtualization happen

Step 1 - Open the launch wizard AWS Console -> search EC2 -> Instances -> Launch instances. Pick your Region from the top bar first (e.g. Asia Pacific - Mumbai).

```text
   Step 2 - Configure the VM
     Where to click              | What to select                       | What it controls
     ------------------------------+----------------------------------------+---------------------------------
     Name and tags                | virtualization-demo                   | Name shown in the EC2 console
     Application and OS Images    | Quick Start -> Ubuntu -> Ubuntu       | The OS image the VM boots from
                                   | Server 24.04 LTS, 64-bit (x86)        |
     Instance type                | A small type, e.g. t3.micro           | The VM's virtual CPU + RAM
     Key pair (login)              | Create new key pair -> RSA -> .pem   | The key used to SSH in later
     Network settings -> Edit     | Public subnet, auto-assign public IP | How your computer reaches the VM
                                   | ON, allow SSH (port 22) from My IP   |
     Configure storage             | Keep the default root EBS volume     | The virtual disk for OS + files
```

Click Launch instance -> View all instances -> wait for state =
Running and status checks to pass.

```text
   Step 3 - Where virtualization actually happens
     Stage                      | What happens
     -----------------------------+--------------------------------------------
     You click Launch instance   | You ask AWS for a VM with those settings
     AWS creates the VM          | EC2 runs it on a physical host; on Nitro-
                                  | based instances, the Nitro hypervisor
                                  | isolates the VM and gives it its slice of
                                  | the physical host's resources
     The VM boots                 | Ubuntu starts and sees the virtual CPUs,
                                  | memory, disk, and network interface it
                                  | was given
     You run an application       | Ubuntu schedules its processes and manages
                                  | their use of those virtual resources - the
                                  | same "OS schedules on vCPUs" point from
                                  | Q4's hypervisor section
```

Step 4 - Connect in and see the VM's resources from inside it EC2 -> Instances -> select it -> Connect -> SSH client -> copy the command shown (Ubuntu images use the `ubuntu` SSH user): ssh -i virtualization-demo.pem ubuntu@<PUBLIC_IP>

Then, inside the VM: cat /etc/os-release      # the OS running inside the VM nproc                    # virtual CPUs the OS can use free -h                  # memory the OS sees lsblk                    # disks/partitions the OS sees systemd-detect-virt      # the virtualization environment detected

**Compare:** match the CPU/memory shown under "Instance type" in the
console against nproc/free -h inside Ubuntu - the console shows what
AWS PROVISIONED, the commands show what the guest OS can actually USE.

**Clean up:** select the demo instance -> Instance state -> Terminate instance, then check EBS -> Volumes for any volume that wasn't deleted with it - a retained volume keeps billing even after the VM itself is gone.

Interview one-liner: "A VM is one virtual computer with its own OS,
CPU, memory, and storage; virtualization is the hypervisor technology
that lets one physical server safely run several such VMs at once. On
EC2, clicking Launch instance asks AWS for a VM - AWS's hypervisor
(Nitro, on modern instance types) creates and isolates it on physical
hardware I never see, and from that point on Ubuntu inside the VM
manages how my applications use the CPU, memory, and storage it was
given - which is exactly why the IaaS table splits 'Virtualization'
under the provider and 'Operating System' under me."

**FAQ C.7** -- How does a VM differ from a container - with a simple real-life analogy, and how do you define a container technically?

#### Feature-by-feature difference

```text
   Feature           | Virtual machine                   | Container
   -------------------+---------------------------------------+--------------------------------
   What you start    | A virtual computer with its own OS   | An isolated environment for an
                      |                                        | application
   What isolates it   | A hypervisor separates VMs            | The HOST kernel isolates
                      |                                        | container processes
   What you install   | A guest OS, then the app stack        | An image containing the app,
                      |                                        | runtime, and dependencies
   Startup/overhead    | Slower, heavier - a full OS boots     | Faster, lighter - the kernel is
                      |                                        | already running
   Example             | Ubuntu running on an AWS EC2 instance| A Laravel app running in a
                      |                                        | Docker container on that instance
```

#### Practical Laravel example

**VM:** Launch an Ubuntu EC2 instance, log in over SSH, install Apache, PHP, and Composer directly on Ubuntu.
**Container:** Build a Docker image with your Laravel code, PHP runtime, and dependencies baked in; run that image on any machine that has Docker.
**Together:** AWS runs the EC2 VM -> the VM runs Ubuntu -> Docker runs Laravel and Redis as separate containers INSIDE that same Ubuntu VM - both containers share the VM's Ubuntu kernel.

#### Real-life analogy - landlord, flat, and rooms

```text
   Think of AWS as the landlord, the physical server as the property, and
   you as the tenant.
   Concept    | Rental analogy                                | What it means
   ------------+---------------------------------------------------+---------------------------------
   VM         | You rent a self-contained flat with its own      | Your EC2 VM has its own OS
              | kitchen and bathroom                              | kernel - install/configure
              |                                                    | anything inside it
   Container  | Inside that flat, each person gets a separate    | Each container brings its own
              | room; everyone shares the flat's kitchen/bathroom | app + dependencies, but all
              |                                                    | containers share the flat's
              |                                                    | (VM's) OS kernel
```

**Your Laravel example:** you rent one EC2 "flat" running Ubuntu. Inside
it, Laravel gets one "room" and Redis gets another - they run
separately but share the same Ubuntu kernel.
**Easy memory trick:** a VM is the flat. A container is a room inside it.

#### The technical definition behind that analogy

**Definition:** A container is an isolated environment that runs an application and its dependencies while SHARING the operating system kernel of its HOST.
**Mapping:** In the EC2 example, the VM is the flat and each container is a room - the Laravel and Redis containers run separately inside the same Ubuntu VM and share its Linux kernel.
The word "host" matters : here the host is the Ubuntu VM. A container doesn't need a VM underneath it at all - it can run directly on a physical Linux server and share THAT server's kernel instead.

Interview one-liner: "A VM virtualizes a computer - it's the flat,
with its own kernel, that a hypervisor isolates from other flats. A
container is a room inside that flat - it isolates just the
application using the kernel the flat (its host, VM or bare metal)
already provides, which is why containers start faster and weigh less
than a VM, but share more with their neighbours."

**FAQ C.8** -- In simple words, what exactly does the hypervisor GIVE to a VM (CPU, memory, storage)? How are virtualization and the hypervisor related? And what are the actual steps to create a VM on AWS using it?

#### Simple answer first

**Definition:** Yes - a hypervisor gives each VM a virtual computer: it hands out virtual CPUs, virtual RAM, and access to virtual storage and network devices. The VM then boots its OWN operating system and kernel on top of that, and that guest OS is what actually manages the processes running inside the VM.
**Simple:** Hypervisor = gives out the raw ingredients (CPU, RAM, storage, network). Guest OS = cooks with them.

On AWS EC2, the same idea drawn as "you -> EC2 -> hypervisor -> the
4 resources it hands out":

```text
          (you)
            |
            v
         +------+        +------------+       +----> Storage
         | EC2  | -----> | HYPERVISOR | ---+-> Network
         +------+        +------------+    +-> Memory
                                            +-> CPU
```

**Reading it:** you never talk to the hypervisor directly - launching an
EC2 instance is the request; EC2 hands that request to the hypervisor,
and the hypervisor is the single layer that then gives your VM its
share of storage, network, memory, and CPU (on Nitro-based instance
types, this is Nitro Hypervisor for CPU/memory plus Nitro Cards for
storage/network, as the table below shows).

#### One physical server running two VMs (who manages what)

**Example:** AWS has one physical server running an Ubuntu VM for your
Laravel app and a Windows VM for a different customer, side by side.

```text
   Component      | What it manages
   -----------------+-----------------------------------------------------
   Hypervisor       | Gives each VM access to physical CPU time and
                    | memory, and ISOLATES the VMs - Ubuntu cannot read
                    | the Windows VM's memory, or the other way round.
   Ubuntu kernel    | Manages processes INSIDE the Ubuntu VM - Apache,
                    | PHP-FPM, and any Docker containers you run there.
   Windows kernel   | Manages processes inside the Windows VM, completely
                    | separately.
```

#### Relation between virtualization and the hypervisor

**Definition:** Virtualization is the TECHNIQUE (the idea of making one physical server's resources available as several virtual computers). The hypervisor is the actual SOFTWARE that implements that technique.
**Simple:** Virtualization = the concept. Hypervisor = the program that does it.

```text
   Term            | Meaning                                | AWS example
   -----------------+-----------------------------------------+---------------------------------
   Virtualization   | Makes one physical server's resources   | A physical AWS server can run
                    | available as separate virtual computers | several isolated EC2 VMs
   Hypervisor       | Gives each VM virtual CPUs and memory,  | The Nitro Hypervisor does this
                    | maps them to physical resources, keeps  | job on Nitro-based EC2 instance
                    | VMs isolated from each other            | types
   Virtual machine  | The virtual computer that boots its own | Your Ubuntu EC2 instance
                    | OS and kernel                           | running Laravel
```

**Where Docker fits:** if you run Docker INSIDE that EC2 instance, the
Ubuntu kernel isolates and manages the container processes - the
hypervisor only manages the EC2 VM those containers happen to run
inside; it never sees the containers themselves.

#### Steps to actually create a VM on AWS using the hypervisor

You never call the hypervisor directly - launching an EC2 instance of
a Nitro-based type (e.g. t3.micro) is how you ask AWS to use it on
your behalf.

Step 1 - Launch the VM in the AWS Console EC2 Console -> pick a Region (e.g. Asia Pacific - Mumbai) -> Instances -> Launch instances.

```text
     Console field                     | What to select
     ------------------------------------+--------------------------------
     Name                                | ubuntu-vm-lab
     Application and OS Images (AMI)     | Ubuntu Server 24.04 LTS, 64-bit
                                          | (x86)
     Instance type                       | t3.micro -> 2 vCPUs, 1 GiB RAM
     Key pair                            | Create/select one; download the
                                          | .pem file for SSH
     Network settings -> Edit            | Public subnet with a route to
                                          | an internet gateway, enable
                                          | Auto-assign public IP, allow
                                          | SSH (TCP 22) from My IP
     Configure storage                   | Keep the default EBS root
                                          | volume
```

Click Launch instance -> wait for state = Running and status checks
to pass -> copy the Public IPv4 address.

Step 2 - See what the hypervisor actually gave your VM ssh -i "ubuntu-vm-lab.pem" ubuntu@<PUBLIC_IPV4>

Then inside the VM: lscpu | grep '^CPU(s):'   # vCPUs visible to Ubuntu free -h                  # RAM visible to Ubuntu lsblk                    # disks visible to Ubuntu (the EBS root # volume included) uname -r                 # the running Ubuntu guest kernel

You should see 2 CPUs. Available memory can show a little less than
1 GiB because some memory is reserved. uname -r shows exactly which
kernel your VM booted - that kernel is what now manages everything
running inside the VM.

Step 3 - What happened underneath, when you clicked Launch
1. EC2 provisions the instance on a physical AWS server.
2. The Nitro Hypervisor provides CPU and memory isolation for your VM; other Nitro hardware components handle networking (VPC) and storage (EBS) access.
3. Ubuntu boots its own kernel from the root volume. That kernel then manages processes inside the VM - SSH, PHP-FPM, Docker containers, anything you run.

**Afterwards:** EC2 -> Instances -> Instance state - Reboot restarts
Ubuntu; Stop shuts the VM down but keeps its EBS storage (and billing
for that storage continues); Start boots it again (the public IPv4 can
change); Terminate deletes the VM - check EBS -> Volumes afterwards for
any volume that was NOT deleted with it, since a retained volume keeps
billing even after the VM itself is gone.

#### Confirming it in one line - who gives what

"Hypervisor gives CPU, memory, and storage to VMs" - correct, with one
small AWS-specific detail: on EC2, this is split across the Nitro
System, not handled by one single piece of software.

```text
   Nitro component    | What it gives the VM
   ---------------------+---------------------------------------------
   Nitro Hypervisor     | CPU allocation and isolation, RAM allocation
                        | and isolation
   Nitro Cards          | Access to EBS storage and VPC networking
   Ubuntu kernel (guest)| Uses all of the above to actually run your
                        | processes - PHP-FPM, Docker containers, etc.
```

**Example:** your t3.micro VM sees 2 vCPUs, 1 GiB of RAM, and the EBS
disk you configured during launch - Ubuntu then uses them exactly like
a real machine's resources.

Interview one-liner: "A hypervisor gives each VM a virtual computer -
virtual CPUs, memory, and access to storage and networking - and the
VM then boots its own OS and kernel to manage its own processes on top
of that. Virtualization is the general technique; the hypervisor is
the software that actually implements it. On AWS, I never call the
hypervisor directly - launching a Nitro-based EC2 instance type is how
I ask AWS to use its Nitro Hypervisor (CPU/RAM) and Nitro Cards
(EBS/VPC) on my behalf, and commands like lscpu, free -h, and lsblk
inside the VM show me exactly what it was given."

**FAQ C.14** -- Assignment: install Docker from scratch, run your first container, then build and run three HolidayLandmark microservices (Trips, Bookings, Payments) as separate containers that talk to each other.

#### Assignment - Run three microservices in Docker from scratch

**Task:** Install Docker on your Windows laptop, run your first container, then build three small HolidayLandmark microservices: Trips, Bookings, and Payments. Run each service in its own container. Finally, open the Bookings endpoint and verify that it can call both other services over Docker's internal network.

**Success criteria:**
- `docker compose ps` shows three running containers.
- You can open each service individually from Windows.
- The Bookings endpoint returns trip details and a payment estimate fetched from the other containers.

#### Answer - step-by-step solution

This lab uses plain PHP so you can learn Docker with three small files. PHP runs inside the containers - you can do the entire assignment without starting XAMPP or creating a database.

**Step 1 - Install Docker Desktop on Windows**

Open PowerShell and check WSL:
```powershell
wsl --status
```
If WSL is missing, open PowerShell as Administrator, run `wsl --install`, and restart Windows if prompted.

Follow the Docker Desktop for Windows installation guide. Start Docker Desktop with the WSL 2 backend and wait for the engine to start - Docker Desktop includes Docker Compose.

Verify from PowerShell:
```powershell
docker version
docker compose version
```
`docker version` should show both Client and Server information - the Server section confirms the Docker engine is reachable.

**Step 2 - Run your first container**
```powershell
docker run --rm hello-world
```
Expected output includes `Hello from Docker!`. Docker downloads the image, starts a container from it, and removes the container when it exits because you passed `--rm`.

Now run a container that stays running:
```powershell
docker run -d --name first-web -p 127.0.0.1:8080:80 nginx:alpine
docker ps
```
Open `http://localhost:8080` - you should see the Nginx welcome page.

The port mapping means Windows port 8080 -> container port 80. When you finish the test, remove the demo container:
```powershell
docker stop first-web
docker rm first-web
```

**Step 3 - Create the microservice folders**
```powershell
mkdir holidaylandmark-docker-lab
cd holidaylandmark-docker-lab
mkdir trips, bookings, payments
```
Create these five files in VS Code, keeping the exact names:
```text
holidaylandmark-docker-lab/
├── Dockerfile
├── compose.yaml
├── trips/
│   └── index.php
├── bookings/
│   └── index.php
└── payments/
    └── index.php
```

**Step 4 - Write the three microservices**

`trips/index.php` returns sample trip details:
```php
<?php

header('Content-Type: application/json');

echo json_encode([
    'trip_id' => 42,
    'destination' => 'Jaipur',
    'available_seats' => 3,
]);
```

`payments/index.php` returns a sample price estimate:
```php
<?php

header('Content-Type: application/json');

echo json_encode([
    'amount' => 1500,
    'currency' => 'INR',
]);
```

`bookings/index.php` calls both services and combines their responses into a booking preview:
```php
<?php

header('Content-Type: application/json');

function getJson(string $url): array
{
    $context = stream_context_create(['http' => ['timeout' => 3]]);
    $body = @file_get_contents($url, false, $context);

    if ($body === false) {
        throw new RuntimeException('Could not reach ' . $url);
    }

    return json_decode($body, true, 512, JSON_THROW_ON_ERROR);
}

try {
    echo json_encode([
        'service' => 'bookings',
        'trip' => getJson('http://trips:8000'),
        'payment_estimate' => getJson('http://payments:8000'),
    ]);
} catch (RuntimeException | JsonException $exception) {
    http_response_code(502);
    echo json_encode(['error' => 'Trip or payment service unavailable']);
}
```

**Step 5 - Create the Dockerfile**

Paste this into `Dockerfile`. All three builds use the same PHP base image, and each build copies in its own service code:
```dockerfile
FROM php:8.4-cli

WORKDIR /app

ARG SERVICE
COPY ${SERVICE}/index.php /app/index.php

CMD ["php", "-S", "0.0.0.0:8000", "-t", "/app"]
```

**Step 6 - Create compose.yaml**
```yaml
services:
  trips:
    build:
      context: .
      args:
        SERVICE: trips
    ports:
      - "127.0.0.1:8081:8000"

  bookings:
    build:
      context: .
      args:
        SERVICE: bookings
    ports:
      - "127.0.0.1:8082:8000"

  payments:
    build:
      context: .
      args:
        SERVICE: payments
    ports:
      - "127.0.0.1:8083:8000"
```

**Step 7 - Build, run, and verify**

Run these from the folder containing `compose.yaml`:
```powershell
docker compose config
docker compose up -d --build
docker compose ps
```
Then test all three endpoints from PowerShell:
```powershell
curl.exe http://localhost:8081
curl.exe http://localhost:8082
curl.exe http://localhost:8083
```
Bookings on `localhost:8082` should return JSON with this content:
```json
{
  "service": "bookings",
  "trip": {
    "trip_id": 42,
    "destination": "Jaipur",
    "available_seats": 3
  },
  "payment_estimate": {
    "amount": 1500,
    "currency": "INR"
  }
}
```
Notice the two addresses. From Windows, you call Trips using `localhost:8081`. From the Bookings container, PHP calls Trips using `trips:8000`. Docker Compose makes each service reachable by its name on the shared network.

**Step 8 - Prove that the containers run independently**

Stop Payments and try Bookings again:
```powershell
docker compose stop payments
curl.exe -i http://localhost:8082
curl.exe -i http://localhost:8081
```
Expected result: Bookings returns 502 because Payments is unavailable. Trips still returns 200 because its container is running.

Start Payments again and verify recovery:
```powershell
docker compose start payments
curl.exe -i http://localhost:8082
```
Bookings should return 200 again. When you finish the lab, run `docker compose down` to remove the lab containers and their network.

**FAQ C.15** -- What is the difference between a container and containerization?

**Alternative definition (Container):** A container is a lightweight, standalone package of software that bundles an application's code along with everything it needs to run - such as libraries, dependencies, runtimes, and configuration files. Because everything is packed together, the app runs the same way on a developer's laptop, a test server, or in the cloud.
**Alternative definition (Containerization):** Containerization is a way to package an application along with its code, libraries, and dependencies into a single, isolated unit called a container so it runs consistently across any environment.

| Term | Simple meaning | HolidayLandmark example |
|---|---|---|
| Container | An instance of a container image. When started, it runs the app in an isolated environment. | The Bookings container runs your PHP booking service. |
| Containerization | The process of packaging an app and its dependencies into an image so it can run in containers. | Writing a `Dockerfile` and building an image for the Bookings service. |

**Easy to remember:** Containerization is the packaging process. The image is the package. The container is the instance created from that package.

**FAQ C.18** -- Assignment: build a Docker image and identify what goes inside it (a HolidayLandmark Trips API, with the Dockerfile commented to show where the code, runtime, libraries, dependencies, and configuration come from).

#### Assignment - Build a Docker image and identify what goes inside it

**Assignment question:** Create a small HolidayLandmark Trips API. Write a Dockerfile that shows, in comments, where the application code, libraries, dependencies, runtime, and configuration come from. Build the image, start a container, and verify that the API works.

**Definition:** Containerization is the process of packaging an application's code, runtime, libraries, and dependencies into a container image so it can run consistently in compatible environments. The container is the instance you create and start from that image.

#### Answer - step-by-step solution

This lab uses Python and Flask so you can see each piece in a small project.

**Step 1 - Create the project files**

Create a folder named `holidaylandmark-trips`. Inside it, create these four files:
```text
holidaylandmark-trips/
├── Dockerfile
├── app.py
├── requirements.txt
└── config.json
```

`app.py` - application code:
```python
import json
from flask import Flask

app = Flask(__name__)


@app.get("/trips")
def list_trips():
    with open("config.json", encoding="utf-8") as config_file:
        config = json.load(config_file)
    return {
        "service": config["service_name"],
        "trips": ["Jaipur City Tour"],
    }
```

`requirements.txt` - dependency list:
```text
Flask==3.1.2
```

`config.json` - application configuration:
```json
{
  "service_name": "HolidayLandmark Trips"
}
```

**Step 2 - Write the Dockerfile**
```dockerfile
# RUNTIME: The base image provides Python 3.12 to execute app.py.
# STANDARD LIBRARY: Python includes json, which app.py uses to read config.json.
FROM python:3.12-slim

# APPLICATION DIRECTORY: The app will run from /app inside the container.
WORKDIR /app

# DEPENDENCY LIST: requirements.txt declares the external packages the app needs.
COPY requirements.txt .

# EXTERNAL LIBRARY: pip installs Flask into the image.
# Flask is both a library the code imports and a dependency the app requires.
# pip also installs the packages that Flask itself depends on.
RUN pip install --no-cache-dir -r requirements.txt

# APPLICATION CODE: Copy the Trips API endpoint into the image.
COPY app.py .

# CONFIGURATION FILE: Copy the default service name used by the API.
COPY config.json .

# START COMMAND: When a container starts, Python runs Flask using app.py.
# Flask listens on port 8000 inside the container. This server is for the lab.
CMD ["python", "-m", "flask", "--app", "app:app", "run", "--host=0.0.0.0", "--port=8000"]
```

**Step 3 - Build the image**

From the project folder, run:
```powershell
docker build -t holidaylandmark-trips:1.0 .
docker image ls holidaylandmark-trips
```
Docker reads the Dockerfile and creates an image named `holidaylandmark-trips:1.0`. The image now contains Python, the installed packages, `app.py`, and `config.json`.

**Step 4 - Create and start a container from the image**
```powershell
docker run -d --name trips-demo -p 127.0.0.1:8081:8000 holidaylandmark-trips:1.0
docker ps
curl.exe http://127.0.0.1:8081/trips
```
Expected response:
```json
{
  "service": "HolidayLandmark Trips",
  "trips": ["Jaipur City Tour"]
}
```

**Step 5 - Prove that one image can run two containers**

Start another container from the same image, using a different port on your laptop:
```powershell
docker run -d --name trips-demo-2 -p 127.0.0.1:8082:8000 holidaylandmark-trips:1.0
docker ps
curl.exe http://127.0.0.1:8082/trips
```
You should see two running containers returning the same response. Both use port 8000 internally. You reach them from your laptop on ports 8081 and 8082.

**What you demonstrated:** The Dockerfile is the recipe. `docker build` packages the app into an image. Each `docker run` creates and starts a separate container from that image.

**FAQ C.17** -- Do you need a Docker image to create and run a new container? What if the image isn't available locally? And do you need an image or a Dockerfile to create and start a container?

1. **Do you need a Docker image to create and run a new container? What if the image isn't available locally?**
   Yes. By default, `docker run nginx:alpine` checks for the image locally. If it's missing, Docker tries to download it from a registry. If the download succeeds, Docker creates and starts the container.
2. **To create and start a Docker container, do you need an image or a Dockerfile?**
   You need an image. A Dockerfile is the recipe you use to build a custom image. If you already have the image or can download it, you can run it without a Dockerfile.

**Remember:** Dockerfile -> build -> image -> run -> container.

**FAQ C.16** -- What is the difference between containerization and container orchestration?

| Term | Simple meaning | HolidayLandmark example |
|---|---|---|
| Containerization | Packaging an app and its dependencies into an image so it can run in a container. | Use a `Dockerfile` to build separate images for Trips, Bookings, and Payments. |
| Container orchestration | Automating how containers are deployed, scaled, and kept running. | Use Kubernetes to run three copies of Bookings and replace a failed copy automatically. |

**In your Docker lab:** The `Dockerfile` describes how to package each service. `compose.yaml` describes how to run the three services together on one machine. Kubernetes can manage them across a cluster of machines.

**Easy to remember:** Containerization asks "How do I package this app?" Orchestration asks "How do I run and manage these containers together?"

### Q5. Compare Docker and Kubernetes. What problem does each one solve?

#### Quick summary

Docker and Kubernetes are tools. Containerization and orchestration are processes. A container is an instance created from an image.

| Term | What it means | HolidayLandmark example |
|---|---|---|
| Docker | A tool that can build images and create and run containers. | Run `docker build` to build the Trips image, then `docker run` to start a container from it. |
| Container | An isolated instance created from an image. When started, it runs the application. | The running Trips container serves the `/trips` endpoint. |
| Containerization | The process of packaging an application and its dependencies into a container image. | Package the Trips code, Python runtime, Flask library, and configuration into one image. |
| Kubernetes | A platform that manages containerized applications across a cluster. | Configure Kubernetes to run three copies of Trips. If a Pod is deleted, Kubernetes creates a replacement to restore the desired count. |
| Orchestration | The process of automating deployment, scaling, networking, and recovery for containerized applications. | Keep the desired number of Trips, Bookings, and Payments instances running as demand changes or failures occur. |

#### Docker

**Definition:** A platform to package an application with all its dependencies into a portable image, and run it as a lightweight, isolated container.
**Example:** "It works on my machine" problem solved - the same Docker image runs identically on a laptop, a test server, and production.

**Key pieces:** Dockerfile (recipe to build an image) -> Image (built,
read-only template) -> Container (a running instance of an image).

# Dockerfile example
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]

docker build -t myapp:1.0 .      # build image
docker run -p 8000:8000 myapp:1.0   # run container

#### Kubernetes (K8s)

**Definition:** A container ORCHESTRATION platform that automatically deploys, scales, heals, and manages many containers across a cluster of machines.
**Example:** An e-commerce site runs 50 container replicas across 10 servers; if one container crashes or a server dies, Kubernetes automatically starts replacements elsewhere.

```text
   Core objects:
   Object      | What it does
   ------------+---------------------------------------------------------
   Pod         | Smallest deployable unit - one or more tightly coupled
               | containers sharing network/storage
   Deployment  | Declares how many replicas of a pod to keep running;
               | handles rolling updates and rollbacks
   Service     | Stable network endpoint (and load balancing) in front of
               | a changing set of pods
   Ingress     | Routes external HTTP(S) traffic into services
   ReplicaSet  | Ensures the desired number of pod copies are always running
   Node        | A worker machine (VM or physical) in the cluster
```

Why we need Kubernetes even though we have Docker:
```text
   Problem Docker alone does NOT solve      | How Kubernetes solves it
   ------------------------------------------+-------------------------------
   What if a container crashes?             | Auto-restarts it (self-healing)
   How to run 50 copies across many servers?| Deployment + ReplicaSet manages it
   How to add more copies during high load? | Horizontal Pod Autoscaler
   How to route traffic to healthy copies   | Service + readiness/liveness
   only?                                    | probes
   How to update without downtime?          | Rolling updates / rollback
   How to find a server with free capacity? | Scheduler places pods automatically
```

Interview one-liner: "Docker packages and runs a single application
consistently; Kubernetes orchestrates many containers across many
machines - scaling, healing, and updating them automatically. You rarely
need Kubernetes for one container, but almost always need it for a
production microservices fleet."

##### Q5 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ C.9** -- How do Docker and Kubernetes BOTH fit under the "containerization" concept? Define containerization in simple terms, and explain it the way I think about it - containerization is like a CLASS, Docker is the tool, and a container is like an OBJECT.

#### The three layers - concept, tool, orchestrator

**Definition:** Containerization is the TECHNIQUE. Docker is a TOOL that helps you package and run containers using that technique. Kubernetes is an ORCHESTRATOR that manages many containerized applications across a cluster of machines. Neither Docker nor Kubernetes IS containerization - they are both things built to work WITH it.
**Simple:** Containerization = the idea. Docker = how you build and run one container. Kubernetes = how you manage many containers across many servers.

```text
   Concept           | What problem it solves                  | Laravel example
   -------------------+--------------------------------------------+---------------------------------
   Containerization   | Keeps an app and its dependencies together | Package Laravel, PHP, PHP
                      | so it runs in a CONSISTENT environment      | extensions, and Composer
                      | everywhere. Containers share the Linux      | dependencies together in one
                      | kernel of the machine they run on.          | container image.
   Docker             | Gives developers the tools to BUILD an     | Build your Laravel image on
                      | image and START a container from it.       | your laptop, then run the
                      |                                              | same image on an Ubuntu EC2
                      |                                              | instance - identical behaviour.
   Kubernetes         | Keeps deployed applications running as     | Ask for three Laravel replicas.
                      | requested - schedules workloads across      | If a node fails and another
                      | cluster nodes, replaces failed Pods, and     | suitable node is available,
                      | manages scaling and rolling updates.         | Kubernetes starts replacement
                      |                                              | Pods there automatically.
```

#### How Docker and Kubernetes actually work together

Step 1 - Build and test with Docker (from your Laravel project
directory, assuming a Dockerfile and an HTTP server listening on port
80 inside the image):

docker build -t laravel-app:v1 .
docker run --rm -p 8080:80 laravel-app:v1

Open http://localhost:8080 - Docker started ONE container from your
image, on your own machine.

Step 2 - Deploy the SAME image with Kubernetes. Tag and push the image
to a registry your cluster can reach, then ask Kubernetes to run three
replicas:

kubectl create deployment laravel --image=REGISTRY/laravel-app:v1 --replicas=3
kubectl get pods -o wide

Replace REGISTRY with your registry address. `kubectl get pods -o
wide` shows which NODE runs each Pod - a Pod is the unit Kubernetes
schedules, and it contains one or more containers.

**Where the kernel fits:** Kubernetes can use a runtime such as
containerd to run an image that was built with Docker - the image
format is shared, only the thing that STARTS it differs. Each
container shares the Linux kernel of its OWN node. If those nodes are
EC2 VMs (see Q4/FAQ C.8), each node has its own guest kernel, and
AWS's hypervisor manages the VMs underneath those nodes.

When to stop at Docker vs reach for Kubernetes : for a single Ubuntu
EC2 server running Laravel, a queue worker, and Redis together, Docker
Compose can run those services on that one machine. The moment you
need the SAME application spread across multiple servers, with
automatic replacement of failed copies and rolling updates, that
cross-machine coordination problem is exactly what Kubernetes solves.

#### Containerization, defined simply

**Definition:** Containerization means packaging an app together with the software it needs, so it runs in the SAME setup on your laptop and on a server.
**Example:** You package Laravel, PHP, and the required PHP extensions into a container image. When Docker runs that image, the running instance is called a container - it has its own app files and libraries, but uses the Linux kernel of whichever machine is running it.

#### The class / object analogy (containerization through an OOP lens)

**Definition:** Containerization as a PARADIGM maps onto OOP as a paradigm; a Docker image maps onto a CLASS (the blueprint); a running container maps onto an OBJECT (one instance created from that blueprint); and Docker itself is the TOOL/runtime that lets you both define the blueprint and instantiate objects from it - the same way a programming language's compiler/runtime lets you define a class and then create objects from it.
**Simple:** Containerization is the idea of "define once, instantiate many, each isolated." OOP is the same idea for code. Docker image = class. Container = object. Docker = the tool that compiles the class and runs `new`.

```text
   OOP concept                  | Containerization equivalent
   -------------------------------+------------------------------------------
   Class (blueprint, written      | Docker IMAGE (Dockerfile -> built,
   once, e.g. `class LaravelApp`) | read-only template: app code + PHP +
                                  | dependencies, built once)
   `new LaravelApp()` (creates    | `docker run laravel-app:v1` (creates
   one object from the class)    | one CONTAINER from the image)
   Many objects from one class,  | Many containers from one image, each
   each with its own state       | with its own filesystem layer and
                                  | process, but identical starting code
   The language runtime that     | DOCKER - the tool that builds images
   compiles/loads classes and    | (defines the "class") and runs
   runs `new` to create objects  | containers from them (does the "new")
   Multiple objects sharing the  | Multiple containers sharing the HOST
   same underlying process/heap  | machine's Linux kernel, even though
   memory space (in some runtimes)| each has its own isolated view of
                                  | files and processes
```

Where Kubernetes fits in this analogy : if Docker is "new" for one
object at a time, Kubernetes is the part of your program that decides
HOW MANY objects to keep alive at once, recreates one if it gets
garbage-collected unexpectedly (a crashed Pod), and spreads them across
several machines instead of one process's memory - a job no single
`new` call was ever meant to do by itself.

Interview one-liner: "Containerization is the general technique -
package an app with its dependencies so it runs the same everywhere.
Docker is the tool that implements it for one container: build an
image, run a container from it. Kubernetes is the orchestrator that
manages many of those containers across a cluster - scheduling them,
replacing failed ones, and scaling. If I think of it like OOP, a
Docker image is the class, a container is an object created from that
class, Docker is the runtime that builds classes and runs `new`, and
Kubernetes is the layer deciding how many objects to keep alive, where,
and what to do when one disappears unexpectedly."

### Q6. Explain horizontal vs vertical scaling, and elasticity vs scalability.

#### Vertical scaling (scale up)

**Definition:** Adding more power (CPU, RAM) to the SAME existing machine.
**Example:** Upgrading a database server from 8 GB to 64 GB RAM.
**Limit:** There is a hardware ceiling, and it usually needs downtime.

#### Horizontal scaling (scale out)

**Definition:** Adding MORE machines/instances and distributing load across them (usually via a load balancer).
**Example:** Adding 5 more web servers behind a load balancer during a flash sale.
**Advantage:** Near-unlimited scale, no single point of failure, but the application must be designed to run statelessly across many instances.

Table:
```text
   Aspect          | Vertical scaling         | Horizontal scaling
   ----------------+---------------------------+-----------------------------
   How             | Bigger machine            | More machines
   Limit           | Hardware ceiling          | Practically unlimited
   Downtime        | Often needed (reboot)     | Usually none (rolling add)
   Cost pattern    | Jumps in big steps         | Scales smoothly, pay per unit
   App requirement | None (works as-is)        | App should be stateless
   Cloud fit       | Resize an EC2 instance type| Auto Scaling Group / K8s HPA
```

#### Scalability vs Elasticity

**Scalability:** The SYSTEM's ability to handle growing load by adding resources - a design property, usually planned.
**Elasticity:** How QUICKLY and AUTOMATICALLY resources are added or removed to match demand that goes up and down - a cloud operational property.
**Example:** A system that CAN scale to 10x traffic is scalable; a system that automatically adds servers at 9 AM and removes them at 9 PM (daily traffic pattern) without a human touching it is elastic.

Interview one-liner: "Scalability is whether the system CAN grow;
elasticity is whether it grows and shrinks AUTOMATICALLY and quickly to
match real-time demand - cloud's pay-as-you-go model depends on
elasticity, not just scalability."

### Q7. Explain load balancing - what it does, common algorithms, and where it sits in a cloud architecture.

#### Load balancer

**Definition:** A component that distributes incoming traffic across multiple backend servers, so no single server is overwhelmed and failed servers are skipped.
**Example:** A receptionist directing customers to whichever bank counter is free, instead of everyone queuing at counter 1.

```text
   Common algorithms:
   Algorithm            | How it decides                          | Good for
   ----------------------+------------------------------------------+------------------
   Round robin           | Sends requests to servers in turn, cyclic | Equal-capacity
                          |                                           | servers
   Least connections     | Sends to the server with fewest active   | Long-lived,
                          | connections                               | uneven requests
   Weighted round robin  | Round robin but bigger servers get a      | Mixed-capacity
                          | higher share                              | servers
   IP hash / consistent  | Same client always goes to the same       | Session stickiness,
   hashing               | server (based on client IP/key)           | caching locality
   Least response time   | Sends to the server answering fastest     | Latency-sensitive
                          | right now                                 | apps
```

Where it sits (typical web architecture):

```text
     Client --> DNS --> Load Balancer --> [Server1, Server2, Server3] --> Database
                              |
                        Health checks (removes unhealthy servers automatically)
```

#### Types of load balancers

```text
   Type                    | What it routes on                          | Example
   -------------------------+-----------------------------------------------+------------------------------------------
   Layer 4 (transport)     | IP address and port only - no visibility     | AWS Network Load Balancer (NLB) - very
                            | into HTTP content                            | fast, ultra-low latency, millions of
                            |                                               | requests/sec (payments, gaming, TCP/UDP)
   Layer 7 (application)   | HTTP method, path, headers, cookies -        | AWS Application Load Balancer (ALB),
                            | "smart" content-based routing                | NGINX - route /api to one service and
                            |                                               | /images to another
   DNS-based               | Resolves a domain name to different IPs,     | AWS Route 53 - sends users to the
                            | often per region/health                       | nearest healthy Region/data center
   Global server load      | Balances traffic across multiple data        | Azure Traffic Manager, Google Cloud
   balancing (GSLB)        | centers/regions, not just servers in one      | Load Balancing - disaster recovery,
                            | location                                      | multi-region failover
   Hardware load balancer  | A dedicated physical appliance                | F5 BIG-IP - on-prem data centers,
                            |                                               | before cloud-native options existed
   Software/cloud-native   | Runs as software, scales elastically with     | AWS ELB family, NGINX, HAProxy,
   load balancer           | no physical appliance to manage               | Kubernetes Service/Ingress
```

**Simple way to remember:** Layer 4 looks only at the "envelope" (IP/port); Layer 7 opens the "letter" and reads what's inside (path/headers) to route smarter. DNS-based and GSLB operate one level up - choosing WHICH data center/region to send a client to, before that region's own L4/L7 load balancer takes over.

#### Advantages of load balancing

- **High availability** - traffic is automatically routed away from unhealthy/failed servers via health checks, so one server crashing doesn't take the whole app down.
- **Horizontal scalability** - new servers can be added behind the load balancer and start receiving traffic immediately, with no change needed on the client side.
- **No single point of failure** - clients never talk to one fixed server directly; load balancers themselves are typically deployed in a redundant/highly-available pair.
- **Better performance and lower latency** - algorithms like least connections or least response time send each request to whichever server can serve it fastest right now.
- **Efficient resource utilization** - work is spread evenly so no single server is overloaded while others sit idle.
- **Seamless maintenance/deployments** - a server can be drained of traffic and taken out for patching/updates without users noticing, then added back.
- **Security** - a load balancer (especially Layer 7) can absorb/filter some malicious traffic (e.g. basic DDoS mitigation, SSL termination) before it reaches backend servers.

Interview one-liner: "A load balancer spreads traffic across healthy
backend instances using an algorithm like round robin or least
connections, enabling horizontal scaling and removing a single point of
failure - it is the piece that makes auto-scaling actually usable."

### Q8. Explain auto-scaling, high availability, and fault tolerance with real-life examples. How do they work together?

#### Auto-scaling

**Definition:** Automatically adding or removing server instances based on real-time metrics (CPU, request count, queue length) to match demand.
**Example:** AWS Auto Scaling Group adds 2 more EC2 instances when average CPU > 70% for 5 minutes, and removes them when load drops - like a restaurant calling in extra staff only during the lunch rush.

#### High availability (HA)

**Definition:** Designing a system to stay up and serving users with minimal downtime, usually by removing single points of failure (multiple instances, multiple zones).
**Example:** Running app servers across 3 Availability Zones, so one data-centre outage does not take the app down.

#### Fault tolerance

**Definition:** The system continues to operate CORRECTLY even when a component fails, usually via redundancy and automatic failover - a stronger guarantee than HA (which allows brief disruption).
**Example:** A database with synchronous replication to a standby - if the primary dies, the standby takes over with zero data loss.

How they work together (a typical resilient cloud setup):
1. Multiple instances across multiple Availability Zones (HA).
2. Load balancer health checks detect and route around a failed instance (fault tolerance for compute).
3. Auto-scaling replaces the failed instance and/or adds capacity for load (elasticity).
4. Database replication/failover keeps data available (fault tolerance for data).

```text
   Availability number           | Downtime per year  | Common term
   -------------------------------+---------------------+----------------
   99%  ("two nines")             | ~3.65 days          | Basic
   99.9% ("three nines")          | ~8.76 hours         | Standard SLA
   99.99% ("four nines")          | ~52.6 minutes        | High availability
   99.999% ("five nines")         | ~5.26 minutes        | Mission-critical
```

Interview one-liner: "Auto-scaling matches capacity to demand, high
availability removes single points of failure across zones, and fault
tolerance keeps the system CORRECT through a failure via redundancy and
failover - together they are how cloud systems survive both load spikes
and hardware failures without a human in the loop."

##### Q8 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ C.2** -- What is the difference between Availability Zones and Regions? Why does this matter for designing a highly available system?

#### Region

**Definition:** A separate geographic area (e.g. "ap-south-1" = Mumbai) containing multiple, isolated data centres - regions are far apart (hundreds/thousands of km) to survive even a region-wide disaster (earthquake, big power grid failure).

#### Availability Zone (AZ)

**Definition:** One or more discrete, physically separate data centres WITHIN a region, each with independent power, cooling, and networking, but connected to other AZs in the same region by low-latency links.
**Example:** Mumbai region might have 3 AZs - each a separate building with its own power supply, but close enough (same city area) for fast replication between them.

Why it matters for HA design:
- Spreading servers across MULTIPLE AZs in the same region protects against a single data-centre failure (power outage, fire) while keeping latency low between them (good for a replicated database).
- Spreading across MULTIPLE REGIONS protects against a disaster that takes out an entire region/city, and lets you serve users closer to their location globally - but cross-region replication has higher latency and is more complex (used for disaster recovery / global apps, not every app needs it).

Typical setup: a production web app runs across 3 AZs within one region
(handles data-centre failure, cheap and fast) and ONLY adds a second
region if it needs disaster recovery or must serve users on another
continent with low latency.

Interview one-liner: "AZs are separate data centres within one region
for low-latency high availability; regions are far-apart geographic
areas for disaster recovery and global reach - most apps need multi-AZ,
only apps with strict DR or global-latency requirements need multi-region."

### Q9. Explain the CAP theorem. How does it relate to the choice of cloud databases?

#### CAP theorem

**Definition:** In a distributed system, during a network PARTITION, you can guarantee at most TWO of the three: Consistency, Availability, Partition tolerance - you cannot have all three at once.
**C - Consistency:** Every read gets the latest write (or an error).
**A - Availability:** Every request gets a (non-error) response, even if not the latest data.
**P - Partition tolerance:** The system keeps working even if network messages between nodes are lost/delayed.

Note: Partition tolerance is basically mandatory for any real
distributed/cloud system (networks DO fail), so in practice the real
choice during a partition is between C and A -> "CP" or "AP".

#### CP systems (Consistency + Partition tolerance)

**Definition:** During a partition, the system refuses some requests to guarantee correct, up-to-date data.
**Example:** A banking ledger (MongoDB in strong-consistency config, HBase, Zookeeper) - better to show an error than show a wrong balance.

#### AP systems (Availability + Partition tolerance)

**Definition:** During a partition, the system keeps responding, but data may be briefly stale (eventual consistency).
**Example:** Amazon DynamoDB, Cassandra, a shopping cart service - better to show a slightly stale product count than show an error page.

```text
   Table:
   System type | Example DBs                 | Behaviour during partition
   ------------+-------------------------------+-----------------------------------
   CP          | Zookeeper, HBase, etcd        | Rejects/delays requests to stay
               |                               | correct
   AP          | Cassandra, DynamoDB, Riak     | Keeps answering, data may be
               |                               | stale briefly (eventual
               |                               | consistency)
   (CA only exists when there's no partition at all - a single-node system,
   not really "distributed".)
```

Interview one-liner: "CAP says you can't have perfect consistency and
availability during a network partition - cloud databases pick a side:
strongly consistent systems like Zookeeper favour correctness over
uptime (CP), while systems like DynamoDB/Cassandra favour uptime with
eventual consistency (AP), which fits high-scale web/mobile apps."

### Q10. Explain serverless computing / Function as a Service (FaaS). What are its pros, cons, and the "cold start" problem?

#### Serverless computing

**Definition:** Running code without provisioning or managing any server - you just upload a function, the cloud provider runs it on demand and bills per execution, scaling to zero when idle.
**Example:** AWS Lambda, Azure Functions, Google Cloud Functions - like calling a cab only when you need a ride, instead of owning a car that sits idle.
(Note: there IS a server underneath - "serverless" means YOU don't
manage it.)

```text
   Typical trigger-based flow:
     Event (HTTP request / file upload to S3 / message on a queue)
        --> triggers Lambda function
        --> function runs, returns result, then shuts down.
```

# AWS Lambda example (Python)
def lambda_handler(event, context): name = event.get("queryStringParameters", {}).get("name", "world") return {"statusCode": 200, "body": f"Hello, {name}!"}

Pros:
- No server management; auto-scales from 0 to thousands of requests.
- Pay only for actual execution time (per millisecond), not idle time.
- Fast to build small, event-driven pieces (image resize on upload, scheduled cleanup jobs, API backends).

Cons:
- Cold start: the first request after idle time is slow (provider has to initialize a new execution environment).
- Execution time limits (e.g. Lambda max 15 minutes) - not for long batch jobs.
- Harder to debug/monitor distributed functions; vendor lock-in risk.
- Not cost-effective for constantly busy, predictable workloads (an always-on EC2/container can be cheaper there).

#### Cold start

**Definition:** The delay caused when a function has not been invoked recently and the provider must spin up a new runtime environment (download code, start the language runtime) before executing it.
**Example:** A food delivery API that is barely used at 3 AM responds slowly to the first request of the morning, then stays fast for subsequent requests while the environment is "warm".
Mitigations: Keep functions small, use lighter runtimes, "provisioned
concurrency" (Lambda keeps some instances pre-warmed), or a scheduled
"ping" to keep it warm.

Interview one-liner: "Serverless/FaaS removes server management and
scales automatically with pay-per-execution billing, which is great for
spiky, event-driven workloads - but cold starts and execution-time limits
make it a poor fit for constantly busy or long-running jobs, where
containers or VMs are more predictable and cheaper."

##### Q10 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ C.1** -- As a developer, when do we actually choose VM vs container vs serverless for deploying something? Give a decision table.

#### The real decision (connects Q4, Q5, Q10 together)

**Definition:** The choice depends on how long the workload runs, how predictable the traffic is, and how much control over the OS/runtime is needed.
**Simple:** Long-running and need OS control -> VM. Many small services needing fast scaling and consistency -> containers (+ Kubernetes). Short, event-driven, spiky -> serverless.

```text
   Decision table:
   Scenario                                   | Use         | Reason
   --------------------------------------------+-------------+--------------------------------
   Need full OS control / legacy software      | VM          | Only option that gives full OS
   that needs a specific OS version            |             | access
   Running many independent microservices      | Containers +| Fast startup, consistent envs,
   that need fast, consistent scaling           | Kubernetes  | orchestration handles healing
   Short bursts of work triggered by events     | Serverless  | No idle cost, scales to 0,
   (image resize, webhook, scheduled job)       | (FaaS)      | pay only per invocation
   Always-on, predictable, steady traffic       | VM or       | Reserved Instance pricing is
   (24/7 core service)                          | Containers  | cheapest for steady load
   Workload runs longer than ~15 minutes        | VM/         | Most FaaS platforms cap max
                                                 | Containers  | execution duration
   Need custom kernel modules / GPU drivers /   | VM          | Containers share host kernel,
   very specific low-level OS tuning            |             | can't change it per-container
   Unpredictable traffic spikes, cost-sensitive | Serverless  | Auto-scales instantly, no
                                                 | or K8s HPA  | wasted idle capacity
```

Interview one-liner: "I pick based on duration and predictability of the
workload and how much OS control I need - VMs for full control or
steady long-running work, containers with Kubernetes for a fleet of
microservices that need fast, consistent scaling, and serverless for
short, spiky, event-driven work where I don't want to pay for idle time."

### Q11. Explain cloud storage types - object, block, and file storage - with examples.

#### Object storage

**Definition:** Stores data as independent OBJECTS (data + metadata + a unique key) in a flat namespace, accessed over HTTP APIs - not mounted like a drive.
**Example:** AWS S3, Azure Blob Storage, Google Cloud Storage - used for images, videos, backups, static website files, data lake storage. Virtually unlimited and very cheap, but not meant for frequent small in-place edits.

#### Block storage

**Definition:** Stores data in fixed-size BLOCKS, attached to a single VM like a raw hard disk; the OS formats it with a file system.
**Example:** AWS EBS, Azure Managed Disks - used as the boot disk or database disk of a VM. Fast, low-latency, but typically attached to only one VM at a time.

#### File storage

**Definition:** A shared file system (with folders/files) that MULTIPLE VMs can mount and access at the same time over a network protocol (NFS/SMB).
**Example:** AWS EFS, Azure Files - used for shared application data, content management systems, home directories across many servers.

```text
   Comparison table:
   Type   | Unit        | Access            | Shared across VMs? | Example use
   -------+-------------+--------------------+---------------------+---------------------
   Object | Object (key)| HTTP API (REST)    | Yes (many readers)  | Images, backups,
          |             |                    |                     | logs, data lakes
   Block  | Fixed blocks| Mounted as a disk  | No (one VM, usually)| Database/boot disk
   File   | Files/folders| Network file share| Yes                 | Shared app content,
          |             |  (NFS/SMB)          |                    | home directories
```

Interview one-liner: "Use block storage for a single VM's fast disk
(like a database), file storage when multiple VMs need a shared
folder, and object storage for huge amounts of unstructured data like
images, backups, and logs accessed over HTTP."

### Q12. Explain a CDN (Content Delivery Network) and how it reduces latency.

#### CDN

**Definition:** A globally distributed network of "edge" servers that cache and serve content (images, videos, static files, sometimes dynamic content) from a location PHYSICALLY CLOSE to the user, instead of from the origin server every time.
**Example:** CloudFront, Cloudflare, Akamai - a user in Mumbai watching a video gets it from an edge server in Mumbai, not from the origin server in the US.

Without a CDN: User (India) ----------------------------> Origin server (USA) high latency, every request

With a CDN: User (India) --> Nearest Edge server (India, cached copy) --> (origin only on cache miss)

Why it reduces latency and load:
- Shorter physical distance -> lower network round-trip time.
- Cached content means most requests never reach the origin server at all, reducing origin load and bandwidth cost.
- Many CDNs also provide DDoS protection and TLS termination at the edge.

Cache behaviour: first request from a region = cache MISS (fetched from
origin, then stored at the edge); later requests = cache HIT (served
instantly from the edge) until the TTL expires or the file changes.

Interview one-liner: "A CDN pushes a cached copy of your content to
edge locations near your users, cutting latency and origin load - it's
the standard way to serve static assets (and increasingly video/API
responses) at global scale."

### Q13. Explain cloud security basics - the shared responsibility model, IAM, and encryption at rest vs in transit.

#### Shared responsibility model

**Definition:** Cloud security is split between the PROVIDER (security OF the cloud - physical data centres, hypervisor, network infrastructure) and the CUSTOMER (security IN the cloud - their data, access control, OS patching depending on the service model, configuration).
**Example:** AWS secures the physical data centre and the hypervisor; YOU are responsible for not leaving an S3 bucket public, or for patching your EC2 instance's OS.

Responsibility shifts with the service model:
```text
   Model | Provider secures                 | Customer secures
   ------+-----------------------------------+-------------------------------------
   IaaS  | Hardware, hypervisor, network     | OS, patches, app, data, IAM, firewall
   PaaS  | + Runtime, OS                     | App code, data, IAM, access config
   SaaS  | + Application itself              | Data, user access, configuration
```

#### IAM (Identity and Access Management)

**Definition:** Controls WHO (identity) can do WHAT (permissions) on WHICH resource, following the principle of least privilege.
**Example:** An IAM policy that lets a reporting service only READ from one S3 bucket, nothing else - so even if it's compromised, the damage is limited.

# AWS IAM policy example (least privilege)
{ "Effect": "Allow", "Action": ["s3:GetObject"], "Resource": "arn:aws:s3:::reports-bucket/*"
}

#### Encryption at rest vs in transit

**At rest:** Data is encrypted while STORED on disk (S3 server-side encryption, EBS encryption) - protects against someone stealing the physical/backup disk.
**In transit:** Data is encrypted while MOVING over the network (TLS/HTTPS)
- protects against someone eavesdropping on the connection.
**Example:** A payment app encrypts card data in its database (at rest) AND uses HTTPS for every API call (in transit) - both are needed, one does not replace the other.

Interview one-liner: "Cloud security is shared - the provider secures
the infrastructure, I secure my configuration, data, and access. I apply
least-privilege IAM policies, and encrypt data both at rest and in
transit so a single stolen disk or intercepted connection isn't enough
to expose data."

### Q14. Explain multi-tenancy and cloud-native design (12-factor apps, microservices).

#### Multi-tenancy

**Definition:** Multiple customers (tenants) share the same physical infrastructure/application instance, while their data and configuration stay logically isolated.
**Example:** Salesforce runs one application serving thousands of companies; each company's data is isolated by tenant ID, not by separate physical servers.

#### Cloud-native application

**Definition:** An application DESIGNED for the cloud from the start - stateless, horizontally scalable, packaged in containers, deployed independently, resilient to instance failure - rather than a traditional app just "lifted" onto a VM.
**Example:** Netflix's microservices, each independently deployable and scalable, versus a single giant monolith moved as-is onto a cloud VM.

#### The 12-factor app (key ideas, commonly asked)

```text
   Factor                | What it means (short)
   ------------------------+----------------------------------------------------
   Codebase                | One codebase tracked in version control per app
   Config                  | Store config (DB URL, secrets) in environment
                           | variables, not hard-coded in code
   Dependencies            | Explicitly declare them (requirements.txt,
                           | package.json); never rely on what's "already there"
   Stateless processes     | The app itself keeps no session state in memory;
                           | state goes in a database/cache (Redis), so any
                           | instance can serve any request
   Port binding            | The app is self-contained and exposes a port,
                           | not dependent on a specific web server
   Disposability           | Fast startup, graceful shutdown - any instance
                           | can be killed and restarted anytime
   Logs                    | Write logs as an event stream to stdout; let the
                           | platform collect/route them, not manage log files
```

Why "stateless" matters most for cloud (frequently asked follow-up):
If a server stores a user's session/cart IN ITS OWN MEMORY, a load
balancer sending the next request to a DIFFERENT instance (or that
instance being auto-scaled down) loses the session. Keeping state in a
shared store (Redis/DB) lets any instance handle any request -
this is what makes horizontal scaling and auto-scaling actually work.

Interview one-liner: "Multi-tenancy lets one application instance safely
serve many customers; cloud-native / 12-factor design - especially
keeping processes stateless and config externalized - is what actually
lets that application be horizontally scaled, auto-scaled, and healed by
the platform without losing user data."

##### Q14 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ C.3** -- While coding an application for the cloud, what precautions should a developer actually take (so it scales and survives failures)?

#### Why this is asked

**Definition:** Cloud infrastructure (auto-scaling, load balancers, failover) can only help an application that is WRITTEN to cooperate with it - badly written code breaks even on perfect infrastructure.
**Simple:** The cloud can restart, scale, and reroute around your code
- but only if your code doesn't assume it's the only copy,
running forever, on one fixed machine.

```text
   Checklist:
   Area                   | Precaution                                  | Why
   ------------------------+-----------------------------------------------+------------------------------
   Session/state           | Store session/cart data in Redis/DB, not in | Any instance can serve any
                           | the instance's own memory                   | request; instance can be killed
   Configuration           | Read config/secrets from environment        | Same image/code runs in dev,
                           | variables or a secrets manager, never       | staging, prod without rebuilding
                           | hard-code                                   |
   Health checks           | Expose a /health endpoint the load balancer | Lets LB/K8s detect and route
                           | can poll                                    | around a broken instance
   Graceful shutdown        | Handle SIGTERM - finish in-flight requests,| Auto-scaling/deploys kill
                           | close DB connections, then exit             | instances routinely; abrupt kill
                           |                                               | drops requests/corrupts state
   Idempotency              | Design write APIs (e.g. "create order") to | Clients/load balancers retry on
                           | be safe to retry (idempotency keys)         | timeouts; retries must not double-
                           |                                               | charge or double-create
   Retries with backoff     | Retry failed calls to other services with  | A momentary blip shouldn't fail
                           | exponential backoff, not instantly/forever  | the whole request; avoids retry
                           |                                               | storms that worsen an outage
   Logging                  | Log structured events to stdout, not to a  | Platform collects/ships logs;
                           | local file                                  | local files vanish with the instance
   Timeouts & circuit        | Set timeouts on every network call; use a  | Prevents one slow dependency from
   breakers                 | circuit breaker to stop calling a failing  | hanging/cascading through the
                           | dependency repeatedly                       | whole system
   Database connections     | Use connection pooling, and keep pool size | Many auto-scaled instances x many
                           | sane per instance                           | connections each can exhaust the
                           |                                               | database's connection limit
   Resource cleanup         | Close files/connections/locks ("with"      | Leaks compound quickly across many
                           | blocks); avoid unbounded in-memory caches   | auto-scaled, long-running instances
```

# Example: idempotency key pattern for a "create order" API
def create_order(request): idempotency_key = request.headers["Idempotency-Key"] existing = db.find_order_by_key(idempotency_key) if existing: return existing                      # safe to retry order = db.insert_order(request.body, idempotency_key) return order

Interview one-liner: "Cloud infrastructure gives you scaling and
failover for free, but only if the app is stateless, reads config
externally, exposes health checks, shuts down gracefully, and makes its
write APIs idempotent with sane timeouts and retries - otherwise
auto-scaling and failover just multiply or expose the same bugs faster."

### Q15. Explain SLA, availability percentages, RTO/RPO, and disaster recovery strategies.

#### SLA (Service Level Agreement)

**Definition:** A contractual promise of a service's performance, usually stated as an availability percentage, with penalties (credits) if the provider misses it.
**Example:** AWS S3 SLA promises 99.9% monthly availability; if it's breached, customers get service credits.

#### RTO and RPO (disaster recovery planning)

RTO (Recovery Time Objective) : How long can the system be DOWN before it must be back up? (a time duration)
RPO (Recovery Point Objective): How much DATA can we afford to lose, measured in time since the last good backup/replication?
**Example:** RTO = 1 hour, RPO = 5 minutes for an e-commerce order system means: after a disaster, be back online within 1 hour, and lose at most 5 minutes of orders.

```text
   Disaster recovery (DR) strategies, from cheapest/slowest to
   costliest/fastest:
   Strategy        | Idea                                        | RTO      | Cost
   -----------------+----------------------------------------------+----------+--------
   Backup & restore | Periodic backups stored (often off-site);    | Hours-   | Lowest
                    | restore everything from scratch on disaster  | Days     |
   Pilot light      | Minimal core (e.g. database) always running  | ~10s of  | Low
                    | in DR region; rest is started up on disaster | minutes  |
   Warm standby     | A smaller, always-running scaled-down copy   | Minutes  | Medium
                    | of the full system in another region; scaled|          |
                    | up on disaster                               |          |
   Multi-site /     | Full production capacity running in two or   | Seconds  | Highest
   active-active    | more regions simultaneously, traffic shifts  |          |
                    | away from the failed region instantly        |          |
```

Interview one-liner: "RTO tells you how fast you must recover, RPO tells
you how much data loss is acceptable - together they decide which DR
strategy (cold backup vs warm standby vs active-active) is worth the
cost, and the SLA is the promise around all of this."

### Q16. Explain cloud cost models - CapEx vs OpEx, on-demand vs reserved vs spot instances.

#### CapEx vs OpEx

CapEx (Capital Expenditure) : Large upfront investment in owned hardware (traditional data centre) - depreciates over years.
OpEx (Operational Expenditure) : Ongoing, pay-as-you-go spending - the cloud model; you expense what you use each month.
**Example:** Buying your own servers = CapEx (big upfront cost, fixed capacity); renting AWS EC2 = OpEx (no upfront cost, flexible, scales with the bill).

#### Pricing/purchase options for compute

```text
   Option            | How it works                                | Price  | Best for
   -------------------+-----------------------------------------------+--------+------------------------
   On-demand          | Pay per hour/second, no commitment           | Highest| Unpredictable, short-term,
                      |                                               |        | spiky workloads
   Reserved Instance  | Commit to 1 or 3 years for a big discount    | Lower  | Steady, predictable,
   / Savings Plan     | (~40-70% off)                                 |        | always-on workloads
   Spot Instance      | Bid for the provider's UNUSED capacity;      | Lowest | Fault-tolerant, flexible
                      | can be reclaimed/terminated with short notice|        | batch jobs, big-data
                      |                                               |        | processing, CI/CD runners
```

Example scenario: A company's steady web servers run on Reserved
Instances (predictable, 24/7), the burst capacity during a sale runs
On-demand, and its nightly video-encoding batch job runs on Spot
Instances (cheap, and okay if interrupted and retried).

Interview one-liner: "Cloud shifts spend from CapEx to OpEx - you pay for
what you use. Within that, reserved/savings plans are for predictable
steady-state load, on-demand for unpredictable or short-term needs, and
spot instances for cheap, interruption-tolerant batch workloads."

### Q17. Explain cloud migration strategies (the "6 R's") and hybrid/multi-cloud.

#### Cloud migration - the 6 R's

```text
   Strategy    | What it means                                      | Effort
   ------------+------------------------------------------------------+--------
   Rehost      | "Lift and shift" - move the app to the cloud as-is, | Low
   ("lift and  | on a VM, with minimal changes                       |
    shift")    |                                                      |
   Replatform  | Small optimisations during the move (e.g. move to a | Medium
   ("lift,     | managed database) without rearchitecting the app    |
    tinker,    |                                                      |
    shift")    |                                                      |
   Repurchase  | Replace with a SaaS product (e.g. move from an      | Low-Med
               | on-prem CRM to Salesforce)                           |
   Refactor /  | Rearchitect the app to be cloud-native (e.g. break a | High
   Re-architect| monolith into microservices, use serverless)        |
   Retire      | Decommission applications no longer needed           | -
   Retain      | Keep some systems on-prem (compliance, legacy,       | -
               | not worth migrating yet) -> leads to hybrid cloud    |
```

**Example:** A company "rehosts" its legacy inventory app onto an EC2 VM
quickly to exit its old data centre, then over a year "refactors" its
customer-facing app into containers and managed services for real
cloud benefits.

#### Hybrid cloud vs multi-cloud

**Hybrid cloud:** Mixing PRIVATE/on-prem infrastructure with ONE public cloud, connected together.
**Multi-cloud:** Using MULTIPLE public cloud providers (e.g. AWS + Azure) for different workloads, often to avoid vendor lock-in or use each provider's strength.
**Example:** Hybrid - a bank keeps core banking on-prem, uses AWS for analytics. Multi-cloud - a company uses AWS for compute and Google Cloud's BigQuery for analytics.

Interview one-liner: "Migration isn't all-or-nothing - rehost quickly to
exit a data centre fast, then replatform or refactor the pieces that
actually benefit from being cloud-native; hybrid and multi-cloud exist
because compliance, legacy systems, or avoiding lock-in often mean one
cloud provider isn't the whole answer."

### Q18. Explain basic cloud networking - VPC, subnets, and security groups.

#### VPC (Virtual Private Cloud)

**Definition:** An isolated, private virtual network within the cloud provider's infrastructure, where you control IP ranges, subnets, routing, and gateways - your own logically separated piece of the cloud.
**Example:** AWS VPC, Azure Virtual Network - like having your own private office floor inside a shared office building.

#### Subnets (public vs private)

**Public subnet:** Has a route to the internet gateway - resources here (e.g. a load balancer) can be reached from the internet.
**Private subnet:** No direct route to the internet - resources here (e.g. a database) cannot be reached directly from outside.
Example design :

```text
     Internet
        |
     Internet Gateway
        |
     Public Subnet  --> Load Balancer, Bastion host
        |
     Private Subnet --> App servers, Database (not internet-reachable)
```

Why this matters (frequently asked): putting the database in a private
subnet means even if someone finds its IP, there is no route from the
internet to reach it - the app servers (also private) can only be
reached through the load balancer, reducing the attack surface.

#### Security groups / NACLs (firewall rules)

**Security group:** A virtual firewall attached to an instance - allows traffic based on rules (e.g. "allow port 443 from anywhere", "allow port 5432 only from the app server's security group").
**Example:** A database's security group only allows inbound connections on port 5432 from the application server's security group - nothing else, not even other internal servers.

Interview one-liner: "A VPC is your private slice of the cloud network;
putting internet-facing pieces like a load balancer in a public subnet
and sensitive pieces like a database in a private subnet, then locking
down traffic with security groups to only what's needed, is the standard
way to reduce what's exposed to the internet."

### Q19. Explain CI/CD and DevOps in the context of cloud deployments.

#### DevOps

**Definition:** A culture/practice that brings development and operations together to ship software faster and more reliably, using automation, monitoring, and shared ownership.
**Example:** Instead of "Dev builds it, Ops deploys it and gets paged at 3 AM", the same team builds, deploys, and is on-call for it.

#### CI (Continuous Integration)

**Definition:** Automatically building and testing code every time it's pushed, so integration bugs are caught immediately, not weeks later.
**Example:** A GitHub Actions / Jenkins pipeline runs unit tests on every pull request before it can be merged.

#### CD (Continuous Delivery / Deployment)

**Continuous Delivery:** Code is automatically built, tested, and made READY to deploy to production at any time - a human still clicks "deploy".
Continuous Deployment: Goes one step further - every change that passes tests is deployed to production AUTOMATICALLY, no human approval step.

Typical cloud CI/CD pipeline:

```text
     git push --> Build (Docker image) --> Run tests --> Push image to
     registry (ECR/Docker Hub) --> Deploy to staging --> (manual approval
     for CD, automatic for Continuous Deployment) --> Deploy to production
     (rolling update on Kubernetes / Auto Scaling Group)
```

# Minimal GitHub Actions snippet (CI)
name: CI
on: [push]
jobs: build-and-test: runs-on: ubuntu-latest steps:
- uses: actions/checkout@v4
- run: docker build -t myapp:test .
- run: docker run myapp:test pytest

```text
   Deployment strategies used on top of CI/CD in the cloud:
   Strategy       | Idea                                             | Risk
   ----------------+---------------------------------------------------+-------
   Rolling update  | Replace instances/pods gradually, a few at a time| Low
   Blue-green      | Run old (blue) and new (green) versions fully in | Very low
                   | parallel; switch traffic instantly, easy rollback| (costly)
   Canary          | Send a SMALL % of traffic to the new version     | Very low
                   | first, watch metrics, then roll out further      |
```

Interview one-liner: "CI catches integration bugs early by testing every
change automatically; CD automates getting that change safely into
production, usually via rolling, blue-green, or canary deployments -
together they let cloud teams ship many times a day without manual,
risky deployments."

### Q20. Explain monitoring and observability (logs, metrics, and traces) for cloud systems.

#### Observability

**Definition:** The ability to understand WHAT is happening inside a running system from the data it produces - usually broken into three pillars: logs, metrics, and traces.
**Example:** When an e-commerce checkout is slow, observability tools let you find WHICH service, WHICH query, and WHICH request is the bottleneck - instead of guessing.

#### Logs

**Definition:** Timestamped, discrete event records emitted by the application ("what happened").
**Example:** "2026-11-29 10:02:13 ERROR payment-service: card declined for order #4521."
Cloud tools: CloudWatch Logs, ELK stack (Elasticsearch-Logstash-Kibana),
Grafana Loki.

#### Metrics

**Definition:** Numeric measurements over time ("how much/how many") - CPU usage, request count, error rate, latency percentiles.
**Example:** p99 latency of the checkout API jumped from 200ms to 2s at 10:00 AM - visible instantly on a dashboard/alert.
Cloud tools: CloudWatch Metrics, Prometheus + Grafana, Azure Monitor.

#### Traces (distributed tracing)

**Definition:** Follows a SINGLE request's journey across multiple microservices, showing exactly where time was spent.
**Example:** One checkout request traced across API Gateway -> Order Service -> Payment Service -> Database shows the Payment Service call took 1.8s of the total 2s - the real culprit.
Cloud tools: AWS X-Ray, Jaeger, OpenTelemetry.

```text
   Why all three together (frequently asked):
   Signal   | Answers                          | Analogy
   ---------+------------------------------------+------------------------------
   Metrics  | "Something is wrong, and when"    | A car's dashboard warning light
   Logs     | "What exactly happened"           | The mechanic's detailed notes
   Traces   | "Where across the whole journey"  | GPS trail showing where the
            | the time/error actually happened  | car got stuck in traffic
```

**Alerting:** Metrics feed alerting rules (e.g. "error rate > 5% for 5
minutes -> page on-call engineer") - this is how teams find out about
problems before customers complain.

Interview one-liner: "Metrics tell me something is wrong and roughly
when, logs tell me exactly what happened, and distributed traces tell me
where across a chain of microservices the time or error actually
occurred - in a cloud microservices system you need all three, not just
one, to actually debug production issues."

##### Q20 - FREQUENTLY ASKED FOLLOW-UP QUESTIONS (with answers)

**FAQ C.4** -- Compare the major AWS, Azure, and Google Cloud (GCP) services for the same core needs - a quick cross-reference table.

#### Why this is asked

**Definition:** Interviewers check whether you understand the CONCEPT behind a service (compute, storage, database, etc.), not just one vendor's product name - the table below maps equivalents across the three biggest providers.

```text
   Need                          | AWS                  | Azure                  | GCP
   -------------------------------+-----------------------+-------------------------+----------------------
   Virtual machine (IaaS)        | EC2                   | Virtual Machines        | Compute Engine
   Object storage                | S3                     | Blob Storage             | Cloud Storage
   Block storage                 | EBS                     | Managed Disks            | Persistent Disk
   Managed relational DB         | RDS                     | Azure SQL Database       | Cloud SQL
   NoSQL database                | DynamoDB                | Cosmos DB                | Firestore / Bigtable
   Serverless functions (FaaS)   | Lambda                  | Azure Functions          | Cloud Functions
   Container orchestration        | EKS (managed Kubernetes)| AKS                     | GKE
   Container registry             | ECR                     | ACR                      | Artifact Registry
   CDN                            | CloudFront              | Azure CDN / Front Door  | Cloud CDN
   Load balancer                 | ELB/ALB/NLB              | Azure Load Balancer      | Cloud Load Balancing
   IAM                            | IAM                      | Azure AD / Entra ID      | Cloud IAM
   VPC (private network)         | VPC                      | Virtual Network (VNet)   | VPC
   Data warehouse                | Redshift                 | Synapse Analytics        | BigQuery
   Monitoring                    | CloudWatch               | Azure Monitor            | Cloud Monitoring (Stackdriver)
   Infrastructure as Code        | CloudFormation (+Terraform)| ARM/Bicep (+Terraform)| Deployment Manager (+Terraform)
```

Interview one-liner: "Whatever cloud a company uses, the underlying
concepts - compute, object/block storage, managed databases, serverless
functions, container orchestration, IAM, and a private network - are the
same; only the product names differ, which is why learning the concept
transfers across AWS, Azure, and GCP."

### Q21. How can a DevOps engineer configure and manage memory and storage on an Ubuntu AWS EC2 instance without logging in over SSH? Use a Laravel server as the example - what do you configure in the AWS Console, what do you configure inside Ubuntu via Systems Manager, and what does Linux manage automatically?

#### The core idea - who manages what

**Definition:** AWS decides CPU/RAM (the EC2 instance type) and raw disk (EBS volumes) in the Console. AWS Systems Manager Run Command then runs real Ubuntu commands on the instance with no SSH session at all. Everything after that - filesystems, mounting, swap, RAID, allocation - is the exact same Ubuntu config work covered in the OS notes (Q17 RAID, Q18 file allocation, FAQ 15.5 swap, FAQ 15.6 memory allocation) - only the delivery channel changes.

#### Step 1 - Choose the EC2 instance and EBS storage (AWS Console)

Where to click: EC2 -> Instances -> Launch instances -> pick an Ubuntu Server AMI Instance type -> size CPU/RAM for Apache + PHP-FPM + MariaDB together if they share the box Configure storage -> set the root volume size EC2 -> Elastic Block Store -> Volumes -> Create volume -> type gp3, set capacity, IOPS, and throughput, same Availability Zone as the instance Select the volume -> Actions -> Attach volume -> choose the instance
**Verify:** the volume's state shows "In-use" and lists your instance.
**Means:** Instance type caps CPU+RAM for everything on the box; EBS capacity/IOPS/throughput are a SEPARATE cap on disk size and disk speed - size both against the real workload.

#### Step 2 - Turn on SSH-less access (AWS Console + IAM)

Where to click: IAM -> Roles -> create a role with the AmazonSSMManagedInstanceCore policy (or use an existing equivalent role) EC2 -> Instances -> select the instance -> Actions -> Security -> Modify IAM role -> attach that role Systems Manager -> Fleet Manager -> confirm the instance appears as a managed node (proves the SSM Agent is running and reachable) Systems Manager -> Run Command -> Run command -> document AWS-RunShellScript -> select the instance -> paste Ubuntu commands
**Means:** This role + agent pair IS the SSH replacement - AWS opens the execution channel to the instance, not you.

#### Step 3 - Inventory before touching anything (via Run Command)

hostname
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,SERIAL

$ lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,SERIAL
NAME          SIZE TYPE FSTYPE MOUNTPOINTS SERIAL
nvme0n1        30G disk                    vol0abc111111111111
└─nvme0n1p1    30G part ext4   /
nvme1n1       100G disk                    vol0def222222222222
**Means:** nvme0n1p1 is root (/); nvme1n1 (100G, no FSTYPE yet) is the new empty data volume. Match its SERIAL to the EBS volume ID shown in the console - Linux's NVMe device names can differ from the attachment name AWS displays.
**Caution:** Never run a formatting command until the serial is confirmed against the console - this is the one check that stops you from wiping the wrong, in-use volume.

#### Step 4 - Format and mount the data volume for Laravel

# only once nvme1n1 is confirmed as the verified empty volume
mkfs.ext4 /dev/nvme1n1
mkdir -p /srv/data
mount /dev/nvme1n1 /srv/data
findmnt --mountpoint /srv/data -o SOURCE,TARGET,FSTYPE,OPTIONS
blkid /dev/nvme1n1

$ findmnt --mountpoint /srv/data -o SOURCE,TARGET,FSTYPE,OPTIONS
SOURCE         TARGET     FSTYPE OPTIONS
/dev/nvme1n1   /srv/data  ext4   rw,relatime
$ blkid /dev/nvme1n1
/dev/nvme1n1: UUID="3f1c2e6a-9b7d-4e21-8f0a-123456789abc" TYPE="ext4"

Persist across reboot - one line in /etc/fstab: UUID=3f1c2e6a-9b7d-4e21-8f0a-123456789abc /srv/data ext4 defaults,nofail 0 2 findmnt --verify              # sanity-checks fstab syntax first

Prove Laravel uploads actually land there: mkdir -p /srv/data/uploads     # grant PHP-FPM's user write access # point Laravel's upload disk at /srv/data/uploads, then upload a # test file through the app findmnt -T /srv/data/uploads/test.jpg -o SOURCE,TARGET,FSTYPE
**Means:** If the reported target is /dev/nvme1n1 (not /), the upload really is on the EBS volume. `nofail` lets Ubuntu boot even if this volume is ever missing - which also means a missing mount fails SILENTLY unless the app or deploy script checks for it before accepting uploads.

#### Step 5 - Check memory pressure, add swap only if genuinely needed

free -h
vmstat 1 5
swapon --show
sysctl vm.swappiness

```text
   Example reading            | What it tells you
   ----------------------------+------------------------------------------
   available: 850Mi (free -h) | Only ~850 MiB free for new work right now
   so > 0 across vmstat rows  | Linux is actively writing pages to swap
   swapon --show is empty     | No swap area is enabled yet
   vm.swappiness = 60         | Current POLICY value, not a RAM percentage
```

If swap is justified (2 GiB, ext4 root with enough free space): umask 077 dd if=/dev/zero of=/swapfile bs=1M count=2048 oflag=excl status=progress mkswap /swapfile swapon /swapfile swapon --show                 # expect: /swapfile file 2G 0B -2
**Persist:** add `/swapfile none swap sw 0 0` to /etc/fstab.
**Tune:** `sysctl -w vm.swappiness=20` to test; keep a value that holds under real load in /etc/sysctl.d/99-local-memory.conf.
Verify both survive a reboot by re-running swapon --show and sysctl
vm.swappiness through Run Command afterward - don't assume they did.

#### Step 6 - Software RAID across multiple EBS volumes (only if justified)

**Default:** One gp3 volume plus an EBS snapshot policy is enough for most Laravel uploads storage. Reach for RAID only once a single volume is a MEASURED bottleneck against its own and the instance's IOPS/throughput limits.
**AWS note:** On plain EBS, RAID 0 is the common choice for pure speed; RAID 1 and RAID 5/6 add bandwidth/parity overhead that EBS already handles differently from physical disks, so treat them as a deliberate choice, not a default, here.

```text
   Level | Create flags                      | Problem it solves
   ------+------------------------------------+-------------------------------
   0     | --level=0 --raid-devices=2        | Parallel I/O, 0 redundancy
   1     | --level=1 --raid-devices=2        | Mirror - survives 1 failure
   5     | --level=5 --raid-devices=3        | Parity - survives 1 failure,
         |                                   | more usable space than RAID 1
   10    | --level=10 --raid-devices=4       | Mirrored pairs + striping
```

apt-get update && apt-get install -y mdadm
mdadm --create /dev/md0 --level=1 --raid-devices=2 \ /dev/nvme1n1 /dev/nvme2n1
cat /proc/mdstat
mdadm --detail /dev/md0

$ cat /proc/mdstat
md0 : active raid1 nvme2n1[1] nvme1n1[0] 976630336 blocks super 1.2 [2/2] [UU]
**Means:** [UU] = both members healthy; [U_] = one member missing; a resync line = rebuild in progress. Format/mount /dev/md0 exactly like Step 4, then persist its ARRAY line in /etc/mdadm/mdadm.conf and run update-initramfs so it reassembles automatically on every boot.

Replacing a failed member: mdadm --detail /dev/md0             # confirm which member is gone mdadm /dev/md0 --add /dev/nvme3n1   # new, correctly-sized volume watch -n 5 cat /proc/mdstat         # wait for [2/2] [UU] again

#### Step 7 - Memory/file allocation: what you can and can't pick

**Can't pick:** There is no AWS or Ubuntu setting to select first fit, best fit, or worst fit - Linux's own page allocator makes that call; DevOps only inspects the RESULT. (Free blocks 500/300/600 MB, a 212 MB request -> first fit picks 500, best fit picks 300, worst fit picks 600 - full breakdown in OS FAQ 15.6.) getconf PAGESIZE cat /proc/buddyinfo -> order 8-10 columns ending "...1 0 0" = one free 1 MiB block, zero free 2/4 MiB blocks right now - the check that matters when a workload needing a large contiguous allocation fails even though total free RAM looks fine.

**Can pick:** The FILESYSTEM, at format time in Step 4 - that single choice decides contiguous/linked/indexed allocation for every file written to it afterward: filefrag -v /srv/data/uploads/video.mp4    # "1 extent found" filefrag -v /srv/data/uploads/export.csv   # "2 extents found" findmnt -T /media/usb/VIDEO.MP4 -o SOURCE,FSTYPE   # vfat
**Means:** ext4 places both files above as extents - contiguous ranges reached through an index (Q18's indexed allocation over contiguous ranges); a FAT volume instead links clusters one to the next (e.g. 7 -> 24 -> 11 -> EOF). DevOps only picks ext4 vs. FAT at mkfs time; the filesystem itself places every file's blocks after that.

#### Step 8 - Automate this for new servers (skip the manual Run Command)

**Existing server:** repeat any step above via Systems Manager -> Run Command -> AWS-RunShellScript whenever the config needs to change.
**New server:** EC2 -> Launch templates -> Advanced details -> User data -> paste a script that runs once on first boot; attach the data volume at launch if the script expects it already there.
**The script must:** identify the expected EBS device by serial/size, never an assumed name; MOUNT a filesystem that's already present (e.g. from a restored snapshot) instead of reformatting it; FORMAT only a volume explicitly provisioned as new and empty; and make the fstab/swap steps safe to run again without harm (idempotent), since user data can rerun on some lifecycle events.
Verify afterward, still with no SSH: findmnt --mountpoint /srv/data swapon --show cat /proc/mdstat        # only when RAID is actually in use

Interview one-liner: "AWS decides CPU/RAM through the instance type
and raw disk through EBS volume size/IOPS/throughput in the Console;
everything after that - formatting, mounting, swap, RAID, and how a
file's blocks actually sit on disk - is ordinary Ubuntu configuration
that I run through Systems Manager Run Command instead of SSH, using
the same mkfs/mount/findmnt/mdadm/free/vmstat commands I'd use on any
server. Linux itself still manages physical memory allocation and
decides file block placement automatically underneath all of this - I
only ever inspect that with free, vmstat, and /proc/buddyinfo, never
configure it directly, and I always confirm a device's serial against
the EBS console before running mkfs, since that one command can
silently destroy the wrong volume."

### Q22. How do AWS and the operating system (OS) share responsibility for managing physical hardware, CPU, memory, and storage on an EC2 instance?

#### The core idea - two layers, one job split in two

**Definition:** Both AWS and Ubuntu "manage resources" - the difference is WHICH layer each one manages. AWS manages the VIRTUAL resources it hands to the instance, and operates the physical hardware underneath. Ubuntu manages how the APPLICATIONS on that instance actually use what AWS gave it, moment to moment.
**Simple way:** Landlord vs. tenant/renter. The landlord (AWS) decides the apartment's size and hooks up water/power/internet to it. The tenant/renter(Ubuntu) decides how that space and those utilities get used day to day - nobody but the landlord ever touches the building's wiring or plumbing.

#### Who manages what (the full picture)

```text
   Resource   | AWS manages                     | Ubuntu manages inside EC2
   -----------+-----------------------------------+--------------------------------
   CPU        | How many virtual CPUs exist,      | Scheduling processes (Apache,
              | fixed by the EC2 instance type    | PHP-FPM, MariaDB) onto those vCPUs
   Memory     | How much RAM exists, fixed by     | Allocating that RAM to processes,
              | the instance type                 | virtual memory, and swap if set up
   Storage    | Creating/attaching an EBS volume  | Creating the filesystem, mounting
              | as a virtual block device          | it, and placing files within it
   Physical   | Runs the actual physical servers  | Only ever sees the VIRTUAL devices
   hardware   | and storage infrastructure          | AWS exposes - never touches the
              |                                    | real disk/CPU/server directly
```

Easy way to remember: AWS answers "how much exists and where does it
physically live". Ubuntu answers "who gets to use it right now, and
how is it organised".

#### Example 1 - MariaDB needs more disk space

1. **In AWS:** EC2 -> Elastic Block Store -> Volumes -> select the volume -> Actions -> Modify volume -> grow it from 50 GB to 100 GB. AWS now reports a bigger raw device.
2. **In Ubuntu:** lsblk shows the device is bigger, but the FILESYSTEM doesn't know that yet. lsblk                        # confirm new size sudo growpart /dev/nvme1n1 1 # if there's a partition sudo resize2fs /dev/nvme1n1  # grow the ext4 filesystem df -h /srv/data              # confirm new usable space
**Means:** AWS changed CAPACITY; Ubuntu made that capacity USABLE by MariaDB's data directory. Skipping step 2 leaves the volume bigger but the filesystem still reports the OLD, smaller size.

#### Example 2 - the server needs more RAM

1. **In AWS:** stop the instance -> Actions -> Instance settings -> Change instance type -> pick one with more RAM -> start it again (this is a brief outage, unlike EBS resize which needs no stop).
2. **In Ubuntu:** the extra RAM exists, but nothing uses it until you configure it: free -h                      # confirm the new total Then adjust the apps that actually consume RAM, e.g. raise MariaDB's innodb_buffer_pool_size, or raise PHP-FPM's pm.max_children now that there's headroom.
**Means:** AWS changed how much RAM EXISTS; Ubuntu (and the apps running on it) decide how that RAM gets USED. A bigger instance with unchanged app settings can still run exactly as before - the RAM just sits idle.

#### Example 3 - too many requests are queuing up (CPU contention)

1. **In AWS:** check if the instance is CPU-credit limited (on a burstable t3/t4g type) or genuinely out of vCPUs, then pick a bigger/non-burstable instance type if so.
2. **In Ubuntu:** confirm it's really a CPU problem, not memory/disk: nproc                         # how many vCPUs Ubuntu sees top  (or)  mpstat 1 5          # per-core usage right now Then tune what Ubuntu controls - PHP-FPM's pm.max_children or the queue worker count - to match the vCPU count AWS actually gave the instance.
**Means:** AWS set the CEILING (how many vCPUs exist); Ubuntu's scheduler and your own worker-count settings decide how close to that ceiling the server actually runs.

#### Example 4 - the underlying physical hardware fails

**In AWS:** AWS detects physical server/disk hardware problems and handles them at its layer - EBS data is replicated under the hood, and a degraded physical host usually means AWS asks you to stop/start the instance so it restarts on different, healthy hardware.
**In Ubuntu:** has NO visibility into this at all - no command inside the instance can see or fix physical hardware. Ubuntu's only job is to boot cleanly and remount its EBS volumes once AWS has moved it to working hardware.
**Means:** this is the clearest line between the two layers - physical hardware is 100% AWS's responsibility; Ubuntu never has, and never needs, direct access to it.

Interview one-liner: "AWS and the OS both manage resources, just at
different layers - AWS decides how much virtual CPU, RAM, and disk an
EC2 instance gets, and runs the physical hardware underneath that I
never touch; Ubuntu decides how the applications on top actually use
what AWS handed it - scheduling processes onto vCPUs, allocating RAM
and swap, and placing files on whatever filesystem I put on the EBS
volume. Growing MariaDB's disk needs a change in AWS (resize the
volume) AND a change in Ubuntu (grow the partition and filesystem) -
neither one alone is enough, and that two-step pattern is true for
CPU and memory too."
