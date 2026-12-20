# DevOps — Interview Preparation

---

## Module 1 — Introduction to DevOps

### Short-Answer Questions

#### 1. Define DevOps and state its main purpose. *(2)*

DevOps is a cultural and technical practice that combines Development and Operations teams into a single collaborative workflow, using automation to build, test, and release software faster and more reliably.

**Purpose:** to break the silo (getting developers and operations to communicate) between developers (who write code) and operations (who run it in production), so that software moves from code to customer quickly, safely, and continuously.

> DevOps is a way of working where developers and operations teams work together to build, test, release, and run software. This helps them deliver updates to customers quickly, safely, and regularly.

#### 1a. Why is DevOps said to be both a culture and a set of practices? *(2)*

DevOps is called a culture and a set of practices because it describes both **how people work together** and **what they do** to deliver software reliably.

| Term | What it means | Example |
|---|---|---|
| **Culture** | Developers and operations teams communicate, share responsibility, and solve problems together. | If a Laravel dashboard becomes slow after a release, developers investigate the code while operations checks server metrics. Both teams work together to resolve the issue. |
| **Practices** | Teams use repeatable methods to build, test, deploy, and monitor software. | They use GitHub Actions to run tests before merging a fix, deploy it to staging, and check dashboard response times before releasing it. |

**Interview answer:** "DevOps culture is about collaboration and shared ownership. DevOps practices, such as CI/CD and monitoring, put that culture into action."

#### 2. List any four benefits of adopting DevOps in software organizations. *(2)*

1. Faster time-to-market (frequent, automated releases)
2. Improved collaboration between Dev and Ops teams
3. Higher software quality through continuous testing
4. Quick detection and recovery from failures (better monitoring/rollback)

#### 3. Define the CALMS model of DevOps culture. *(2)*

CALMS is a framework describing the five pillars needed for DevOps adoption:

| Pillar | Meaning |
|---|---|
| **C**ulture | Collaboration over blame |
| **A**utomation | Automate repetitive tasks (build, test, deploy) |
| **L**ean | Eliminate waste, deliver in small increments |
| **M**easurement | Track metrics (deployment frequency, failure rate) |
| **S**haring | Share knowledge, tools, and responsibility across teams |

#### 4. State the role and responsibilities of a DevOps Engineer. *(2)*

A DevOps Engineer bridges development and operations by: setting up CI/CD pipelines, managing infrastructure as code, automating deployments, configuring monitoring/logging, and ensuring system reliability, scalability, and security.

---

### Long-Answer Questions

#### 1. Explain the DevOps lifecycle with a neat labelled diagram, describing each phase briefly. *(10)*

**What it is:** The DevOps lifecycle is the continuous, looped sequence of phases a software product passes through from idea to running in production and back again — it never "ends," it loops.

**Diagram (infinity loop):**

```
        PLAN -> CODE -> BUILD -> TEST
         ^                        |
      MONITOR <- OPERATE <- DEPLOY <- RELEASE
```

Draw this as a figure-8 / infinity symbol, with the left loop = **Dev** (Plan, Code, Build, Test) and the right loop = **Ops** (Release, Deploy, Operate, Monitor).

**Phases:**

| # | Phase | Description |
|---|---|---|
| 1 | Plan | Define requirements, user stories, sprint backlog. |
| 2 | Code | Developers write code, use Git for version control. |
| 3 | Build | Source code is compiled/packaged using tools like Maven, Gradle. |
| 4 | Test | Automated tests (unit, integration) validate the build. |
| 5 | Release | The build is approved and tagged for deployment. |
| 6 | Deploy | Application is deployed to servers/containers (e.g. Jenkins, Kubernetes). |
| 7 | Operate | The application runs in production, serving real users. |
| 8 | Monitor | Logs, metrics, and alerts are collected (e.g. Prometheus, ELK) to feed insights back into Plan. |

The loop repeats continuously — this is what makes DevOps "continuous."

#### 2. Differentiate between DevOps, Agile, and Waterfall models. *(5)*

| Criteria | Waterfall | Agile | DevOps |
|---|---|---|---|
| Approach | Sequential, phase-by-phase | Iterative, sprint-based | Continuous, automated flow |
| Team structure | Separate Dev and Ops teams, siloed | Cross-functional Dev team | Dev + Ops merged into one team |
| Delivery speed | Very slow (months/years) | Faster (weeks, via sprints) | Fastest (daily/hourly releases) |
| Focus | Documentation and fixed plan | Customer collaboration, working software | Automation + collaboration end-to-end |
| Feedback loop | At the end of the project | At end of each sprint | Continuous, real-time (monitoring) |

#### 3. Discuss the need for DevOps in modern software development. *(5)*

Traditional development had Dev and Ops working in isolation — developers wrote code and "threw it over the wall" to Ops, causing delays, miscommunication, and production failures.

DevOps is needed because:

- **Speed** — Businesses need to release features rapidly to stay competitive (e.g. Netflix deploys thousands of times/day).
- **Reliability** — Automation reduces human error in deployment.
- **Scalability** — Cloud-native applications need automated infrastructure management.
- **Example** — An e-commerce site during a sale event needs to push bug fixes instantly without downtime — only possible with CI/CD and automated monitoring, i.e. DevOps.

#### 4. Describe the DevOps tools landscape, with one example tool per phase. *(10)*

| Lifecycle Phase | Example Tool | Purpose |
|---|---|---|
| Plan | Jira | Track tasks, sprints, backlogs |
| Code | Git/GitHub | Version control, collaboration |
| Build | Maven/Gradle | Compile and package code |
| Test | Selenium/JUnit | Automated testing |
| Release | Jenkins | Orchestrate CI/CD pipeline |
| Deploy | Docker/Kubernetes | Package and run containers |
| Operate | Ansible/Terraform | Configuration & infrastructure management |
| Monitor | Prometheus/Grafana/ELK | Metrics, logs, dashboards, alerts |

Each tool automates one stage so the whole pipeline (code → production) runs with minimal manual intervention.

---

### FAQ

#### Q. How do developers and operations teams work together in DevOps? Explain with an example using GitHub Actions CI.

In DevOps, developers and operations do not work as two separate teams that hand code over a wall — they agree on shared, measurable rules up front, and automation (like GitHub Actions) enforces those rules on every single change, so both teams see the same result at the same time.

**Example: Laravel dashboard performance rule**

1. **Agreeing on a rule together** — The developer and operations teams agree on a non-functional requirement: the Laravel dashboard must respond within 2 seconds under agreed test conditions. This is a joint decision: developers know what the code can realistically achieve, and operations knows what response time real users/production traffic actually need.

2. **Operations contributes realistic test data** — Rather than the developer guessing what "normal load" looks like, operations — who understands production traffic patterns — helps choose realistic test data (e.g. number of records, concurrent requests) so the test reflects real conditions, not an artificially easy or unrealistic case.

3. **Developer encodes the rule as an automated test** — The developer adds a performance test to the project and wires it into GitHub Actions, so the rule is no longer just a verbal agreement — it becomes a check that runs automatically on every code change.

   Example workflow (`.github/workflows/performance.yml`):

   ```yaml
   name: Performance Check
   on:
     pull_request:
       branches: [main]
   jobs:
     performance-test:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - name: Set up PHP
           uses: shivammathur/setup-php@v2
           with:
             php-version: '8.2'
         - name: Install dependencies
           run: composer install
         - name: Seed realistic test data
           run: php artisan db:seed --class=OpsAgreedLoadSeeder
         - name: Run dashboard performance test
           run: php artisan test --filter=DashboardResponseTimeTest
   ```

4. **CI runs automatically on the pull request** — When the developer opens a pull request, this workflow is triggered automatically. GitHub Actions spins up a clean environment, loads the agreed test data, and measures the dashboard's actual response time — then reports the result directly inside the PR as a status check, visible to both teams.

5. **The rule blocks the merge when it is broken** — If the dashboard takes 8 seconds (far above the agreed 2-second limit), the performance test fails. Because this check is marked as a "required status check" in the repository's branch protection rules, GitHub blocks the PR from being merged — the slow code physically cannot reach production, regardless of who approves it.

6. **Developer fixes the root cause** — The developer investigates, finds that slow, unoptimized database queries are causing the delay, fixes them (e.g. adding indexes, eager loading, caching), and pushes the updated code to the same pull request.

7. **CI re-runs and both teams review together** — GitHub Actions automatically re-runs the same performance test on the new commit. If the dashboard now responds within 2 seconds, the check turns green. Both the developer and operations can see this same passing result in the PR before approving and merging — neither side has to trust the other's word; the automated, shared check is the single source of truth.

**Why this shows Dev and Ops "working together":** The rule (2-second response time) was agreed jointly, the test conditions were shaped by Ops's real-world knowledge, the enforcement was built by Dev into the shared CI pipeline, and the pass/fail result is visible to and reviewed by both teams before anything reaches production. This is the essence of DevOps collaboration — not two teams checking each other's work after the fact, but one shared, automated gate that both teams trust and rely on.

#### Q. How does an operations team monitor server metrics?

Operations teams check server metrics in three main ways: terminal commands for a quick check, dashboards for trends, and alerts for automatic notification.

| Method | When they use it | Example |
|---|---|---|
| Terminal commands | Check what is happening on a server right now. | SSH into Ubuntu and run `top` to see which processes are using CPU and memory. |
| Monitoring dashboards | See how metrics changed over time and compare servers. | Prometheus collects metrics from Node Exporter, and Grafana shows CPU, RAM, disk, and network graphs. |
| Automated alerts | Get notified when a problem persists, even when nobody is watching the dashboard. | Prometheus Alertmanager sends a notification if disk usage stays above 90% for 10 minutes. |

**Common Ubuntu commands**

| What to check | Command | What to look for |
|---|---|---|
| CPU and active processes | `top` | Which process is consuming CPU, such as PHP-FPM or MariaDB. |
| RAM and swap | `free -h` | Check available memory to see how much RAM applications can still use. |
| Disk space | `df -h` | Whether a filesystem is close to full. |
| Disk I/O | `iostat -xz 1` | Whether disk reads or writes are slow. This command comes with `sysstat`. |
| Network connections | `ss -s` | A summary of current TCP and other socket activity. |

**Real-life example:** Your Laravel dashboard takes 8 seconds to load. Operations checks Grafana to see whether CPU or disk activity spiked when the slowdown began. Then they run `top` to identify the process using resources. If server metrics look normal, the team checks application response times and database query timings to narrow down the cause.

#### Q. For a given scenario, how would you configure monitoring versus logging, and what does each help you detect?

Monitoring and logging solve different problems: **monitoring** watches a metric continuously and alerts when it crosses a threshold, while **logging** records what happened for a specific event so you can investigate it afterward. Which one you configure depends on whether you need to catch a trend early (monitoring) or explain a specific failure (logging).

| # | Scenario | What you configure | What it helps you detect |
|---|---|---|---|
| 1 | Disk space running low | **Monitoring:** Use Prometheus and Node Exporter to alert if the server's disk stays above 90% full for 10 minutes. | Gives the operations team time to investigate before the disk fills up. |
| 2 | Laravel dashboard loading slowly | **Monitoring:** Track response time for the `/dashboard` route. Alert if the 95th-percentile response time stays above 2 seconds for 10 minutes. | Shows when slow dashboard requests become a recurring problem. |
| 3 | Background jobs failing | **Logging:** Configure Laravel workers to record the job ID, retry attempt, and error message when a job fails. | Helps you identify which job failed and why, such as an invoice email failing because the mail server timed out. |
| 4 | Website unavailable after deployment | **Monitoring:** Run an external HTTPS check every minute. Send an alert after three consecutive failures. | Detects when users can't reach the website, even if the server itself is running. |
| 5 | An order request fails across services | **Logging:** Generate a request ID in the web app, pass it to the order and payment services, and include it in each service's logs. | Lets you follow one failed order across services and pinpoint where it broke. |

**What to actually log, event by event:**

1. **Failed login** — Log the time, account ID if known, and failure reason, such as an expired account lock or an invalid password. This helps you spot repeated failures without recording passwords.
2. **File upload rejected** — Log the file type, size, and rejection reason. For example, "Upload rejected because the file exceeds 10 MB."
3. **Profile updated** — Log who made the change, when it happened, and which fields changed. For example, "User 42 updated their display name at 10:30 AM."
4. **External API timed out** — Log the service name, request ID, and elapsed time. For example, "Shipping API timed out after 5 seconds." This helps you trace why an order could not be completed.
5. **Scheduled backup completed** — Log the database name, duration, and result. For example, "Orders database backup completed in 3 minutes." This gives you a record of when the last backup finished.

**What those log lines look like in practice:**

```
10:42:15 ERROR Dashboard failed: database connection timed out
09:15:02 WARN  Login attempt blocked: too many failed attempts
10:08:31 ERROR File upload failed: file exceeds 10 MB limit
11:24:56 INFO  User profile updated: user_id=42
14:37:10 ERROR Shipping API request failed: connection timed out
02:00:05 INFO  Database backup completed: duration=180s
```

**Interview answer:** "I configure monitoring when I need to catch a trend before it becomes an outage, such as disk filling up or response times creeping past a threshold. I configure logging when I need to explain exactly what happened for one event, such as a failed background job or a cross-service request — each log line carries enough context (IDs, reason, duration) to debug it without guessing."

#### Q. Give five examples of automating deployment.

Automating deployment means a pipeline, not a person, carries the application from a merged change to a running release — triggering on an event, running the right steps in order, and reacting automatically if something goes wrong.

1. **Auto-deploy to staging on merge** — Deploy a Laravel app to staging automatically when a pull request is merged into `main`, so every merged change is visible on staging without anyone running a manual deploy script.
2. **Gated production release** — Deploy a tagged release to production only after automated tests pass and the release is approved, so production never receives untested or unapproved code.
3. **Build and roll out a container image** — Build and push a Docker image, then update the server to run the new image, so the exact same tested artifact that was built in CI is what ends up running in production.
4. **Run migrations and restart workers** — Run database migrations and restart Laravel queue workers as part of the deployment, so the database schema and the background-job code stay in sync with the newly deployed application code.
5. **Health check with automatic rollback** — Run a health check after deployment and automatically roll back the application to the previous release if the check fails, so a bad deployment is reverted within seconds instead of staying live until someone notices.

**Interview answer:** "Automating deployment isn't just about pushing new code out — it covers triggering the deploy on an event like a merge or an approved tag, building and shipping the artifact (e.g. a Docker image), running supporting steps like migrations and worker restarts, and verifying the result with a health check that can roll back automatically if it fails."

#### Q. What is the difference between CI and CD?

**CI (Continuous Integration)** validates every code change the moment it's pushed — it builds the app and runs every automated check needed to prove the change is correct, so a broken change never gets merged. **CD (Continuous Delivery/Deployment)** picks up from there — it takes that already-tested build and actually gets it running in staging and production, with the environment settings each stage needs.

Mapped onto the DevOps lifecycle, with a Laravel example for each phase:

| Phase | What happens | Laravel example |
|---|---|---|
| 1. Plan | Identify what to change and how to check that it worked. | Set a goal to reduce dashboard load time from 8 seconds to under 2 seconds. |
| 2. Code | Implement the change and open a pull request. | Fix repeated database queries in the dashboard. |
| 3. Build — **CI** | Set up build dependencies and package the application. | Set up PHP and Node.js, install Composer and npm packages, and build frontend assets. |
| 4. Test — **CI** | Set up the test environment and run automated checks. | Start a test database, set test environment variables, and run unit and integration tests. |
| 5. Release — **CD** | Version the tested build and make it ready for deployment. | Tag and publish the build that passed CI. |
| 6. Deploy — **CD** | Deploy the build with the target environment's configuration and verify it works. | Configure production database credentials and Redis, run necessary migrations, restart queue workers, and run a smoke test. |
| 7. Operate | Keep the application and its services running. | Manage PHP-FPM, queue workers, and database backups. |
| 8. Monitor | Track metrics, review logs, and alert the team when problems occur. | Check dashboard response times in Grafana and review Laravel error logs. Use the findings to plan the next fix. |

**Where do environment dependencies fit?** CI sets up what the app needs to **build and pass tests**. CD supplies the settings and service connections the app needs to **run in staging or production**.

**What each one actually does, step by step:**

**CI — Continuous Integration**
- Set up build and test dependencies (PHP, Node.js, Composer packages, and a test database)
- Build frontend assets
- Run unit tests
- Run database integration tests
- Check code style with linting
- Validate API contracts

**CD — Continuous Delivery or Continuous Deployment**
- Configure staging and production environments (environment variables, secrets, and database and Redis connections)
- Deploy the tested build to staging
- Release to production after approval (Continuous Delivery)
- Deploy automatically to production after checks pass (Continuous Deployment)
- Apply database migrations and restart queue workers
- Run post-deployment smoke tests and roll back the application if they fail

**Interview answer:** "CI is about proving a change is correct — building it and running every automated check before it can be merged. CD is about getting that proven build running — configuring the target environment, deploying it to staging or production, running migrations and smoke tests, and rolling back automatically if something fails. CI answers 'is this build good?'; CD answers 'is this build running correctly where it needs to run?'"

#### Q. If the DevOps lifecycle places the Deploy phase before the Operate phase, why are Terraform and Ansible generally executed before Docker-based application deployment?

**1. The practical tool flow for standing up a new environment:**

```
Terraform — Infrastructure Provisioning
  Create EC2, RDS, VPC and Security Groups
            ↓
Ansible — Server Configuration
  Install Docker, configure firewall and prepare server
            ↓
Docker — Application Deployment
  Run Laravel and React containers
            ↓
Operate — Ongoing Management
  Security patches, scaling, backups and maintenance
            ↓
Prometheus / Grafana — Monitoring
  Monitor CPU, RAM, response time and availability
```

**2. First-time deployment vs regular deployment**

| Task | First-time deployment | Regular deployment |
|---|---|---|
| Create EC2 and RDS using Terraform | Yes | Only when required |
| Configure server using Ansible | Yes | Only when required |
| Build Docker image | Yes | Yes |
| Deploy Docker container | Yes | Yes |
| Operate and maintain application | Yes | Yes |
| Monitor application | Yes | Yes |

**3. Why does the DevOps lifecycle show Deploy before Operate?**

Because the lifecycle describes **application management**, not just initial infrastructure setup.

- **Deploy:** Make the application available to users.
- **Operate:** Keep the deployed application running reliably.
- **Monitor:** Continuously observe application and infrastructure health.

Terraform and Ansible can be used both before and after deployment.

| Tool | Before deployment | After deployment |
|---|---|---|
| Terraform | Create EC2 and RDS | Add servers, modify infrastructure |
| Ansible | Install Docker, configure server | Apply security patches, update configurations |
| Docker | Build application image | Run or update containers |
| Kubernetes | Prepare deployment configuration | Manage scaling and self-healing |

**4. Interview or examination question**

**Question:** If the DevOps lifecycle places the Deploy phase before the Operate phase, why are Terraform and Ansible generally executed before Docker-based application deployment?

**Answer:** Terraform provisions infrastructure, and Ansible configures the server environment required for application deployment. Once the environment is ready, Docker or Kubernetes deploys the application. After deployment, Terraform and Ansible can also support ongoing operational activities such as infrastructure scaling, configuration management, and maintenance.

**Remember:** DevOps is a continuous lifecycle, not a strictly sequential process. A DevOps tool is not restricted to a single lifecycle phase.

**In a practical DevOps project:** if you are setting up a new production environment, infrastructure provisioning and server configuration happen before application deployment. Ongoing operations happen after deployment.

**5. Operate-stage tool mapping for a Laravel + React deployment on AWS**

For the **Operate** stage of a Laravel + React deployment on AWS, the tool depends on the task:

| Operate task | Tool | Practical example |
|---|---|---|
| Security patches | Ansible for Ubuntu, GitHub Actions + Docker for app images | Patch the EC2 operating system with Ansible. Rebuild and redeploy the Docker image to update PHP or Laravel dependencies. |
| Scaling | AWS EC2 Auto Scaling for servers, Kubernetes for app replicas if you use a cluster | Add EC2 instances to handle traffic, or increase Laravel Pod replicas within a Kubernetes cluster. |
| Database backups | Amazon RDS automated backups and snapshots | Restore your MySQL database after an accidental deletion. |
| Routine maintenance | Ansible + Docker CLI | Update server configuration with Ansible and inspect container status or logs with `docker ps` and `docker logs`. |

#### Q. What is the difference between DevOps, DevSecOps, MLOps, LLMOps, and AIOps? Compare their purpose and give one practical example of each.

**DevOps** is a culture and set of practices that brings development and operations teams together to build, test, release, and run software quickly and reliably.

| Term | One-line definition | Simple example |
|---|---|---|
| DevSecOps | A culture and set of practices that makes security a shared responsibility throughout software development, deployment, and operations. | GitHub CI checks Laravel dependencies for known vulnerabilities before merging. |
| MLOps | Practices for training, deploying, monitoring, and updating machine learning models in production. | Monitor a fraud detection model and retrain it when its accuracy drops. |
| LLMOps | Practices for evaluating, deploying, monitoring, and improving applications built with large language models. | Test a chatbot's prompt changes before release and track answer quality, latency, and token cost. |
| AIOps | The use of AI and machine learning to analyze IT operations data, detect incidents, and help teams respond. | Correlate server alerts and logs to identify why a website has slowed down. |

**Easy distinction:** MLOps and LLMOps help you *operate AI systems*. AIOps *uses AI* to help operate IT systems.

**Interview answer:** "All of these grow out of DevOps' core idea — building reliable automation and feedback loops around a specific concern. DevSecOps adds security as a shared responsibility in the pipeline; MLOps and LLMOps apply DevOps practices to machine learning models and LLM-based applications respectively, so training, evaluation, and monitoring happen continuously; and AIOps flips the relationship — it uses AI/ML to make IT operations itself (alerting, incident correlation, root-cause analysis) smarter and faster."

**Different types of Ops — practical industry use cases**

**1. DevOps — Development and Operations**

Purpose: Automate software development, testing, deployment, and maintenance.

| Practical use case | Example tool |
|---|---|
| Automatically deploy Laravel after GitHub merge | GitHub Actions |
| Run automated test cases before deployment | Jenkins |
| Provision AWS EC2 and RDS | Terraform |
| Install Apache, PHP, and Redis on servers | Ansible |
| Package Laravel and its dependencies | Docker |
| Manage container scaling and availability | Kubernetes |
| Monitor server CPU, RAM, and disk | Prometheus, Grafana |
| Roll back a failed application deployment | Kubernetes |

**2. DevSecOps — Development, Security, and Operations**

Purpose: Integrate security throughout the software development lifecycle.

| Practical use case | Example tool |
|---|---|
| Check Laravel dependencies for vulnerabilities before merging | Composer Audit |
| Detect hardcoded passwords and API keys | Gitleaks |
| Detect SQL injection vulnerabilities | SonarQube |
| Scan Docker images for vulnerabilities | Trivy |
| Check insecure Terraform configurations | Checkov |
| Detect vulnerable npm dependencies | npm audit |
| Perform automated web application security testing | OWASP ZAP |
| Block CI/CD deployment when critical vulnerabilities are detected | GitHub Actions + Trivy |

**3. MLOps — Machine Learning Operations**

Purpose: Manage the training, deployment, monitoring, and maintenance of machine learning models.

| Practical use case | Example tool |
|---|---|
| Check model accuracy, precision, recall, and F1-score | MLflow |
| Track different model training experiments | MLflow |
| Maintain dataset versions | DVC |
| Maintain trained model versions | MLflow |
| Automatically deploy an approved trained model | Kubeflow |
| Detect model performance degradation | Evidently AI |
| Detect changes in incoming data distribution | Evidently AI |
| Automate model retraining when required | Apache Airflow |

**Example:** An email spam detection model initially has 95% accuracy, but after three months its accuracy drops to 80%. MLOps helps detect this degradation, retrain the model, and deploy an improved version.

**4. LLMOps — Large Language Model Operations**

Purpose: Manage and optimize LLM-powered applications.

| Practical use case | Example tool |
|---|---|
| Monitor input and output token consumption | Langfuse |
| Calculate LLM API costs | Langfuse |
| Measure LLM response latency | LangSmith |
| Evaluate answer quality and relevance | Ragas |
| Detect hallucinations | DeepEval |
| Maintain different prompt versions | Langfuse |
| Compare responses from different LLMs | Promptfoo |
| Evaluate RAG retrieval and answer accuracy | Ragas |
| Trace AI agent tool calls and failures | LangSmith |
| Test resistance to prompt injection | Garak |

**Example:** An AI chatbot consumes 10,000 tokens per request, takes 8 seconds to respond, and sometimes generates incorrect answers. LLMOps helps identify and address these problems.

**5. AIOps — Artificial Intelligence for IT Operations**

Purpose: Use AI and machine learning to detect, diagnose, predict, and resolve IT operational problems.

| Practical use case | Example tool |
|---|---|
| Identify why a website suddenly becomes slow | Dynatrace |
| Detect unusual CPU or memory utilization | Datadog Watchdog |
| Correlate multiple server alerts | BigPanda |
| Identify root causes of application failures | Dynatrace |
| Forecast potential disk capacity problems | IBM Instana / Turbonomic |
| Detect abnormal database response times | Dynatrace |
| Reduce duplicate and unnecessary alerts | BigPanda |
| Trigger automated remediation workflows | PagerDuty AIOps |
| Identify unusual patterns in application logs | Elastic ML |

**Example:** A dashboard's response time increases from 500 ms to 8 seconds. An AIOps platform can correlate application traces, database queries, server metrics, and logs to identify the likely root cause.

**6. Other important types of Ops**

| Type | Purpose | Practical example |
|---|---|---|
| DataOps | Data pipeline management | Automatically validate and transform customer data |
| GitOps | Git-driven infrastructure and deployment | Deploy Kubernetes changes automatically from GitHub |
| FinOps | Cloud cost optimization | Identify unused EC2 instances and reduce AWS bills |
| CloudOps | Cloud infrastructure management | Manage cloud backups, scaling, and availability |
| SecOps | Operational security management | Detect suspicious server login attempts |
| NetOps | Network operations | Monitor network latency and connectivity |
| PlatformOps | Internal development platform management | Provide standardized deployment environments to developers |

**7. Key differences at a glance**

| Activity | DevOps | DevSecOps | MLOps | LLMOps | AIOps |
|---|---|---|---|---|---|
| Automate application deployment | ✅ | ✅ | — | — | — |
| Scan code vulnerabilities | — | ✅ | — | — | — |
| Scan vulnerable dependencies | — | ✅ | — | — | — |
| Monitor ML model accuracy | — | — | ✅ | — | — |
| Detect model drift | — | — | ✅ | — | — |
| Monitor token consumption | — | — | — | ✅ | — |
| Evaluate LLM answer quality | — | — | — | ✅ | — |
| Optimize prompt cost | — | — | — | ✅ | — |
| Monitor server infrastructure | ✅ | — | — | — | ✅ |
| AI-driven root cause analysis | — | — | — | — | ✅ |
| Predict infrastructure anomalies | — | — | — | — | ✅ |

*The table represents primary responsibilities. These practices can overlap.*

**8. Easy way to remember**

- **DevOps:** How to deploy software faster and reliably?
- **DevSecOps:** How to ensure software is secure?
- **MLOps:** How to ensure ML models remain accurate?
- **LLMOps:** How to ensure LLM answers are accurate, fast, and cost-efficient?
- **AIOps:** How to use AI to identify, predict, and resolve IT infrastructure problems?

**Important distinction:** LLMOps manages AI applications, whereas AIOps uses AI to manage IT operations.

---

## Module 2 — Version Control System (Git & GitHub)

### Short-Answer Questions

#### 1. Define VCS and distinguish centralized vs distributed VCS. *(2)*

A **Version Control System (VCS)** is software that tracks changes to files over time, allowing multiple people to collaborate and revert to previous versions.

- **Centralized VCS** (e.g. SVN) — one central server holds the full history; clients only have a working copy. Single point of failure.
- **Distributed VCS** (e.g. Git) — every clone has the complete repository history, so developers can work offline and there's no single point of failure.

#### 2. State the purpose of `git commit`, `git push`, `git pull`. *(2)*

- **`git commit`** — saves staged changes permanently into the local repository history with a message.
- **`git push`** — uploads local commits to a remote repository (e.g. GitHub).
- **`git pull`** — downloads and merges changes from the remote repository into the local branch (it is fetch + merge).

#### 3. Define "merge conflict" and "cherry-pick". *(2)*

- **Merge conflict** — occurs when Git cannot automatically combine changes because the same lines in a file were edited differently in two branches; manual resolution is required.
- **Cherry-pick** — the ability to apply a single specific commit from one branch onto another, without merging the entire branch.

#### 4. Differentiate `git fetch` and `git pull`. *(2)*

`git fetch` only downloads new commits/branches from the remote into your local repo without merging them into your working branch — you can inspect changes first.

`git pull` = `git fetch` + automatic `git merge`, immediately updating your current branch.

---

### Long-Answer Questions

#### 1. Explain the steps to create, clone, and update a Git repository. *(5)*

**Practical steps:**

```bash
# Initialize a new repo
git init

# Clone an existing remote repo
git clone https://github.com/user/repo.git

# Check status of changes
git status

# Stage changes
git add file.txt        # or git add .

# Commit staged changes
git commit -m "Added feature X"

# Push to remote
git push origin main

# Update local repo with remote changes
git pull origin main
```

**Flow:** working directory → staging area (`add`) → local repository (`commit`) → remote repository (`push`).

#### 2. Describe branching and merging strategies, with emphasis on Git Flow. *(10)*

**What it is:** Branching lets developers work on features/fixes in isolation without disturbing the stable main codebase; merging later combines that work back.

**Git Flow model — branch types:**

| Branch | Purpose |
|---|---|
| `main`/`master` | Always production-ready code. |
| `develop` | Integration branch where features are combined. |
| `feature/*` | Created from `develop` for new features; merged back into `develop` when done. |
| `release/*` | Created from `develop` when preparing a new release; used for final testing/bug fixing. |
| `hotfix/*` | Created from `main` to urgently fix production bugs; merged into both `main` and `develop`. |

**Example flow:**

```
feature/login  --> merge --> develop --> release/1.0 --> merge --> main
```

This structure keeps production code stable while allowing parallel feature development.

#### 3. Differentiate Git rebase vs merge, and justify which is suitable for a clean history. *(5)*

| Criteria | Merge | Rebase |
|---|---|---|
| History | Creates a new "merge commit"; preserves branch history as-is | Rewrites commit history by moving commits onto the tip of another branch |
| Commit graph | Can look cluttered with many branches | Produces a clean, linear history |
| Safety | Safe for shared/public branches | Risky on shared branches (rewrites history) — should only be used on local/private branches |

**Justification:** rebase is preferable for a clean, linear history on feature branches before merging into develop/main, but merge is safer for shared branches where history must not be rewritten.

#### 4. Illustrate how a merge conflict occurs and the steps to resolve it. *(10)*

**Example scenario:**

- Branch `main` has line: `version = 1.0`
- Branch `feature` changes the same line to: `version = 2.0`
- When you try `git merge feature`, Git cannot decide which version is correct → merge conflict.

Git marks the file:

```
<<<<<<< HEAD
version = 1.0
=======
version = 2.0
>>>>>>> feature
```

**Resolution steps:**

1. Open the conflicted file; locate the `<<<<<<<`, `=======`, `>>>>>>>` markers.
2. Manually edit the file to keep the correct/combined content, remove the markers.
3. Stage the resolved file: `git add file.txt`
4. Complete the merge: `git commit`
5. Push the resolved branch: `git push`

#### 5. Explain the role of Pull Requests, Issues, and Git Hooks. *(5)*

- **Pull Request (PR)** — a formal request to merge changes from one branch into another (e.g. `feature` → `main`), allowing code review and discussion before merging — core to team collaboration.
- **Issues** — used to track bugs, feature requests, or tasks; can be linked to commits/PRs for traceability.
- **Git Hooks** — scripts that run automatically at specific Git events (e.g. pre-commit, pre-push) — used to enforce rules like running tests or linting code before a commit is allowed.

---

### FAQ

#### Q. Why is Git called version control?

Git is a version control system. GitHub is a platform for hosting and collaborating on Git repositories.

- **Version** means a saved state of your project. In Git, you save that state by making a commit.
- **Control** means you can compare versions, see who changed what, and undo a change if it causes a problem.

| Tool | What it does |
|---|---|
| Git | Records and manages the history of your code. You can commit, compare, and undo changes on your laptop. |
| GitHub | Hosts your Git repository online so your team can share code, review changes in pull requests, and run CI checks before merging. |

**Example**

You add profile photo uploads to your Laravel app and save the change with `git commit`. Git records the change in your project history. Then you use `git push` to send the commit to GitHub, where a teammate can review it before merging.

---

## Module 3 — Continuous Integration (CI)

### Short-Answer Questions

#### 1. Define CI and state its main objective. *(2)*

**Continuous Integration (CI)** is the practice of developers frequently merging their code changes into a shared repository, where each merge automatically triggers a build and test run.

**Objective:** to detect integration bugs early, by validating every small change immediately instead of waiting for a big "integration day."

#### 2. List the components of Jenkins architecture. *(2)*

1. **Jenkins Master** — schedules builds, manages configuration, dispatches jobs.
2. **Jenkins Slave/Agent (Node)** — executes the actual build/test jobs.
3. **Plugins** — extend Jenkins functionality (Git, Maven, Docker integration).
4. **Build Executors** — the worker threads on an agent that run jobs.

#### 3. Define a Jenkinsfile and state its purpose. *(2)*

A **Jenkinsfile** is a text file (written in Groovy-based DSL) that defines an entire CI/CD pipeline as code — stages like Build, Test, Deploy — stored in the project's version control. Its purpose is to make the pipeline versioned, repeatable, and reviewable like any other code.

#### 4. Name any three CI tools other than Jenkins. *(2)*

GitHub Actions, GitLab CI/CD, CircleCI (also Travis CI, Bamboo).

#### 5. Why can't a team just rely on developers manually building and testing before every merge, instead of using a CI tool? *(2)*

Because manual checks don't scale and aren't reliable:

- They get **skipped** under deadline pressure.
- Each developer tests only on their own machine — "works on my machine" bugs slip through.
- Nobody notices a conflict between two people's changes until both are merged — by then it's expensive to trace.

A CI tool removes the human from that loop: every push automatically triggers the **same** build + test steps, on a **clean, consistent environment**, within minutes — so broken code is caught immediately, not discovered days later.

**Popular CI tools and how they differ:**

| Tool | Where it runs | Config file | Known for |
|---|---|---|---|
| **GitHub Actions** | GitHub-hosted / self-hosted runners | `.github/workflows/*.yml` | Lives right next to the code; huge marketplace of ready-made actions; easiest to start with on a GitHub repo. |
| **Jenkins** | Self-hosted (you run the server) | `Jenkinsfile` (Groovy DSL) | Most flexible and plugin-rich, but you own the setup, scaling, and maintenance. |
| **GitLab CI/CD** | GitLab-hosted / self-hosted runners | `.gitlab-ci.yml` | Built directly into GitLab; strong built-in Docker/Kubernetes pipeline support. |
| **CircleCI** | Cloud-hosted | `.circleci/config.yml` | Known for fast, easily parallelized builds; popular with open-source and startups. |
| **Azure Pipelines** | Cloud-hosted (Azure DevOps) / self-hosted agents | `azure-pipelines.yml` | Strong fit for .NET and Azure-deployed apps, but works with any language/platform. |

---

### Long-Answer Questions

#### 1. Explain the Jenkins Master-Slave architecture with a diagram. *(10)*

**What it is:** Jenkins uses a distributed architecture where one Master coordinates work and multiple Slave/Agent nodes actually execute it — this allows parallel builds across different environments (e.g. different OS).

**Diagram:**

```
          +-----------------+
          |  Jenkins Master  |
          | (schedules jobs) |
          +--------+--------+
                   |
     -------------------------------
     |              |              |
  +--v---+     +----v----+   +-----v----+
  |Agent1|     | Agent 2 |   | Agent 3  |
  |(Linux)|    |(Windows)|   | (Docker) |
  +------+     +---------+   +----------+
```

**Working steps:**

1. Developer pushes code → triggers Jenkins job via webhook.
2. Master receives the trigger, checks job configuration.
3. Master assigns the job to an available Agent/Slave based on labels (OS, tools needed).
4. Agent checks out code, runs build/test steps, reports results back to Master.
5. Master displays build status/logs on its dashboard and notifies the team (email/Slack).

**Practical example: a Laravel CI/CD pipeline across three Jenkins agents**

Suppose you have a Laravel application and want Jenkins to:

1. Download code from GitHub.
2. Install dependencies.
3. Run tests.
4. Build a Docker image.
5. Deploy the application.

We will use **one Jenkinsfile and three Jenkins agents.**

**1. Architecture**

```
          +----------------------------------+
          |           Jenkins Master           |
          | Reads Jenkinsfile · Schedules jobs |
          |         · Collects results         |
          +------------------+-----------------+
                              |
                 Assigns pipeline stages to agents
                              |
     -----------------------------------------------------
     |                       |                           |
+----v-----+           +-----v-----+               +-----v-----+
| Agent 1  |           |  Agent 2  |               |  Agent 3  |
|  Build   |           |   Test    |               |  Deploy   |
| Composer |           |   PHPUnit |               |  Docker   |
|  install |           |   tests   |               |deployment |
+----------+           +-----------+               +-----------+
```

**2. Jenkinsfile (complete example)**

Create a file named `Jenkinsfile` in your Laravel GitHub repository.

```groovy
pipeline {

    agent none

    stages {

        stage('Build') {
            agent {
                label 'build-agent'
            }

            steps {
                echo 'Running Build on Agent 1'

                sh 'composer install --no-interaction'

                sh 'npm install'

                sh 'npm run build'

                echo 'Build completed!'
            }
        }

        stage('Test') {
            agent {
                label 'test-agent'
            }

            steps {
                echo 'Running Tests on Agent 2'

                sh 'php artisan test'

                echo 'Tests completed!'
            }
        }

        stage('Deploy') {
            agent {
                label 'deploy-agent'
            }

            steps {
                echo 'Deploying on Agent 3'

                sh 'docker build -t laravel-app:latest .'

                sh 'docker compose up -d'

                echo 'Deployment completed!'
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
```

**3. Understand what happens**

**Step 1 — Jenkins Master:**

```groovy
pipeline {
    agent none
}
```

Meaning: the Jenkins controller will not execute pipeline steps itself. Each stage will use a designated agent.

**Step 2 — Build on Agent 1:**

```groovy
agent {
    label 'build-agent'
}
```

Jenkins looks for an available agent with the label `build-agent`. It executes:
- `composer install`
- `npm install`
- `npm run build`

**Step 3 — Test on Agent 2:**

```groovy
agent {
    label 'test-agent'
}
```

Jenkins assigns the testing stage to Agent 2. It executes:
- `php artisan test`

**Step 4 — Deploy on Agent 3:**

```groovy
agent {
    label 'deploy-agent'
}
```

Jenkins assigns deployment to Agent 3. It executes:
- `docker build -t laravel-app:latest .`
- `docker compose up -d`

**4. How to configure agents in Jenkins?**

Go to: **Jenkins Dashboard → Manage Jenkins → Nodes → New Node**

Create three agents:

| Agent name | Label | Installed software |
|---|---|---|
| Agent-1 | build-agent | PHP, Composer, Node.js |
| Agent-2 | test-agent | PHP, Composer |
| Agent-3 | deploy-agent | Docker, Docker Compose |

Configure their connection method (SSH or inbound agent), credentials, remote directory, and executors.

**5. Important practical point: how does code reach each agent?**

This is very important! Each agent needs access to the application source code. In this example, the Jenkinsfile alone does not transfer the workspace between agents. A simple solution is to clone the repository separately on every agent. For example, add this step at the beginning of each stage:

```groovy
git branch: 'main',
    url: 'https://github.com/username/laravel-app.git'
```

For private repositories, configure Git credentials in Jenkins. Also, if deployment depends on files generated during the build, you should transfer those files using Jenkins `stash`/`unstash` or an artifact repository.

**6. Final execution flow**

```
GitHub (code push)
       ↓
Jenkins Master — schedules pipeline stages
       ↓
Agent 1 — Build Laravel application (composer install, npm install, npm run build) → Build successful
       ↓
Agent 2 — Run automated tests (php artisan test) → Tests passed
       ↓
Agent 3 — Deploy using Docker (docker build, docker compose up -d) → Deployment successful
       ↓
Application deployed successfully!
```

**Interview takeaway:** Jenkins Master decides what should run and where. Jenkins Agents actually execute the commands on their respective machines.

#### 2. Differentiate Freestyle jobs vs Pipeline jobs (Declarative vs Scripted). *(5)*

| Criteria | Freestyle Job | Pipeline Job |
|---|---|---|
| Definition | Configured via Jenkins UI (point-and-click) | Defined as code in a Jenkinsfile |
| Version control | Not stored in repo by default | Stored and versioned with source code |
| Complexity | Simple, single-task jobs | Supports complex multi-stage workflows |
| Pipeline syntax | N/A | Declarative (structured, easy `pipeline{}` syntax) or Scripted (flexible Groovy code using `node{}`) |
| Reusability | Low | High — can be shared, reviewed, reused |

#### 3. Describe steps to integrate Jenkins with Git, Maven, and Docker. *(10)*

1. **Install plugins:** Git plugin, Maven Integration plugin, Docker plugin in Jenkins.
2. **Configure Git:** In job config, set the repository URL and credentials under "Source Code Management."
3. **Configure Maven:** Specify the Maven installation path (Manage Jenkins → Global Tool Configuration) and add build goals (`clean install`) in the job.
4. **Write Jenkinsfile stages:**

   ```groovy
   pipeline {
       agent any
       stages {
           stage('Checkout') {
               steps { git 'https://github.com/user/repo.git' }
           }
           stage('Build') {
               steps { sh 'mvn clean package' }
           }
           stage('Docker Build & Push') {
               steps {
                   sh 'docker build -t myapp:latest .'
                   sh 'docker push myapp:latest'
               }
           }
       }
   }
   ```

5. **Trigger:** Set up a GitHub webhook so every push automatically starts this pipeline.
6. **Result:** code is pulled, built with Maven, packaged into a Docker image, and pushed to a registry — fully automated.

#### 4. Explain build triggers and webhooks with an example. *(5)*

Build triggers define when a Jenkins job should run automatically — e.g. "Poll SCM" (check repo periodically), "Build periodically" (cron schedule), or "GitHub webhook trigger."

**Webhook:** a mechanism where GitHub/GitLab sends an HTTP POST request to Jenkins the instant a specific event occurs (like a push or PR).

**Example:** A developer pushes code to the main branch on GitHub → GitHub immediately sends a webhook notification to Jenkins' endpoint → Jenkins instantly starts the build job, instead of waiting for the next scheduled poll. This gives near real-time CI feedback.

#### 5. Compare Jenkins with GitHub Actions and GitLab CI/CD; justify suitability for a cloud-native project. *(5)*

| Criteria | Jenkins | GitHub Actions | GitLab CI/CD |
|---|---|---|---|
| Hosting | Self-hosted (needs server setup) | Cloud-native, built into GitHub | Cloud-native, built into GitLab |
| Configuration | Jenkinsfile (Groovy) | YAML workflow file (`.github/workflows`) | YAML file (`.gitlab-ci.yml`) |
| Setup effort | High (install, configure plugins, maintain server) | Low (no server to manage) | Low (integrated with GitLab) |
| Scalability | Manual scaling of agents | Auto-scaled cloud runners | Auto-scaled cloud runners |
| Best for | Complex, customizable, on-prem pipelines | Projects already hosted on GitHub | Projects already hosted on GitLab |

**Justification:** For a cloud-native project, GitHub Actions or GitLab CI/CD is more suitable because they require no separate server to maintain, scale automatically, and integrate natively with the repository — reducing operational overhead compared to self-hosted Jenkins.

---

### FAQ

#### Q. How does a CI/CD pipeline help developers and operations teams work together? Explain each team's role with practical GitHub Actions examples.

A CI/CD pipeline removes the need for developers and operations to coordinate manually at every step. Instead, both teams define their part of the process once, as code, inside the same pipeline — and from then on, every code change automatically flows through both teams' rules without anyone needing to be asked or chased.

**Developer's role in the pipeline:**

- Writes the application code and pushes it to a shared repository (e.g. GitHub).
- Defines the CI (Continuous Integration) stages — how the code should be built and tested — since developers know the codebase best.
- Fixes issues flagged by automated checks before the code can proceed.

**Operations' role in the pipeline:**

- Defines the CD (Continuous Deployment/Delivery) stages — how and where the application should actually run (servers, containers, environments, secrets, scaling rules).
- Sets up the production/staging environment and monitoring that the pipeline deploys into.
- Defines safety rules (required checks, approvals, rollback steps) that protect production.

**Practical GitHub Actions example:**

```yaml
name: CI-CD Pipeline
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
jobs:
  build-and-test:              # Developer's responsibility
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: npm install
      - name: Run unit tests
        run: npm test
      - name: Lint code
        run: npm run lint

  deploy:                      # Operations' responsibility
    needs: build-and-test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Deploy to server
        run: ./deploy.sh
      - name: Notify monitoring system
        run: curl -X POST https://monitoring.example.com/deploy-event
```

**How this shows the two teams working together:**

1. A developer opens a pull request. The `build-and-test` job — written around the developer's knowledge of the code — runs automatically and reports pass/fail directly in the PR.
2. If tests or linting fail, the PR is blocked; the developer fixes the code without needing operations to step in.
3. Once merged to `main`, the `deploy` job — written around operations' knowledge of the production environment — runs automatically, deploying to the server operations configured and notifying the monitoring system operations set up.
4. Because `deploy` uses `needs: build-and-test`, operations' deployment step can never run on code that failed the developer's tests — the pipeline itself enforces the handoff rule both teams agreed on.
5. Both teams see the same GitHub Actions log, so there is one shared source of truth for what happened at every stage, instead of each team working from separate, disconnected information.

In short, the pipeline turns "developers write code, operations run it" from a manual handover into an automated contract: each team's rules are written once as pipeline steps, and every single change is checked against both sets of rules without either team having to manually verify the other's work.

#### Additional practical scenarios — CI/CD bridging developers and operations

A CI/CD pipeline bridges developers and operations by turning requirements both teams agree on into automated checks. Developers get feedback on their changes, and operations can see what passed before a release goes live.

**1. Catch a production PHP version mismatch**

A developer adds a Laravel dependency that requires PHP 8.5. Operations shares that the production server still runs PHP 8.4. CI runs `composer install` and `php artisan test` using PHP 8.4. If the dependency install fails, the developer and operations team can decide whether to use a compatible package or schedule a PHP upgrade before merging.

**2. Check a database migration before release**

A developer adds a unique constraint to prevent duplicate vehicle registrations in MotoShare. Operations points out that older records may already contain duplicates. CI runs the migration on a test database seeded with representative old records, including duplicates. If the migration fails, the developer adds a cleanup step, and operations reviews how duplicate records will be handled before deployment.

**3. Verify that background jobs actually run**

A developer adds a booking confirmation email that Laravel puts on a Redis queue. Operations configures the staging queue worker and a test email inbox. After deployment, CD creates a test booking and checks whether the email arrives. If it never arrives, the developer checks the job logs while operations checks whether the worker is running and listening to the correct queue. Production deployment waits for the check to pass.

**4. Test a deployment through the actual web server**

A developer adds a new `/api/bookings` endpoint. Operations maintains the Apache configuration in staging. After deployment, CD sends a request through the staging domain and verifies the expected response. If Laravel's tests pass but the staging URL returns a 404, the developer checks the Laravel route and operations checks Apache's rewrite rules. Both teams use the same failed request to investigate.

**5. Roll back a release that fails its health check**

A developer adds a startup check for a required environment variable. Operations configures the deployment workflow to keep the previous release available. After deploying, CD calls the app's health endpoint. If the new release fails because the variable is missing, the workflow restores the previous release. The developer and operations team review the deployment logs, fix the configuration, and retry.

In each case, developers and operations agree on what must work, and the pipeline gives both teams a result they can use to decide whether to merge, deploy, or roll back.

| Scenario | How developers and operations work together | What GitHub Actions checks |
|---|---|---|
| 1. Prevent a slow dashboard | The developer optimizes the database queries. Operations shares what a realistic account looks like, such as a user with 100 trips. Both agree on the maximum number of queries the dashboard should make for that test case. | CI seeds 100 trips and checks the query count. If a change brings back the extra queries, the required check fails and blocks the merge. |
| 2. Verify profile photo permissions | The developer writes a test that uploads and reads back a photo. Operations configures a dedicated test storage bucket with permissions that reflect the app's intended access. | CI runs the upload and read test. If the photo uploads but reading it fails with AccessDenied, both teams use the logs to check the app's storage settings and the bucket permissions. |
| 3. Catch a frontend build failure | The developer adds an image-compression library to the vehicle upload form. Operations specifies the Node.js version used for release builds. | CI uses that Node.js version and runs `npm ci` followed by `npm run build`. If Vite cannot resolve the library, the developer fixes the dependency before merging. |

| Scenario | How developers and operations work together | What GitHub Actions does |
|---|---|---|
| 1. Verify an email feature on staging | The developer adds a password reset test. Operations connects staging to a test inbox so the team can verify delivery. | After deploying to staging, CD requests a reset for a test account and checks that the email arrives. If it fails, the developer checks the application logs and operations checks the mail configuration. The production deployment waits. |
| 2. Release with production approval | The developer reviews the staging test results. Operations confirms that the production environment is ready and approves the release. | CD pauses at the approval step, then deploys the same build that passed staging checks and verifies that the live app responds. Both teams can see which version went live and how the deployment went. |

#### Q. How do you build Java, Laravel, Flutter, and React projects?

Source code is the code developers write, such as `.java` or `.php` files. During the **Build** phase, a tool turns that code into an output the team can run or deploy — compiled classes, a packaged JAR, installed dependencies, or a production-ready bundle of frontend assets.

**Build/compile command, one line per project:**

- **Java** — `javac Main.java` compiles Java source into a `.class` file.
- **Maven** — `mvn package` compiles a Java project and packages it as a JAR or WAR, depending on the project configuration.
- **Gradle** — `./gradlew build` compiles, tests, and packages the project using the Gradle wrapper. On Windows, use `gradlew.bat build`.
- **Laravel** — Run `composer install` to install PHP dependencies. If the app uses Vite, run `npm ci` and `npm run build` to build frontend assets.
- **Flutter** — Run `flutter pub get` to install dependencies, then `flutter build apk` for Android or `flutter build web` for the web.
- **React** — Run `npm ci` to install dependencies and `npm run build` to create the production build defined by the project.

**How Maven and Gradle automate a Java build:** instead of manually running `javac` on every file, `mvn package` or `./gradlew build` reads a project file (`pom.xml` or `build.gradle`), resolves and downloads dependencies, compiles all source files in the right order, runs the configured tests, and packages everything into a single deployable artifact (e.g. `.jar`) — all with one command.

**A single CI workflow, covering all four projects with conditional steps:**

Each `if:` checks whether a project file exists (e.g. `pom.xml` for Maven, `artisan` for Laravel), and only the matching build step runs. This assumes the project files are at the repository root.

```yaml
# .github/workflows/build.yml
name: Build project

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      # Laravel
      - name: Set up PHP and Composer
        if: ${{ hashFiles('artisan') != '' && hashFiles('composer.json') != '' }}
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
          tools: composer:v2

      - name: Install Laravel dependencies
        if: ${{ hashFiles('artisan') != '' && hashFiles('composer.json') != '' }}
        run: composer install --no-interaction

      # React or Laravel frontend
      - name: Set up Node.js
        if: ${{ hashFiles('package-lock.json') != '' }}
        uses: actions/setup-node@v4
        with:
          node-version: '22'

      - name: Build frontend assets
        if: ${{ hashFiles('package-lock.json') != '' }}
        run: |
          npm ci
          npm run build

      # Java
      - name: Set up Java
        if: ${{ hashFiles('pom.xml', 'gradlew', 'Main.java') != '' }}
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Build with Maven
        if: ${{ hashFiles('pom.xml') != '' }}
        run: mvn -B package

      - name: Build with Gradle
        if: ${{ hashFiles('gradlew') != '' }}
        run: bash ./gradlew build

      - name: Compile standalone Java
        if: ${{ hashFiles('Main.java') != '' && hashFiles('pom.xml', 'gradlew') == '' }}
        run: javac Main.java

      # Flutter
      - name: Set up Flutter
        if: ${{ hashFiles('pubspec.yaml') != '' }}
        uses: subosito/flutter-action@v2
        with:
          channel: stable

      - name: Build Flutter web app
        if: ${{ hashFiles('pubspec.yaml') != '' }}
        run: |
          flutter pub get
          flutter build web
```

For example, a Laravel + Vite project runs both the Composer and frontend steps. A Maven project runs the Java setup and `mvn -B package`. This example assumes `package.json` defines a `build` script and the Flutter project supports web builds. If a project lives in a subfolder, set `working-directory` on its `run` steps so the commands execute where its configuration files are.

**Interview answer:** "Each ecosystem has its own build command — `mvn package`/`./gradlew build` for Java, `composer install` + `npm run build` for Laravel, `flutter build apk`/`web` for Flutter, and `npm run build` for React — but they all do the same job: turn source code into a tested, deployable artifact. In CI, I detect which project files are present (`pom.xml`, `artisan`, `pubspec.yaml`, `package.json`) and run only the matching build steps, so one pipeline can build several project types."

#### Q. What would you do if your CI/CD pipeline failed during a peak sale?

**Interview answer:** "My first priority is to keep customers able to browse and place orders. I'd check which pipeline stage failed and whether shoppers are affected."

| Where it failed | What I would do |
|---|---|
| CI fails before deployment | Keep the current production version running. Check the build or test logs, fix the issue, and rerun the pipeline. |
| CD fails before switching live traffic | Stop the release and confirm the current version is still healthy. Investigate the failed deployment step. |
| CD fails after the new version receives traffic | Check checkout success rates, error rates, and response times. If customers are affected, route traffic back to the last healthy version when it's safe. If a database migration makes rollback unsafe, apply a targeted fix to restore service. |

**Example:** During a sale, checkout starts returning 500 errors just after a release. I'd stop the rollout, notify the team, restore the last healthy version if compatible with the current database, and verify that customers can place orders again. Then I'd investigate the deployment logs before retrying the release.

#### Q. Explain Maven lifecycle, pom.xml, and dependencies with examples.

Maven is a build automation and dependency management tool used mainly in Java projects. Think of Maven as a tool that automatically performs tasks such as downloading required Java libraries, compiling Java source code, running test cases, packaging code into JAR or WAR files, installing packages locally, and deploying applications.

**1. What is Maven?**

Suppose you are developing a Java application. Your application needs Java code, MySQL database connectivity, the Spring Boot framework, and JUnit for testing. Without Maven, you would manually download JAR files, add them to your project, compile Java files, and package the application. With Maven, you simply declare the required libraries in `pom.xml`, and Maven manages everything.

```
my-java-app/
│
├── pom.xml
│
└── src/
    ├── main/
    │   └── java/
    │       └── com/example/
    │           └── App.java
    │
    └── test/
        └── java/
            └── com/example/
                └── AppTest.java
```

**What is Maven and why we use it:**

```
Developer                    Apache Maven                     Maven Repositories
 (writes code)   ------->   "Maven" manages the project   <------->  Central Repository
                                 - Downloads dependencies              (Internet)
pom.xml                           automatically                            |
 - Project info  ------->        - Manages build lifecycle               Downloads
 - Dependencies                    (compile, test, package,              dependencies
 - Build config                    install, deploy)                         |
 - Plugins                       - Provides standard project          Build Output
                                    structure                        WAR / JAR file
                                  - Ensures consistency across          (deployable)
                                    projects
```

Why we use Maven: automatic dependency management, a standard build process, a standard project structure, improved productivity (saves time), and easy maintenance & scalability.

**2. What is Maven Lifecycle?**

Maven Lifecycle means the predefined sequence of steps Maven follows to build and manage a Java application. For example, when you execute `mvn package`, Maven automatically performs the required previous steps:

```
Validate → Compile → Test → Package → Create JAR/WAR
```

Maven has three main built-in lifecycles.

**a) Default Lifecycle** — used to build and deploy your application:

1. `validate` — checks whether the project is correct.
2. `compile` — compiles Java source code.
3. `test` — runs unit tests.
4. `package` — creates JAR or WAR.
5. `verify` — checks package quality and integration results.
6. `install` — stores the package in your local Maven repository.
7. `deploy` — publishes the package to a remote repository.

**b) Clean Lifecycle** — removes previously generated build files (`mvn clean`). Main phases: `pre-clean`, `clean`, `post-clean`.

**c) Site Lifecycle** — generates project documentation and reports (`mvn site`). Main phases: `pre-site`, `site`, `post-site`, `site-deploy`.

**Important Maven commands:**

| Command | What it does |
|---|---|
| `mvn validate` | Validates project |
| `mvn compile` | Compiles code |
| `mvn test` | Runs tests |
| `mvn package` | Creates JAR/WAR |
| `mvn verify` | Runs verification checks |
| `mvn install` | Installs package locally |
| `mvn deploy` | Publishes package remotely |
| `mvn clean` | Deletes target directory |
| `mvn clean package` | Cleans and builds package |

**Important concept:** Maven executes all lifecycle phases up to the phase you specify. For example, `mvn package` automatically executes `validate → compile → test → package`. You don't need to execute each command separately.

**3. What is pom.xml?**

`pom.xml` stands for Project Object Model. It is the main configuration file of a Maven project. It tells Maven: what is your project name, which Java version you are using, which libraries you need, which plugins should be used, and how your application should be packaged.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="
         http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <!-- Project Information -->
    <groupId>com.example</groupId>
    <artifactId>my-java-app</artifactId>
    <version>1.0.0</version>

    <!-- Packaging Type -->
    <packaging>jar</packaging>

    <!-- Project Properties -->
    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <!-- Dependencies -->
    <dependencies>

        <!-- MySQL Database Driver -->
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <version>9.2.0</version>
        </dependency>

        <!-- JUnit Testing Library -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.11.4</version>
            <scope>test</scope>
        </dependency>

    </dependencies>

</project>
```

**Understanding important pom.xml elements:**

| Element | Purpose |
|---|---|
| `groupId` | Organization or project group |
| `artifactId` | Project or library name |
| `version` | Project version |
| `packaging` | JAR or WAR |
| `properties` | Reusable configuration values |
| `dependencies` | Required libraries |
| `build` | Build configuration |
| `plugins` | Maven build plugins |

For example:

```xml
<groupId>com.example</groupId>
<artifactId>my-java-app</artifactId>
<version>1.0.0</version>
```

Maven identifies this project as `com.example:my-java-app:1.0.0`. This is called **Maven coordinates**.

**4. What are Maven Dependencies?**

Dependencies are external libraries that your Java application needs to work. For example, suppose you want to connect your Java application to MySQL — you need a MySQL JDBC driver. Without Maven, you would download the JAR manually. With Maven, you add this dependency:

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>9.2.0</version>
</dependency>
```

Now execute `mvn compile`. Maven downloads the required library from a configured repository, such as Maven Central, and makes it available to your project.

**How dependency downloading works:**

```
Your Java Project
       |
    pom.xml
       |
Maven reads dependencies
       |
   Maven Central
       |
Downloads JAR files
       |
Local Maven Repository
       |
Java Application
```

The default local Maven repository is:

- Linux: `~/.m2/repository/`
- Windows: `C:\Users\YourUsername\.m2\repository\`

Maven reuses downloaded dependencies instead of downloading them every time.

**5. Types of Dependency Scope**

Maven provides different dependency scopes to control where a library is available.

| Scope | Meaning |
|---|---|
| `compile` | Available during compilation and runtime. Default scope. |
| `provided` | Available during compilation but expected from the runtime environment. |
| `runtime` | Needed at runtime, not compilation. |
| `test` | Available only during testing. |
| `system` | Uses a local JAR path; generally avoid it. |
| `import` | Imports dependency management from a BOM in dependency management. |

**Example 1 — compile dependency** (used during compilation and runtime):

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>9.2.0</version>
</dependency>
```

**Example 2 — test dependency** (used only for testing):

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.11.4</version>
    <scope>test</scope>
</dependency>
```

**Example 3 — provided dependency** (useful when a servlet container provides the API at runtime):

```xml
<dependency>
    <groupId>jakarta.servlet</groupId>
    <artifactId>jakarta.servlet-api</artifactId>
    <version>6.0.0</version>
    <scope>provided</scope>
</dependency>
```

**6. Practical example: build a Java application using Maven**

**Step 1 — create a project:**

```bash
mkdir maven-demo
cd maven-demo
```

**Step 2 — create `pom.xml`:**

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="
         http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.demo</groupId>
    <artifactId>maven-demo</artifactId>
    <version>1.0</version>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

</project>
```

**Step 3 — create the Java file** at `src/main/java/com/demo/App.java`:

```java
package com.demo;

public class App {

    public static void main(String[] args) {

        System.out.println("Hello from Maven!");

    }

}
```

**Step 4 — compile the application:**

```bash
mvn compile
```

Output: `BUILD SUCCESS`. Maven creates:

```
target/
    classes/
        com/
            demo/
                App.class
```

**Step 5 — package the application:**

```bash
mvn package
```

Output:

```
target/
    maven-demo-1.0.jar
```

**Step 6 — run the application.** The JAR created above doesn't contain a configured executable entry point. For this simple example, run the compiled class:

```bash
java -cp target/classes com.demo.App
```

Output: `Hello from Maven!`

**7. Maven vs Jenkins: how they work together (DevOps)**

This is particularly important in CI/CD pipelines. Maven builds your Java application, whereas Jenkins automates the pipeline that runs Maven commands.

**Example workflow:**

```
Developer pushes code to GitHub
             |
          Jenkins
             |
       Git Checkout
             |
         mvn clean
             |
         mvn test
             |
        mvn package
             |
       Generate JAR
             |
       Deploy to Server
```

**Example end-to-end CI/CD pipeline (with code quality and security scanning):**

```
GitHub (source code)
        |
     Jenkins (build the pipeline)
        |
     Maven — compile and run tests on the code
        |
   SonarQube — code quality check
        |
     Trivy — vulnerability scan
        |
     Maven — build package
        |
     Nexus — push artifact
        |
     Docker — build, tag, and push image
        |
  Kubernetes (K8S) — deploy
        |
      Mail — notify team
        |
  Deployed website is live
```

**Example Jenkinsfile:**

```groovy
pipeline {

    agent any

    tools {
        maven 'Maven'
        jdk 'JDK17'
    }

    stages {

        stage('Git Checkout') {
            steps {
                git 'https://github.com/example/maven-demo.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying JAR to server...'
            }
        }

    }
}
```

This is how Maven becomes part of a Jenkins CI/CD pipeline.

**Interview answer:** "Maven Lifecycle defines the steps to build, test, package, and deploy Java applications. `pom.xml` defines project configuration and dependencies — its coordinates (`groupId:artifactId:version`) uniquely identify the project. Dependencies are external libraries my application needs, each with a scope (`compile`, `test`, `provided`, `runtime`, `system`, `import`) that controls when it's available. In a real pipeline, Jenkins drives the process — checkout, `mvn clean compile`, `mvn test`, static analysis with SonarQube, a vulnerability scan with Trivy, `mvn package`, pushing the artifact to Nexus, then building and deploying a Docker image to Kubernetes."

#### Q. What are the different ways to package an application, such as JAR, WAR, and Docker images, and how do they differ?

Packaging means converting application source code into a deployable format that can be executed or deployed on a server.

There are three common packaging formats:

1. **JAR** — Java Archive
2. **WAR** — Web Application Archive
3. **Docker Image** — Containerized application

**1. JAR (Java Archive)**

A JAR file packages Java classes, resources, and metadata into a single file.

**Example use:** Standalone Java applications and Spring Boot applications.

Maven configuration:

```xml
<packaging>jar</packaging>
```

Build command:

```bash
mvn clean package
```

Output:

```
target/
    myapp-1.0.jar
```

Run the application:

```bash
java -jar target/myapp-1.0.jar
```

**2. WAR (Web Application Archive)**

A WAR file packages a Java web application for deployment to a servlet container such as Apache Tomcat.

**Example use:** Traditional Java web applications.

Maven configuration:

```xml
<packaging>war</packaging>
```

Build command:

```bash
mvn clean package
```

Output:

```
target/
    myapp-1.0.war
```

Deploy the WAR file to Tomcat:

```bash
cp target/myapp-1.0.war /opt/tomcat/webapps/
```

Tomcat deploys the application.

**3. Docker Image**

A Docker image packages an application along with its runtime environment and required dependencies.

**Example use:** Deploying Java applications consistently across development, testing, and production environments.

Create a `Dockerfile`:

```dockerfile
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY target/myapp-1.0.jar app.jar

EXPOSE 8080

CMD ["java", "-jar", "app.jar"]
```

Build the Maven application:

```bash
mvn clean package
```

Build the Docker image:

```bash
docker build -t my-java-app:1.0 .
```

Run the Docker container:

```bash
docker run -d -p 8080:8080 --name myapp my-java-app:1.0
```

**Comparison**

| Feature | JAR | WAR | Docker Image |
|---|---|---|---|
| Purpose | Java application packaging | Java web application packaging | Containerized deployment |
| Runtime | Java | Tomcat or compatible server | Docker |
| Extension | `.jar` | `.war` | No fixed extension |
| Deployment | `java -jar` | Tomcat deployment | `docker run` |

**Practical DevOps workflow**

```
Developer writes Java code
          |
       GitHub
          |
        Jenkins
          |
     Maven Build
          |
    mvn clean package
          |
      Generate JAR
          |
    Docker Build
          |
    Docker Image
          |
    Docker Container
          |
     Application Live
```

**Key takeaway:**

- Maven packages your Java application into JAR or WAR.
- Docker packages your application and its runtime environment into an image.
- Jenkins automates the complete build and packaging process.

---

## Unit 5 — Containerization with Docker

### 1. Introduction to Virtualization vs Containerization

**What is it?**

Virtualization runs multiple full "computers" (each with its own OS) on one physical machine using a hypervisor. Containerization instead packages just an application and its dependencies, and runs many of these packages on a single shared OS kernel — lighter and faster than virtualization.

**Definition**

- **Virtualization** — a technology that uses a hypervisor to create multiple isolated Virtual Machines (VMs), each running its own full guest OS, on top of one physical host.
- **Containerization** — a technology that packages an application with its code, libraries, and dependencies into an isolated unit called a container, which shares the host OS kernel instead of carrying its own OS.

*Unfamiliar terms:* **Hypervisor** — software layer that creates and manages VMs (e.g. VMware, VirtualBox). **Kernel** — the core part of an OS that talks directly to hardware.

**Purpose and why we use it**

Both solve the same problem — running multiple isolated applications on one physical server without them interfering with each other. VMs are used when full OS-level isolation is needed (e.g. running Windows and Linux side by side). Containers are used when you want lightweight, fast-starting, portable application packaging — the standard choice for modern microservices and DevOps pipelines.

**How it works**

*Virtualization steps:*

1. Hypervisor installed on physical host (Type 1 — bare metal, or Type 2 — on top of host OS).
2. Each VM gets its own virtual hardware + a full guest OS installed.
3. Applications run inside each guest OS, unaware they are virtualized.

*Containerization steps:*

1. A container engine (e.g. Docker Engine) runs on the host OS.
2. Containers are created from images; they share the host's OS kernel.
3. Each container only includes the application and its dependencies, not a full OS.

**Comparison**

| Criteria | Virtualization (VMs) | Containerization (Containers) |
|---|---|---|
| OS | Each VM has its own full guest OS | Containers share the host OS kernel |
| Size | Heavy (GBs) | Lightweight (MBs) |
| Boot time | Minutes | Seconds |
| Isolation | Strong (full OS-level isolation) | Process-level isolation (lighter) |
| Performance | More overhead (runs full OS) | Near-native performance |
| Use case | Running different OS types together | Microservices, fast CI/CD deployment |

**Real-life example**

Think of an apartment building (physical server). Virtualization is like giving each tenant (VM) a separate house with its own kitchen, plumbing, and utilities (own OS) built from scratch — safe but expensive and slow to build. Containerization is like giving each tenant a separate flat (container) in the same building that shares the building's common plumbing and electricity (host OS kernel) — much faster and cheaper to set up, while tenants still can't interfere with each other.

---

### 2. Docker Architecture (Docker Engine, Daemon, Client)

**What is it?**

Docker architecture is the set of components that work together to let you build, run, and manage containers — a client that takes your commands, and a background engine that actually does the work.

**Definition**

Docker follows a client-server architecture: the **Docker Client** sends commands to the **Docker Daemon** (`dockerd`), which is the background service that builds images, runs containers, and manages networks/volumes. Both together, along with supporting components, form the **Docker Engine**.

**Purpose and why we use it**

This architecture separates "what the user asks for" (client) from "how it is actually done" (daemon), allowing the client and daemon to even run on different machines (e.g. managing a remote Docker host from your laptop).

**How it works**

1. User types a command, e.g. `docker run nginx`, in the Docker Client (CLI).
2. The Client sends this command via REST API to the Docker Daemon (`dockerd`).
3. The Daemon checks if the "nginx" image exists locally.
4. If not, the Daemon pulls the image from Docker Hub (a registry).
5. The Daemon uses `containerd`/`runc` to create and start the container from the image.
6. The Daemon manages the container's lifecycle (networks, volumes, logs) and reports status back to the Client.

**Diagram (describe):**

```
  [Docker Client (CLI)] --REST API--> [Docker Daemon (dockerd)]
                                              |
                               ---------------------------------
                               |            |             |
                          [Images]     [Containers]   [Networks/Volumes]
                                              |
                                      [Docker Hub / Registry]
```

**Worked example**

```bash
docker run -d -p 8080:80 nginx
```

- `docker run` — client command to create and start a container
- `-d` — run in detached (background) mode
- `-p 8080:80` — map host port 8080 to container port 80
- `nginx` — the image to use (pulled from Docker Hub if not present locally)

**Expected output:** a long container ID is printed, and nginx becomes accessible at `http://localhost:8080`.

**Real-life example**

Think of a restaurant: you (the Docker Client) place an order at the counter. The kitchen (Docker Daemon) actually cooks the food — checking if ingredients (images) are in stock, ordering from the supplier (Docker Hub) if not, and preparing the final dish (container). You never cook it yourself; you just place the order and receive the result.

---

### 3. Docker Images, Containers, Volumes, Networks

**What is it?**

An **image** is a read-only template/blueprint for an application. A **container** is a running instance of that image. A **volume** is a place to store data that should survive even if the container is deleted. A **network** lets containers talk to each other and the outside world.

**Definition**

- **Image** — a lightweight, immutable, read-only template containing application code, runtime, libraries, and settings, used to create containers.
- **Container** — a runnable instance of an image — an isolated, running process with its own filesystem, network, and process space.
- **Volume** — a persistent storage mechanism managed by Docker, used to store data outside the container's writable layer so it is not lost when the container stops.
- **Network** — a virtual communication layer that allows containers to communicate with each other and with external systems.

**Purpose and why we use it**

- Images give you a reusable, versioned, portable package — "build once, run anywhere."
- Containers give isolated, lightweight runtime environments.
- Volumes solve the problem that container filesystems are temporary — without volumes, all data (e.g. a database's data) is lost when the container is removed.
- Networks let multi-container applications (e.g. a web app and its database) communicate securely.

**How it works**

1. You build/pull an image (e.g. `docker pull mysql`).
2. You run a container from that image: `docker run`.
3. If persistent data is needed, you attach a volume: `docker run -v mydata:/var/lib/mysql mysql`.
4. If multiple containers need to talk to each other, you create/attach a network: `docker network create mynet`, then run containers with `--network mynet`.

**Comparison**

| Concept | Lifespan | Analogy |
|---|---|---|
| Image | Permanent (until deleted), static | A class (blueprint) in OOP |
| Container | Temporary, runs/stops/is deleted | An object (instance) of that class |
| Volume | Persistent, survives container deletion | External hard drive plugged into the object |
| Network | Persistent, independent of any one container | The office LAN connecting multiple computers |

**Worked example**

```bash
docker volume create mydata
docker network create mynet
docker run -d --name db --network mynet -v mydata:/var/lib/mysql \
    -e MYSQL_ROOT_PASSWORD=pass mysql
docker run -d --name app --network mynet myapp
```

Here, `db` and `app` containers can reach each other by name (e.g. `app` connects to host `db`) because they share the `mynet` network, and MySQL data persists in the `mydata` volume even if the `db` container is removed and recreated.

**Real-life example**

Image = a recipe card. Container = the actual dish cooked from that recipe (you can cook many dishes from one recipe, and throw a dish away without destroying the recipe). Volume = a refrigerator where you store leftover ingredients so they are not lost when you finish cooking. Network = the kitchen's shared counter where multiple dishes (containers) being prepared at once can pass ingredients to each other.

---

### 4. Dockerfile — Writing and Building Images

**What is it?**

A **Dockerfile** is a plain text "recipe" that lists step-by-step instructions for building a Docker image automatically, instead of manually installing software inside a container.

**Definition**

A Dockerfile is a script containing a sequence of instructions (`FROM`, `COPY`, `RUN`, `CMD`, etc.) that Docker reads to automatically assemble a Docker image in layers.

**Purpose and why we use it**

Manually configuring a container every time is slow and error-prone. A Dockerfile makes image creation repeatable, version-controlled, and shareable — anyone with the Dockerfile can rebuild the exact same image.

**How it works (steps)**

1. Write a Dockerfile with instructions in order.
2. Run `docker build -t myimage:1.0 .` — Docker reads the Dockerfile from top to bottom.
3. Each instruction creates a new, cached "layer" on top of the previous one.
4. The final result is a complete image, tagged as specified (`myimage:1.0`).
5. Run a container from it: `docker run myimage:1.0`.

**Worked example**

```dockerfile
# Dockerfile for a simple Node.js app
FROM node:18-alpine        # base image
WORKDIR /app                # set working directory inside container
COPY package.json .         # copy dependency file
RUN npm install             # install dependencies (runs during build)
COPY . .                    # copy rest of the application code
EXPOSE 3000                 # document the port the app uses
CMD ["node", "server.js"]   # command to run when container starts
```

**Build and run:**

```bash
docker build -t mynodeapp:1.0 .
docker run -p 3000:3000 mynodeapp:1.0
```

**Expected output:** Docker prints each layer being built ("Step 1/6 ... Step 6/6"), then the final image ID; running the container starts the Node server, accessible at `http://localhost:3000`.

**Real-life example**

A Dockerfile is like a baking recipe: "preheat oven (`FROM`), add flour (`COPY`), mix ingredients (`RUN`), bake at 180°C (`CMD`)." Anyone who follows the exact same recipe gets the exact same cake (image) every time, regardless of who bakes it.

---

### 5. Docker Compose — Multi-Container Applications

**What is it?**

Docker Compose lets you define and run an application made up of multiple containers (e.g. a web server + a database) together, using one simple configuration file instead of running many separate `docker run` commands.

**Definition**

Docker Compose is a tool that uses a YAML file (`docker-compose.yml`) to define multi-container applications — specifying each service, its image, ports, volumes, networks, and dependencies — and manages their entire lifecycle with single commands.

**Purpose and why we use it**

Real applications rarely run as a single container; they need a web server, a database, a cache, etc., all working together. Compose avoids manually starting each container in the right order with the right settings, and lets the whole stack be started/stopped as one unit.

**How it works**

1. Define all services in `docker-compose.yml`.
2. Run `docker-compose up` — Compose reads the file, creates a shared network, and starts all defined containers in the correct order.
3. Run `docker-compose down` — stops and removes all containers, networks (and optionally volumes) created by Compose.

**Worked example**

```yaml
# docker-compose.yml
version: "3.8"
services:
  web:
    build: .
    ports:
      - "5000:5000"
    depends_on:
      - db
  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: pass
    volumes:
      - dbdata:/var/lib/mysql
volumes:
  dbdata:
```

**Command:**

```bash
docker-compose up -d
```

**Expected output:** Compose creates a network, pulls/builds both images, starts `db` first (since `web` `depends_on` it), then `web` — both reachable by service name (`db`, `web`) on the shared Compose network.

**Real-life example**

Think of a restaurant kitchen with multiple stations — grill, salad bar, dessert counter — that must all open together and work in coordination to serve a meal. Docker Compose is the single "opening checklist" that starts every station in the right order and connects them, instead of you manually switching on each station one by one.

---

### 6. Docker Hub — Pushing/Pulling Images

**What is it?**

Docker Hub is a public (and private) cloud registry — like an app store for Docker images — where you can store, share, and download container images.

**Definition**

Docker Hub is a cloud-based container image registry service that allows users to push (upload) and pull (download) Docker images, enabling distribution and reuse of pre-built images across machines and teams.

**Purpose and why we use it**

Rebuilding every image from scratch on every machine is wasteful. A registry lets a team build an image once, push it to a central location, and pull the exact same image on any server, laptop, or CI pipeline — ensuring consistency.

**How it works (steps)**

1. Create an account on `hub.docker.com`.
2. Log in from CLI: `docker login`.
3. Tag your local image with your Docker Hub username: `docker tag myapp:1.0 username/myapp:1.0`.
4. Push it: `docker push username/myapp:1.0`.
5. On any other machine, pull it: `docker pull username/myapp:1.0`.
6. Run it: `docker run username/myapp:1.0`.

**Worked example**

```bash
docker login
docker tag mynodeapp:1.0 rakesh/mynodeapp:1.0
docker push rakesh/mynodeapp:1.0
# on another machine:
docker pull rakesh/mynodeapp:1.0
docker run -p 3000:3000 rakesh/mynodeapp:1.0
```

**Expected output:** push shows upload progress for each layer; pull on the other machine shows download progress, after which the container runs identically to the original machine.

**Real-life example**

Docker Hub is like a public cloud photo-storage app (e.g. Google Photos). You "push" (upload) your photo (image) once, and then "pull" (download) the exact same photo on any other device logged into the same account — no need to retake (rebuild) the photo each time.

---

### 7. Docker Commands (run, exec, ps, logs, inspect, etc.)

**What is it?**

These are the everyday CLI commands used to create, inspect, debug, and manage Docker containers and images.

**Definition and purpose of key commands**

| Command | Purpose |
|---|---|
| `docker run <image>` | Creates and starts a new container from an image. |
| `docker ps` | Lists currently running containers (`docker ps -a` shows all, including stopped ones). |
| `docker exec -it <container> <command>` | Runs a command inside an already running container (commonly used to open a shell for debugging). |
| `docker logs <container>` | Shows the stdout/stderr output/logs of a container. |
| `docker inspect <container/image>` | Shows detailed low-level JSON information (IP address, mounts, config) about a container or image. |
| `docker stop/start/restart <container>` | Stops, starts, or restarts a container. |
| `docker rm/rmi <container/image>` | Removes a container or image. |

**How it works / practical steps (typical debugging workflow)**

1. Start a container: `docker run -d --name webapp nginx`
2. Check it's running: `docker ps`
3. View its logs: `docker logs webapp`
4. Open a shell inside it to inspect files: `docker exec -it webapp sh`
5. Get detailed metadata (e.g. its IP address): `docker inspect webapp`
6. Stop and remove it when done: `docker stop webapp && docker rm webapp`

**Worked example**

```bash
docker run -d --name webapp -p 8080:80 nginx
docker ps
# CONTAINER ID   IMAGE   STATUS          PORTS                  NAMES
# 3f2a9c1b4e5d   nginx   Up 10 seconds   0.0.0.0:8080->80/tcp   webapp

docker exec -it webapp sh
# opens an interactive shell inside the running nginx container

docker logs webapp
# shows nginx access/error logs

docker inspect webapp
# prints JSON with IPAddress, Mounts, Env variables, etc.
```

**Real-life example**

Think of `docker ps` as checking which machines are currently switched on in a factory, `docker logs` as reading a machine's activity log/printout, `docker exec` as walking up to a running machine and operating its controls directly without switching it off, and `docker inspect` as pulling up the machine's full technical spec sheet.

---

## Module 10 — Cloud Computing & DevOps

### Short-Answer Questions

#### 1. State the role of cloud computing in enabling DevOps practices. *(2)*

Cloud computing provides on-demand, scalable infrastructure (servers, storage, networking) via the internet, without organizations needing to own physical hardware. This enables DevOps practices such as spinning up test/build environments instantly, auto-scaling production servers during high traffic, and running CI/CD pipelines on managed cloud services — making automation, speed, and scalability (core DevOps goals) practically achievable.

#### 2. List any four AWS services used in a DevOps pipeline. *(2)*

1. **EC2** (Elastic Compute Cloud) — virtual servers to run applications
2. **S3** (Simple Storage Service) — object storage for build artifacts/logs
3. **CodePipeline** — orchestrates the CI/CD workflow
4. **CodeDeploy** — automates application deployment to servers/containers

#### 3. Define AWS CodePipeline and state its purpose. *(2)*

AWS CodePipeline is a fully managed continuous delivery service that automates the build, test, and deploy stages of an application release process. Its purpose is to model a complete CI/CD pipeline as a series of connected stages, triggering each stage automatically whenever code changes, so releases happen consistently without manual steps.

---

### Long-Answer Questions

#### 1. Explain how AWS services such as EC2, S3, IAM, and VPC support a DevOps workflow. *(10)*

**What it is:** These four services together form the basic infrastructure backbone that most AWS-based DevOps pipelines are built on — compute, storage, access control, and networking.

- **EC2 (Elastic Compute Cloud)** — provides resizable virtual servers ("instances") where applications are deployed and run. In DevOps, EC2 instances are often created/destroyed automatically via Infrastructure as Code (e.g. Terraform) as part of a deployment pipeline, and can be auto-scaled based on load.
- **S3 (Simple Storage Service)** — a highly durable object storage service used to store build artifacts, deployment packages, logs, and static assets. CI/CD pipelines commonly push build outputs to S3 before deployment, or store Terraform state files there.
- **IAM (Identity and Access Management)** — controls who (which user, service, or pipeline) can access which AWS resources, and what actions they can perform. In DevOps, IAM roles are attached to CI/CD pipelines (e.g. Jenkins, CodePipeline) so they can deploy to EC2/S3/ECS securely, without hardcoding credentials.
- **VPC (Virtual Private Cloud)** — an isolated virtual network within AWS where resources like EC2 instances and databases are placed, with control over subnets, routing, and security groups. DevOps pipelines deploy applications into specific VPC subnets (e.g. public subnet for web servers, private subnet for databases) to enforce network-level security.

**How they work together (example flow):**

1. A CI/CD pipeline builds the application and uploads the artifact to an S3 bucket.
2. An IAM role attached to the pipeline grants it permission to deploy to EC2.
3. The pipeline launches/updates EC2 instances inside a VPC, placing web servers in a public subnet and keeping the database in a private subnet for security.
4. The application becomes live, while IAM continues controlling exactly who can modify these resources afterward.

#### 2. Describe the working of AWS CodePipeline, CodeBuild, and CodeDeploy in building a CI/CD pipeline on the cloud. *(10)*

**What it is:** These three AWS services together form a native, fully managed CI/CD pipeline — CodePipeline orchestrates, CodeBuild compiles and tests, and CodeDeploy releases to servers.

**How it works (steps):**

1. **Source stage** — CodePipeline watches a source repository (e.g. GitHub, CodeCommit). Any new commit automatically triggers the pipeline.
2. **Build stage (CodeBuild)** — CodePipeline passes the source code to CodeBuild, which compiles the code, runs automated tests, and produces a deployable build artifact (e.g. a ZIP file or Docker image), guided by a `buildspec.yml` file.
3. **Artifact storage** — the build output from CodeBuild is automatically stored in an S3 bucket, ready for deployment.
4. **Deploy stage (CodeDeploy)** — CodePipeline passes the artifact to CodeDeploy, which automates deployment to the target compute platform — EC2 instances, on-premises servers, Lambda, or ECS — following a defined deployment strategy (e.g. in-place or blue/green deployment).
5. **Monitoring/rollback** — CodeDeploy tracks deployment health, and can automatically roll back to the previous version if the new deployment fails health checks.

**Diagram (describe):**

```
  [GitHub/CodeCommit] -> [CodePipeline: Source]
        -> [CodeBuild: Build & Test]
        -> [S3: Store Artifact]
        -> [CodeDeploy: Deploy to EC2/ECS/Lambda]
```

**Result:** every code push flows automatically from source to a live, tested deployment, with no manual intervention and built-in rollback safety.

#### 3. Discuss the role of ECS and EKS in deploying containerized applications on AWS. *(5)*

- **ECS (Elastic Container Service)** — AWS's own native container orchestration service. It runs and manages Docker containers on a cluster of EC2 instances, or serverlessly via Fargate (no server management needed). It is simpler to set up and tightly integrated with other AWS services (IAM, CloudWatch, ALB).
- **EKS (Elastic Kubernetes Service)** — a managed Kubernetes service on AWS. It runs standard, open-source Kubernetes, so teams already using Kubernetes elsewhere (on-prem or other clouds) can run the same manifests/Helm charts on AWS without being locked into AWS-specific tooling.

**Role in DevOps:** Both let a CI/CD pipeline push a new Docker image (e.g. built by CodeBuild) and automatically roll it out as a running, scaled, self-healing set of containers, instead of manually managing individual servers.

#### 4. Compare AWS DevOps services with Azure DevOps services, and justify which is suitable for a given enterprise scenario. *(5)*

| Criteria | AWS DevOps Services | Azure DevOps Services |
|---|---|---|
| CI/CD tool | CodePipeline, CodeBuild, CodeDeploy | Azure Pipelines |
| Repository | CodeCommit (or external GitHub) | Azure Repos (or external GitHub) |
| Container orchestration | ECS (native) / EKS (Kubernetes) | AKS (Azure Kubernetes Service) |
| Artifact store | S3 / CodeArtifact | Azure Artifacts |
| IAM/Security | IAM | Azure Active Directory (Azure AD) |
| Ecosystem fit | Best for teams already deep in AWS infrastructure | Best for teams using Microsoft stack (Windows Server, .NET, Active Directory) |

**Justification:** For an enterprise already standardized on Microsoft technologies (Windows servers, .NET applications, on-prem Active Directory), Azure DevOps services integrate more naturally due to shared identity (Azure AD) and tooling. For an enterprise built around Linux-based, open-source, or already-AWS-hosted infrastructure, AWS's native DevOps services (CodePipeline/CodeBuild/CodeDeploy) are more suitable since they avoid cross-cloud complexity and integrate tightly with existing AWS resources (EC2, S3, IAM).

---

### FAQ

#### Q. How is Terraform used in the Operate phase of DevOps?

Terraform manages the infrastructure that the application runs on. In the Operate phase, the team can use Terraform to update servers, load balancers, and scaling settings through configuration files.

| Phase | What happens | Terraform example |
|---|---|---|
| Operate | The application runs in production and serves real users. The operations team keeps its infrastructure available and adjusts capacity as needed. | Before a sale, the team uses Terraform to increase the minimum number of EC2 instances from 2 to 4 behind a load balancer. |

The team runs `terraform plan` to preview the change, then `terraform apply` to make it. Terraform configures the scaling rules; the cloud's auto-scaling service then adds or removes instances as traffic changes.

**Six unique uses of Terraform:**

1. **Provision servers** — Create EC2 instances for a Laravel application.
2. **Set up networking** — Create a VPC, public and private subnets, and routing rules.
3. **Configure network access** — Use security groups to let the web servers connect to the database.
4. **Set up load balancing and auto-scaling** — Distribute traffic across servers and configure capacity to grow during a sale.
5. **Provision databases and storage** — Create an RDS database for application data and an S3 bucket for uploads.
6. **Create repeatable environments** — Reuse the same Terraform modules for development, staging, and production with different settings.

**Role of Terraform in the Operate Phase**

Terraform helps the operations team manage the infrastructure that keeps an application running in production. The team defines resources such as servers, networks, and load balancers in configuration files, then uses `terraform plan` to review changes and `terraform apply` to make them. For example, before a major sale, the team can use Terraform to raise the minimum number of EC2 instances from two to four behind a load balancer. This makes infrastructure changes repeatable and gives the team a record of what changed. During the sale, AWS Auto Scaling adjusts capacity based on the rules the team configured.

#### Q. What is the difference between Terraform and Ansible when provisioning cloud infrastructure and configuring servers?

Ansible can also do some of what Terraform does — they overlap, but their main jobs differ.

| Tool | Main job | Example |
|---|---|---|
| Terraform | Provision and manage infrastructure. | Create four EC2 instances, a load balancer, and Auto Scaling rules. |
| Ansible | Configure servers and automate tasks on them. | Install PHP-FPM, configure Apache, and set up Laravel queue workers on those instances. |

During a sale, Terraform can raise the minimum server count, while Ansible can apply the required configuration to the new servers. Ansible can also create cloud resources, so the distinction is about what each tool is *typically* used for.

**Terraform vs. Ansible, in detail**

| Basis | Terraform | Ansible |
|---|---|---|
| Main purpose | Provision and manage infrastructure. | Configure systems and automate operational tasks. |
| Typical tasks | Create VPCs, EC2 instances, load balancers, RDS databases, and Auto Scaling groups. | Install packages, update configuration files, deploy application code, and restart services. |
| Configuration files | Uses `.tf` files, usually written in HCL. | Uses YAML playbooks that specify tasks and the hosts they target. |
| How it works | Compares the desired infrastructure with the existing resources and plans what to create, update, or delete. | Connects to target systems, often over SSH for Linux, and runs tasks such as installing PHP or configuring Apache. |
| How it tracks work | Uses a state file to map resources in the configuration to real infrastructure. | Typically checks the target system as each task runs. For example, a package task can check whether PHP is already installed. |
| Common commands | `terraform plan` previews infrastructure changes. `terraform apply` applies them. | `ansible-playbook -i inventory.ini setup.yml` runs the tasks in a playbook. |
| Laravel example | Create two EC2 instances, a load balancer, and an RDS database. | Install Apache, PHP-FPM, and Composer, then configure the Laravel site and queue workers. |
| Peak sale example | Increase the Auto Scaling group's minimum capacity from two to four instances. | Apply the Laravel server configuration to new instances as part of provisioning. |
| Where they overlap | Can trigger machine setup, for example by supplying a startup script when creating an instance. | Can provision cloud resources using modules for services such as EC2. |

**How they work together:** Terraform creates the EC2 instances and networking. Ansible configures those instances to run Laravel. During the sale, AWS Auto Scaling adds or removes instances according to the rules configured through Terraform.

**Is it fair to say Terraform mostly handles cloud-provider tasks while Ansible handles user/admin tasks on a server?**

Yes, if "user tasks" means tasks a system administrator performs on a server.

| Tool | Typical responsibility | Example |
|---|---|---|
| Terraform | Creates and manages infrastructure across providers such as AWS, Azure, and Google Cloud. | Create an EC2 instance, a load balancer, and a database. |
| Ansible | Configures servers and automates administration tasks. | Create a Linux user, install PHP, configure Apache, and start Laravel queue workers. |

**Simple example:** Terraform creates the server. Ansible sets it up to run your application. Ansible can also create cloud resources, so this describes their *typical* roles, not a hard boundary.

#### Q. How is a Terraform module like a reusable class in OOP?

**Common Terraform tasks in real AWS projects:**

1. **Set up networking** — Create a VPC, public and private subnets, and route tables.
2. **Provision servers** — Create EC2 instances and attach storage and security groups.
3. **Set up load balancing and scaling** — Create an Application Load Balancer and an Auto Scaling group so AWS can adjust capacity as traffic changes.
4. **Provision databases** — Create an RDS database and configure its backup retention and network access.
5. **Create storage** — Create S3 buckets for uploads or backups and configure encryption and lifecycle rules.
6. **Manage access** — Create IAM roles and policies, such as allowing an EC2 instance to read from a specific S3 bucket.
7. **Set up DNS** — Create Route 53 records that point a domain to a load balancer.
8. **Configure monitoring** — Define CloudWatch alarms for high CPU usage or unhealthy servers.
9. **Manage multiple environments** — Reuse Terraform modules to provision development, staging, and production with different settings.

**Real project example:** For a Laravel app, Terraform can create the VPC, EC2 instances, load balancer, RDS database, and S3 bucket. When you need more capacity before a sale, change the Auto Scaling group's minimum size, review it with `terraform plan`, and apply it.

**If all of this is possible through the AWS Console GUI, why use Terraform at all?**

Yes, you can do all of that through the AWS Console. Terraform becomes useful when you need to repeat, review, and maintain those changes as a team.

| Situation | AWS Console | Terraform |
|---|---|---|
| Create one EC2 instance for practice | Create it with a few clicks. | Write the configuration and apply it. |
| Set up staging and production | Repeat the setup steps for each environment. | Reuse the same configuration with different settings, such as server count. |
| Change production capacity before a sale | Edit the Auto Scaling group in the console. | Change the minimum from 2 to 4 in code. A teammate can review the change in Git, and `terraform plan` previews what AWS resources will change. |
| Recreate an environment later | Follow the team's setup instructions. | Apply the saved configuration to recreate the infrastructure. |

**Real example:** Your Laravel app needs a VPC, load balancer, EC2 instances, and an RDS database. You can set these up manually once. With Terraform, the setup becomes code you can review in Git and reuse when you need another environment.

For a one-off test server, the console is often enough. For infrastructure your team manages and changes regularly, Terraform makes the work repeatable and easier to review.

**Does Terraform also give you version control, like code?**

Yes, you can version-control Terraform configuration just like application code. You store the `.tf` files in Git, and Git tracks who changed what and when.

For example, you change an Auto Scaling group's minimum capacity from 2 to 4 in a `.tf` file. Your team reviews the change in a pull request, `terraform plan` previews how it will affect AWS, and `terraform apply` makes the change.

Git tracks the history of your configuration. Terraform state maps that configuration to the AWS resources it manages. Keep the state in a secure backend because it can contain sensitive values.

**A simple real-life example of what Terraform version-controls:**

Terraform lets you write your AWS setup as code and track changes to it in Git, just like application code.

For example, your Laravel app runs on 2 EC2 servers. Before a sale, you want 5 servers.
- **Version 1:** Your Terraform code says `count = 2`.
- **Version 2:** You change it to `count = 5` and commit the change to Git.
- **Apply:** Terraform sees that it already manages 2 servers and creates 3 more.

Git records the change from 2 to 5. Terraform applies that change in AWS.

**So a Terraform module is like a reusable class in OOP?**

Yes. A Terraform module is like a reusable class in OOP. You define the infrastructure once, then call the module with different inputs.

| OOP | Terraform |
|---|---|
| A `WebServer` class defines how to create a web server object. | A `web_servers` module defines how to create EC2 instances. |
| You create objects with different constructor arguments. | You call the same module with different inputs, such as `server_count = 1` for staging and `server_count = 5` for production. |

**In simple words:** Define the server setup once and reuse it for each environment. Terraform provisions the AWS resources when you run `terraform apply`.

#### Q. What are the common tasks Ansible performs in configuration management?

**Common Ansible tasks in real projects:**

1. **Install packages** — Install Apache, PHP-FPM, Composer, and the PHP extensions your Laravel app needs.
2. **Configure servers** — Set up Apache virtual hosts, PHP-FPM pools, and settings such as PHP's memory limit.
3. **Manage users and permissions** — Create a deployment user, add its SSH public key, and set file ownership and permissions.
4. **Deploy applications** — Copy a tested Laravel build to the servers and configure its environment settings.
5. **Manage services** — Enable Apache and PHP-FPM at boot, reload them when configuration changes, and configure Supervisor to keep Laravel queue workers running.
6. **Schedule routine tasks** — Add a cron entry for `php artisan schedule:run` and configure log rotation.
7. **Set up monitoring and logging** — Install Node Exporter and configure a log collector to forward Apache and Laravel logs.
8. **Apply updates across servers** — Patch servers in batches so the application can keep serving traffic during maintenance.
9. **Keep environments consistent** — Reuse the same playbook for staging and production, with different settings for each environment.

**The same 9 tasks, with practical syntax**

These examples use Ubuntu, Apache, and Laravel. Snippets 1–7 go under `tasks:` in a playbook with `hosts: webservers` and `become: true`. Replace example file paths with your own.

**1. Install packages**

```yaml
- name: Install Apache and Laravel dependencies
  ansible.builtin.apt:
    name:
      - apache2
      - php-fpm
      - php-mysql
      - php-mbstring
      - php-xml
      - php-curl
      - composer
      - unzip
    state: present
    update_cache: true
```

**2. Configure Apache and PHP-FPM**

Keep your Apache virtual host and PHP-FPM pool settings in templates. For Laravel, the virtual host's `DocumentRoot` should point to `/var/www/myapp/public`.

```yaml
- name: Generate the Apache virtual host
  ansible.builtin.template:
    src: laravel-vhost.conf.j2
    dest: /etc/apache2/sites-available/laravel.conf

- name: Enable the Laravel site
  ansible.builtin.file:
    src: /etc/apache2/sites-available/laravel.conf
    dest: /etc/apache2/sites-enabled/laravel.conf
    state: link
```

Use the same template module for a PHP-FPM pool file, such as `/etc/php/8.3/fpm/pool.d/laravel.conf`. The path depends on the installed PHP version.

**3. Create a deployment user and set permissions**

```yaml
- name: Create the deployment user
  ansible.builtin.user:
    name: deploy
    create_home: true
    shell: /bin/bash

- name: Authorize the deployment SSH key
  ansible.posix.authorized_key:
    user: deploy
    key: "{{ lookup('ansible.builtin.file', 'deploy.pub') }}"

- name: Set application directory ownership
  ansible.builtin.file:
    path: /var/www/myapp
    state: directory
    owner: deploy
    group: www-data
    mode: "0755"
```

If you installed `ansible-core`, install the collection for `authorized_key` with `ansible-galaxy collection install ansible.posix`.

**4. Deploy the Laravel release and its environment settings**

```yaml
- name: Extract the tested Laravel release
  ansible.builtin.unarchive:
    src: laravel-release.tar.gz
    dest: /var/www/myapp
    owner: deploy
    group: www-data

- name: Install environment settings from an Ansible Vault file
  ansible.builtin.copy:
    src: "secrets/{{ deployment_env }}.env"
    dest: /var/www/myapp/.env
    owner: deploy
    group: www-data
    mode: "0640"
  no_log: true
  diff: false
```

The application directory must already exist. This snippet assumes the archive contains the built assets and production dependencies your release requires.

**5. Manage Apache, PHP-FPM, and queue workers**

```yaml
- name: Start services and enable them at boot
  ansible.builtin.service:
    name: "{{ item }}"
    state: started
    enabled: true
  loop:
    - apache2
    - php8.3-fpm
    - supervisor
```

Install Supervisor and add its Laravel worker configuration, then run `sudo supervisorctl reread` and `sudo supervisorctl update` to load it. After an Apache configuration change, run `sudo apache2ctl configtest` before reloading Apache.

**6. Schedule Laravel tasks and configure log rotation**

```yaml
- name: Run the Laravel scheduler every minute
  ansible.builtin.cron:
    name: Laravel scheduler
    user: www-data
    minute: "*"
    job: "cd /var/www/myapp && /usr/bin/php artisan schedule:run"

- name: Install the Apache log rotation rules
  ansible.builtin.template:
    src: apache-logrotate.conf.j2
    dest: /etc/logrotate.d/myapp-apache
```

**7. Set up monitoring and logging**

```yaml
- name: Install Prometheus Node Exporter
  ansible.builtin.apt:
    name: prometheus-node-exporter
    state: present

- name: Start the metrics exporter
  ansible.builtin.service:
    name: prometheus-node-exporter
    state: started
    enabled: true
```

For logging, use `ansible.builtin.template` to deploy your log collector's configuration. Set it to read files such as `/var/log/apache2/error.log` and `/var/www/myapp/storage/logs/*.log`, then forward them to your central logging system.

**8. Patch servers in batches**

Save this as a separate playbook, such as `patch-servers.yml`. `serial: 1` processes one server at a time.

```yaml
- name: Patch web servers one at a time
  hosts: webservers
  become: true
  serial: 1

  tasks:
    - name: Apply available Ubuntu package upgrades
      ansible.builtin.apt:
        update_cache: true
        upgrade: safe
```

For servers behind a load balancer, drain each server before patching and verify its health before returning it to service.

**9. Reuse the same playbook for staging and production**

Give each inventory the same `webservers` group. Pass a different environment value so the playbook picks the correct settings.

```bash
ansible-playbook -i staging.ini setup-laravel.yml \
  -e deployment_env=staging --ask-vault-pass

ansible-playbook -i production.ini setup-laravel.yml \
  -e deployment_env=production --ask-vault-pass
```

The inventory chooses the servers. The variables choose their settings. The playbook defines the tasks.

**All 9 tasks in one complete playbook**

Save this as `setup-laravel.yml`. It targets Ubuntu 24.04 with PHP 8.3 and runs against the `webservers` group in your inventory. It assumes the Laravel build and environment file are ready.

Put these files beside the playbook:

- `inventory.ini` with your server IPs under `[webservers]` and `ansible_user=ubuntu`.
- `deploy.pub` with the SSH public key for the deployment user.
- `laravel-release.tar.gz` with `artisan`, `composer.json`, `composer.lock`, and `public/` at the archive root. Include compiled frontend assets if your app uses Vite.
- `secrets/staging.env` or `secrets/production.env` encrypted with Ansible Vault. Set the application key and the database and queue settings your app needs.

```yaml
---
- name: Configure and deploy Laravel on Ubuntu
  hosts: webservers
  become: true

  vars:
    # 9. Reuse this playbook with different inventory files and variables.
    deployment_env: staging
    server_name: localhost
    app_dir: /var/www/myapp
    deploy_user: deploy
    php_version: "8.3"
    log_server: ""  # Set to the hostname of your TCP syslog collector if used.

  tasks:
    # 1. Install the web server, PHP runtime, and supporting packages.
    - name: Install server packages
      ansible.builtin.apt:
        name:
          - apache2
          - php8.3-fpm
          - php8.3-cli
          - php8.3-mysql
          - php8.3-mbstring
          - php8.3-xml
          - php8.3-curl
          - php8.3-zip
          - composer
          - unzip
          - supervisor
          - cron
          - logrotate
          - rsyslog
          - prometheus-node-exporter
        state: present
        update_cache: true
        cache_valid_time: 3600

    # 2. Configure the Apache virtual host and PHP-FPM connection.
    - name: Enable Apache FastCGI support
      ansible.builtin.command: a2enmod proxy_fcgi
      args:
        creates: /etc/apache2/mods-enabled/proxy_fcgi.load
      notify: Validate and reload Apache

    - name: Write the Laravel virtual host
      ansible.builtin.copy:
        dest: /etc/apache2/sites-available/laravel.conf
        mode: "0644"
        content: |
          <VirtualHost *:80>
              ServerName {{ server_name }}
              DocumentRoot {{ app_dir }}/public

              <Directory "{{ app_dir }}/public">
                  Require all granted
                  AllowOverride None
                  DirectoryIndex index.php
                  FallbackResource /index.php
              </Directory>

              <FilesMatch "\.php$">
                  SetHandler "proxy:unix:/run/php/php{{ php_version }}-fpm.sock|fcgi://localhost/"
              </FilesMatch>

              ErrorLog ${APACHE_LOG_DIR}/laravel-error.log
              CustomLog ${APACHE_LOG_DIR}/laravel-access.log combined
          </VirtualHost>
      notify: Validate and reload Apache

    - name: Enable the Laravel site
      ansible.builtin.file:
        src: /etc/apache2/sites-available/laravel.conf
        dest: /etc/apache2/sites-enabled/laravel.conf
        state: link
      notify: Validate and reload Apache

    - name: Disable the default Apache site on this lab server
      ansible.builtin.file:
        path: /etc/apache2/sites-enabled/000-default.conf
        state: absent
      notify: Validate and reload Apache

    # 3. Create the deployment user and grant access to the app directory.
    - name: Create the deployment user
      ansible.builtin.user:
        name: "{{ deploy_user }}"
        create_home: true
        shell: /bin/bash

    - name: Authorize the deployment SSH key
      ansible.posix.authorized_key:
        user: "{{ deploy_user }}"
        key: "{{ lookup('ansible.builtin.file', 'deploy.pub') }}"

    - name: Create the application directory
      ansible.builtin.file:
        path: "{{ app_dir }}"
        state: directory
        owner: "{{ deploy_user }}"
        group: www-data
        mode: "0755"

    # 4. Deploy the release, install dependencies, and set up Laravel.
    - name: Extract the tested release
      become_user: "{{ deploy_user }}"
      ansible.builtin.unarchive:
        src: laravel-release.tar.gz
        dest: "{{ app_dir }}"
      notify: Restart Laravel queue worker

    - name: Install production PHP dependencies
      become_user: "{{ deploy_user }}"
      ansible.builtin.command:
        cmd: composer install --no-dev --no-interaction --prefer-dist --optimize-autoloader
        chdir: "{{ app_dir }}"
      notify: Restart Laravel queue worker

    - name: Install the environment file for this deployment
      ansible.builtin.copy:
        src: "secrets/{{ deployment_env }}.env"
        dest: "{{ app_dir }}/.env"
        owner: "{{ deploy_user }}"
        group: www-data
        mode: "0640"
      no_log: true
      diff: false
      notify: Restart Laravel queue worker

    - name: Give the web process ownership of writable directories
      ansible.builtin.file:
        path: "{{ app_dir }}/{{ item }}"
        state: directory
        owner: www-data
        group: www-data
        recurse: true
      loop:
        - storage
        - bootstrap/cache

    # 5. Start web services and configure a Laravel queue worker.
    - name: Start and enable core services
      ansible.builtin.service:
        name: "{{ item }}"
        state: started
        enabled: true
      loop:
        - apache2
        - "php{{ php_version }}-fpm"
        - supervisor
        - cron
        - rsyslog

    - name: Configure the Laravel worker in Supervisor
      ansible.builtin.copy:
        dest: /etc/supervisor/conf.d/laravel-worker.conf
        mode: "0644"
        content: |
          [program:laravel-worker]
          directory={{ app_dir }}
          command=/usr/bin/php artisan queue:work --sleep=3 --tries=3
          user=www-data
          autostart=true
          autorestart=true
          redirect_stderr=true
          stdout_logfile=/var/log/supervisor/laravel-worker.log
      register: worker_config

    - name: Load the Supervisor configuration when it changes
      ansible.builtin.command: "{{ item }}"
      loop:
        - supervisorctl reread
        - supervisorctl update
      when: worker_config.changed

    # 6. Schedule Laravel tasks and rotate the worker log.
    - name: Run the Laravel scheduler every minute
      ansible.builtin.cron:
        name: Laravel scheduler
        user: www-data
        minute: "*"
        job: "cd {{ app_dir }} && /usr/bin/php artisan schedule:run"

    - name: Configure rotation for the Laravel worker log
      ansible.builtin.copy:
        dest: /etc/logrotate.d/laravel-worker
        mode: "0644"
        content: |
          /var/log/supervisor/laravel-worker.log {
              daily
              rotate 7
              compress
              missingok
              notifempty
              copytruncate
          }

    # 7. Export server metrics and optionally forward application logs.
    - name: Enable Prometheus Node Exporter
      ansible.builtin.service:
        name: prometheus-node-exporter
        state: started
        enabled: true

    - name: Forward Apache and Laravel logs to a TCP syslog collector
      ansible.builtin.copy:
        dest: /etc/rsyslog.d/40-laravel-forwarding.conf
        mode: "0644"
        content: |
          module(load="imfile")
          ruleset(name="forwardLaravel") {
              action(type="omfwd" target="{{ log_server }}" port="514" protocol="tcp")
          }
          input(type="imfile" File="/var/log/apache2/laravel-error.log"
                Tag="apache-laravel" Ruleset="forwardLaravel")
          input(type="imfile" File="{{ app_dir }}/storage/logs/laravel*.log"
                Tag="laravel" Ruleset="forwardLaravel")
      when: log_server | length > 0
      notify: Restart rsyslog

    - name: Apply service changes before verifying the site
      ansible.builtin.meta: flush_handlers

    - name: Check that Laravel responds
      ansible.builtin.uri:
        url: http://127.0.0.1/
        headers:
          Host: "{{ server_name }}"
        status_code: 200

  handlers:
    - name: Validate Apache configuration
      ansible.builtin.command: apache2ctl configtest
      changed_when: false
      listen: Validate and reload Apache

    - name: Reload Apache
      ansible.builtin.service:
        name: apache2
        state: reloaded
      listen: Validate and reload Apache

    - name: Restart Laravel queue worker
      ansible.builtin.command: supervisorctl restart laravel-worker

    - name: Restart rsyslog
      ansible.builtin.service:
        name: rsyslog
        state: restarted

# 8. Patch one server at a time when explicitly requested.
- name: Apply Ubuntu package upgrades in batches
  hosts: webservers
  become: true
  serial: 1
  gather_facts: false
  tags: [never, patch]

  tasks:
    - name: Apply available package upgrades
      ansible.builtin.apt:
        update_cache: true
        upgrade: safe
```

**Run the playbook**

Install the collection used for the deployment SSH key, then run the playbook against staging.

```bash
ansible-galaxy collection install ansible.posix

ansible-playbook -i inventory.ini --private-key ./lab-key \
  setup-laravel.yml -e deployment_env=staging --ask-vault-pass
```

For production, use the production inventory and environment variables. The same playbook reads `secrets/production.env`.

```bash
ansible-playbook -i production.ini setup-laravel.yml \
  -e deployment_env=production -e server_name=app.example.com \
  --ask-vault-pass
```

To run only the patching play, select its tag.

```bash
ansible-playbook -i inventory.ini --private-key ./lab-key \
  setup-laravel.yml --tags patch
```

The final HTTP check assumes `/` returns 200. If your app redirects to login or uses a dedicated health route, change the check accordingly. The patching play updates one host at a time. Load balancer draining and database migrations remain separate steps for your environment.

#### Q. Use Terraform to provision an Ubuntu EC2 instance, then use Ansible to install Apache and PHP, deploy Laravel, configure a virtual host, and verify the site over HTTP.

**One practical example — Terraform creates EC2, Ansible configures Apache for Laravel**

**Flow:** Create the Ubuntu VM with Terraform → pass its IP to Ansible → install Apache and PHP → deploy Laravel → enable the virtual host → verify the website.

This lab uses Ubuntu 24.04, AWS Mumbai (`ap-south-1`), and an existing default VPC with a default subnet that has internet access. Run the commands from Ubuntu or WSL with AWS credentials, Terraform, and Ansible already configured. The Laravel example assumes a PHP 8.3-compatible project with `composer.lock` and a prepared `.env` file.

**1. Create an SSH key for the lab**

```bash
mkdir terraform-ansible-laravel
cd terraform-ansible-laravel

ssh-keygen -t ed25519 -f ./lab-key -C laravel-lab
curl -fsS https://checkip.amazonaws.com
```

The last command prints your public IP. Terraform uses that address to restrict SSH access.

**2. Create `main.tf` — provision the EC2 instance**

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}

variable "ssh_cidr" {
  type        = string
  description = "Your public IPv4 address followed by /32"
}

# Use the existing default VPC.
data "aws_vpc" "default" {
  default = true
}

# Find Canonical's Ubuntu 24.04 image for x86-64 EC2 instances.
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
}

# Register the public key so you can SSH into the instance.
resource "aws_key_pair" "lab" {
  key_name_prefix = "laravel-lab-"
  public_key      = file("${path.module}/lab-key.pub")
}

resource "aws_security_group" "web" {
  name_prefix = "laravel-lab-"
  vpc_id      = data.aws_vpc.default.id
}

# Allow SSH only from your public IP.
resource "aws_vpc_security_group_ingress_rule" "ssh" {
  security_group_id = aws_security_group.web.id
  ip_protocol       = "tcp"
  from_port         = 22
  to_port           = 22
  cidr_ipv4         = var.ssh_cidr
}

# Allow outbound connections for package and dependency downloads.
resource "aws_vpc_security_group_egress_rule" "outbound" {
  security_group_id = aws_security_group.web.id
  ip_protocol       = "-1"
  cidr_ipv4         = "0.0.0.0/0"
}

# Ask AWS to launch one Ubuntu virtual machine.
resource "aws_instance" "web" {
  ami                         = data.aws_ami.ubuntu.id
  instance_type               = "t3.micro"
  key_name                    = aws_key_pair.lab.key_name
  vpc_security_group_ids      = [aws_security_group.web.id]
  associate_public_ip_address = true

  tags = {
    Name = "laravel-apache-lab"
  }
}

# Expose the address for the Ansible inventory.
output "public_ip" {
  value = aws_instance.web.public_ip
}
```

Replace `YOUR_PUBLIC_IP` with the address from Step 1. Review the plan before applying it.

```bash
terraform init
terraform plan -var="ssh_cidr=YOUR_PUBLIC_IP/32" -out=lab.tfplan
terraform apply lab.tfplan
```

**3. Create `inventory.ini` from Terraform's output**

```bash
EC2_IP=$(terraform output -raw public_ip)

printf '[webservers]\n%s ansible_user=ubuntu\n' "$EC2_IP" > inventory.ini

# Verify SSH access and confirm the server identity.
ssh -i ./lab-key "ubuntu@$EC2_IP" 'cloud-init status --wait'
```

**4. Prepare your Laravel release**

Create `laravel-release.tar.gz` from your Laravel project. The archive should contain `artisan`, `composer.json`, `composer.lock`, and `public/` at its root. Include compiled frontend assets if the project uses Vite. Keep `.env` and `vendor/` out of the archive.

Put the archive and a separate `laravel.env` file beside `main.tf`. Set `APP_KEY`, `APP_DEBUG=false`, and any database settings your app requires in `laravel.env`.

**5. Create `setup-laravel.yml` — configure Apache and deploy Laravel**

```yaml
---
- name: Configure an Ubuntu EC2 instance for Laravel
  hosts: webservers
  become: true

  vars:
    app_dir: /var/www/myapp

  tasks:
    - name: Install Apache, PHP, and Composer
      ansible.builtin.apt:
        name:
          - apache2
          - composer
          - unzip
          - php-fpm
          - php-mysql
          - php-mbstring
          - php-xml
          - php-curl
          - php-zip
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Create the Laravel directory
      ansible.builtin.file:
        path: "{{ app_dir }}"
        state: directory
        owner: ubuntu
        group: www-data
        mode: "0755"

    - name: Extract the Laravel release as the deployment user
      become_user: ubuntu
      ansible.builtin.unarchive:
        src: laravel-release.tar.gz
        dest: "{{ app_dir }}"

    - name: Install production PHP dependencies
      become_user: ubuntu
      ansible.builtin.command:
        cmd: composer install --no-dev --no-interaction --prefer-dist --optimize-autoloader
        chdir: "{{ app_dir }}"

    - name: Copy the Laravel environment file
      ansible.builtin.copy:
        src: laravel.env
        dest: "{{ app_dir }}/.env"
        owner: ubuntu
        group: www-data
        mode: "0640"
      no_log: true

    - name: Give Laravel write access to its runtime directories
      ansible.builtin.file:
        path: "{{ app_dir }}/{{ item }}"
        state: directory
        owner: www-data
        group: www-data
        recurse: true
      loop:
        - storage
        - bootstrap/cache

    - name: Enable the Apache module that connects to PHP-FPM
      ansible.builtin.command: a2enmod proxy_fcgi
      args:
        creates: /etc/apache2/mods-enabled/proxy_fcgi.load

    - name: Create the Apache virtual host for Laravel
      ansible.builtin.copy:
        dest: /etc/apache2/sites-available/laravel.conf
        mode: "0644"
        content: |
          <VirtualHost *:80>
              ServerName localhost
              DocumentRoot {{ app_dir }}/public

              <Directory "{{ app_dir }}/public">
                  AllowOverride None
                  Require all granted
                  DirectoryIndex index.php
                  FallbackResource /index.php
              </Directory>

              <FilesMatch "\.php$">
                  SetHandler "proxy:unix:/run/php/php8.3-fpm.sock|fcgi://localhost/"
              </FilesMatch>
          </VirtualHost>

    - name: Enable the Laravel site
      ansible.builtin.file:
        src: /etc/apache2/sites-available/laravel.conf
        dest: /etc/apache2/sites-enabled/laravel.conf
        state: link

    - name: Disable the default Apache site
      ansible.builtin.file:
        path: /etc/apache2/sites-enabled/000-default.conf
        state: absent

    - name: Validate the Apache configuration
      ansible.builtin.command: apache2ctl configtest
      changed_when: false

    - name: Start PHP-FPM and enable it at boot
      ansible.builtin.service:
        name: php8.3-fpm
        state: started
        enabled: true

    - name: Reload Apache with the Laravel virtual host
      ansible.builtin.service:
        name: apache2
        state: reloaded
        enabled: true
```

Run the playbook from your local machine.

```bash
ansible-playbook -i inventory.ini --private-key ./lab-key setup-laravel.yml
```

**6. Open the website**

Use an SSH tunnel to reach Apache without opening port 80 in the AWS security group.

```bash
ssh -i ./lab-key -N -L 8080:127.0.0.1:80 "ubuntu@$EC2_IP"
```

Keep that terminal open and visit `http://localhost:8080`. This lab assumes your homepage can run with the settings in `laravel.env`. If it requires database tables, provision the database and run your app's migrations before testing that page.

**What happens end to end:** Terraform creates the EC2 instance and outputs its IP. Ansible reads that IP from `inventory.ini`, installs the server software, and configures Apache to serve Laravel from `/var/www/myapp/public`.

When you finish the lab, review and confirm the Terraform destroy plan to remove the billable EC2 resources.

```bash
terraform destroy -var="ssh_cidr=YOUR_PUBLIC_IP/32"
```

#### Q. What are the advantages of Terraform, Ansible, Docker, and Kubernetes orchestration? Use one table per tool with practical Laravel examples.

**1. Terraform — create and manage infrastructure**

| Advantage | Practical example |
|---|---|
| Provision resources together | Create EC2 instances, subnets, and security groups with one `terraform apply`. AWS still needs time to provision them. |
| Preview changes before applying | Run `terraform plan` to see which resources will be created, updated, or removed. |
| Scale by editing configuration | Change the desired EC2 count from three to five, review the plan, and apply it to add two instances. |
| Reuse infrastructure definitions | Use the same Terraform code for staging and production, with different instance sizes and counts. |
| Review infrastructure changes in Git | Review a proposed security group change in a pull request before applying it. |

**2. Ansible — configure and maintain servers**

| Advantage | Practical example |
|---|---|
| Configure many servers in one run | Install and start Docker on 10 Ubuntu servers with a single playbook run. |
| Keep settings consistent | Use one template to apply the same Apache virtual host configuration across servers. |
| Skip work already done | Rerun a playbook that ensures Docker is installed. The package task skips installation when the desired state is already met. |
| Apply updates in batches | Patch two servers at a time and check their health before moving to the next batch. |
| Prepare replacement servers quickly | After Terraform creates a replacement EC2 instance, run the same playbook to restore its host configuration. |

**3. Docker — package and run the application**

| Advantage | Practical example |
|---|---|
| Fast container startup | If the Laravel image is already on the server, Docker can start a container in seconds. The app is ready once it passes its readiness checks. |
| Same environment across deployments | Run the same tested image in staging and production with the same PHP version, extensions, and Composer packages. |
| Isolated dependencies | Run one Laravel app with PHP 8.3 and another with PHP 8.4 on the same server. |
| Reuse one build across servers | Build the Laravel image once and run it on all three EC2 servers. |
| Easier application rollback | Redeploy the previous image if a release fails, provided it still works with the current database schema. |

**4. Kubernetes — container orchestration**

| Advantage | Practical Laravel example |
|---|---|
| Automatic scheduling | Kubernetes places three Laravel replicas on worker nodes with enough CPU and memory. |
| Self-healing | If a worker node fails, Kubernetes can start replacement Pods on healthy nodes when capacity is available. |
| Automatic scaling | With autoscaling configured, Kubernetes can add Laravel replicas when CPU usage rises during a booking rush. |
| Rolling updates | Deploy a new Laravel image gradually. Readiness checks determine when new Pods can receive traffic. |
| Stable access and load distribution | A Kubernetes Service gives the Laravel API one stable address and distributes requests across ready Pods. |
| Application rollback | If a release introduces errors, roll back the Deployment to its previous revision. Database migrations need separate handling. |

**One combined table — which tool handles which task:**

| Task or advantage | Terraform | Ansible | Docker | Kubernetes |
|---|---|---|---|---|
| Create EC2 instances, subnets, and security groups | ✅ Creates AWS resources from code | ❌ | ❌ | ❌ |
| Preview infrastructure changes | ✅ `terraform plan` shows what would change | ❌ | ❌ | ❌ |
| Install packages and configure Ubuntu | ❌ | ✅ Installs Docker, manages services, and configures host Apache if used | ❌ | ❌ |
| Apply the same setup to multiple servers | ❌ | ✅ Runs the same playbook on all target hosts | ❌ | ❌ |
| Patch servers in batches | ❌ | ✅ Updates a few servers at a time | ❌ | ❌ |
| Package Laravel with PHP and its dependencies | ❌ | ❌ | ✅ Builds a reusable application image | ❌ |
| Start a container directly on one server | ❌ | ❌ | ✅ Can start it in seconds when the image is already local | ❌ |
| Run multiple copies of Laravel across servers | ❌ | ❌ | ❌ | ✅ Schedules replicas across worker nodes |
| Recover after a worker node fails | ❌ | ❌ | ❌ | ✅ Can start replacement Pods on healthy nodes with available capacity |
| Scale Laravel replicas as demand changes | ❌ | ❌ | ❌ | ✅ Adds or removes replicas when autoscaling is configured |
| Give replicas one stable address | ❌ | ❌ | ❌ | ✅ A Service directs traffic to ready replicas |
| Roll out a new version across the cluster | ❌ | ❌ | ❌ | ✅ Gradually replaces old Pods with new ones |

**Interview answer:** "Terraform provisions the infrastructure, Ansible configures the servers running on it, Docker packages the application into a portable, consistent image, and Kubernetes orchestrates many containers across many servers — scheduling them, healing them when a node fails, scaling them with demand, and rolling out new versions safely. Each tool owns a different layer, and together they take a Laravel app from 'no infrastructure exists' to 'running reliably at scale.'"
