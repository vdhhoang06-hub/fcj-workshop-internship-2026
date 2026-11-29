---
title: "Event 3"
date: 2026-10-31
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# First Cloud AI Journey: Community Day (FCAJ Community Day)

### 1. Event Information
* **Event Name:** First Cloud AI Journey: Community Day (FCAJ Community Day)
* **Date & Time:** Saturday, October 31, 2026, from 08:30 to 12:30
* **Location:** Bitexco Financial Tower, 2 Hai Trieu Street, Ben Nghe Ward, District 1, Ho Chi Minh City
* **Role:** Attendee

### 2. Participation Purpose & Role
I attended FCAJ Community Day as a participant to learn a structured AWS roadmap for beginners, explore real-world enterprise adoption of Agentic AI in software engineering, and absorb practical lessons on Serverless architectures, asynchronous systems, and open-source software contribution. Through talks from industry engineers and former FCAJ interns, I aimed to sharpen my technical mindset, cost optimization habits, and self-learning approach.

### 3. Key Takeaways & Content Learned

#### 3.1. AWS Learning Roadmap for Beginners and Student Resources
Presented by **Truong Minh Tuan** (FPT University student & FCAJ intern), this opening session covered how students can approach AWS systematically and cost-effectively:
* **Three core learning platforms:** **AWS Study Group** (step-by-step hands-on labs with Vietnamese guidance), **AWS Skill Builder** (structured courses, practice exams, and labs), and **AWS Builder Center** (student community, technical articles, and hackathons).
* **Student benefits:** Detailed walkthrough of **Student Verification** using a student ID card or class schedule to unlock an **AWS Skill Builder Subscription** (valued at $449/year) for free, plus completing learning quests to earn a $100 AWS certification voucher.
* **Hands-on lab discipline:** Utilizing the $200 credit on new AWS accounts responsibly and strictly cleaning up resources after every lab to prevent unexpected charges.

#### 3.2. Lessons Learned from Building a Software Factory with Agentic AI
Presented by **Mr. Henry Duc Bui** (Head of Engineering at CloudThinker), sharing production insights on embedding Agentic AI into the enterprise SDLC:
* **Productivity breakthrough:** By adopting AI Agents, a team of 5–6 engineers automated and merged nearly 3,000 Pull/Merge Requests within a single month.
* **Shifting discussion mindset:** Moving away from human-only discussions by bringing AI in from the earliest planning stage—humans focus on direction and decision-making while AI proposes and executes solutions, using open-ended (divergent) prompting rather than overly rigid (convergent) instructions.
* **Control Folder pattern & automated testing:** Managing multiple repositories via a unified control folder with an `agent.md` instruction file. To safely automate merges, the team relies on End-to-End (E2E) testing, having AI capture Before/After UI comparisons or record execution workflows.
* **Solving the compute bottleneck:** Once token cost is no longer the primary constraint, compute capacity and CI/CD pipelines become the bottleneck. Caching test outputs and dedicating specialized servers for linting and migrations reduced CI/CD execution time by over 70–80%.

#### 3.3. A 3-Month Internship Journey & Serverless Web Game Lessons
Presented by **Ms. Phuc Khang** (former FCAJ intern), reflecting on building a real-time monster card web game on AWS Serverless:
* **Serverless architecture:** Combining **AWS Lambda**, **Amazon DynamoDB**, **Amazon SQS**, **Amazon EventBridge**, **Amazon API Gateway (WebSocket/HTTP)**, and **Amazon Cognito** for authentication.
* **Real-world mistakes and fixes:**
  * **Lambda–SQS polling issue:** Continuously polling SQS on short intervals during matches generated excessive requests against Free Tier limits; solved by switching to a WatchDog mechanism with **Amazon EventBridge** to handle timeout/AFK events.
  * **IAM permission management:** Avoiding a single monolithic IAM Role in favor of the **Principle of Least Privilege**, assigning dedicated minimal roles to each Lambda function.
  * **Secrets security:** Never storing API keys or secrets directly in plain Lambda environment variables; instead using **AWS Systems Manager Parameter Store** or **AWS Secrets Manager**.
  * **Infrastructure as Code (IaC):** Transitioning from manual AWS Console clicks to **AWS CDK** and **CloudFormation** for repeatable, automated infrastructure management.

#### 3.4. AWS Lambda Web Function / Adapter – Reshaping Serverless Web Architecture
Presented by **Mr. Thinh Nguyen** (DevSecOps / Cloud Engineer at Styl Solutions) on the evolution of AWS Lambda:
* **Limitations of traditional Lambda:** 1:1 concurrency (one microVM per concurrent request), Cold Start latency, reliance on API Gateway for JSON event translation, and wall-clock billing even while waiting on database I/O.
* **Advantages of Lambda Web Function / Adapter:**
  * Packages full web applications (ExpressJS, FastAPI, etc.) as Docker containers (up to 10 GB) running directly on Lambda without requiring API Gateway.
  * Supports multi-concurrency (up to 128 concurrent requests per container instance), drastically reducing Cold Starts for subsequent requests.
  * Integrates directly with **Amazon CloudFront** via **Origin Access Control (OAC)** for stronger backend security.
  * CPU-processing-time billing model can save roughly 40%–70% in compute costs.
* **Trade-off:** Initial container initialization takes longer, so traditional lightweight Lambda functions remain preferable for small, isolated tasks (such as generating S3 presigned URLs).

#### 3.5. Building Asynchronous Systems with Amazon SQS
Presented by **Mr. Cam Dao** (FCAJ) on decoupling services and handling asynchronous workflows:
* **Real-world use case:** Long-running AI calls (e.g., invoking foundation models on **Amazon Bedrock**) degrade user experience if handled synchronously. Placing **Amazon SQS** in between allows the system to return a `Pending` response immediately while backend workers process tasks asynchronously.
* **Standard vs. FIFO Queues:** **Standard Queue** delivers nearly unlimited throughput with best-effort ordering, whereas **FIFO Queue** guarantees strict First-In-First-Out ordering with lower throughput ceilings.
* **Essential SQS mechanisms:** Tuning **Visibility Timeout** together with Heartbeats to prevent duplicate processing (race conditions); enabling **Long Polling** (up to 20 seconds) to minimize empty receive requests; and configuring a **Dead Letter Queue (DLQ)** to isolate failing messages after repeated retries.

#### 3.6. Starting and Sustaining Open Source Software Contributions
Presented by **Mr. Hung Tran** (Cloud Native Engineer at NAB, Top 25 AWS CDK Contributor) on building long-term open-source habits:
* **Three stages of contribution:** Going from 0 to the first PR, exploring projects (1–20 PRs), and maintaining consistent long-term discipline (20+ PRs).
* **Practical tips for beginners:** Look for `good first issue` labels or large refactoring efforts with clear conventions and templates; keep Pull Requests small, focused, and easy for maintainers to review.
* **Be proactive:** Follow **AWS "What's New"** announcements to proactively add support for newly released features or regions in tools like AWS CDK or Terraform providers rather than waiting for issues to be opened.
* **Patience and community mindset:** Reviews can take weeks or months; approaching maintainers respectfully as colleagues fosters long-term integration into the community.

### 4. Check-in Photo Proof

![Event 3 Check-in Photo - First Cloud AI Journey Community Day](/images/4-EventParticipated/event3-checkin.png)

### 5. Lessons Learned & Personal Contribution

#### 5.1. Key Personal Lessons
* **Proactively utilizing student learning resources:** AWS and the community offer high-value student programs (AWS Skill Builder Subscription, Cloud Quest, AWS Builder Center). Completing verification early accelerates both technical depth and certification preparation.
* **Pairing hands-on engineering with cost and security governance:** Hearing real internship mistakes (excessive SQS polling requests, overly broad IAM roles) reinforced that mastering cloud engineering means designing cost-effective, Least-Privilege architectures and cleaning up resources diligently.
* **Adapting to the Agentic AI era with discipline:** AI Agents are reshaping software engineering; instead of fearing change, I should learn to work alongside AI effectively while building steady technical discipline and starting small in open-source communities.

#### 5.2. Personal Contribution & Action Plan
* **Active participation & documentation:** Arrived on time, listened attentively across all 6 sessions, and recorded detailed notes on architectures, technical concepts, and engineering lessons.
* **Knowledge sharing:** After the event, I summarized my notes to guide classmates and project peers on completing **Student Verification** on AWS Builder Center and warned them about common Lambda/SQS pitfalls.
* **Concrete next steps:** Apply IaC (**AWS CDK**) and asynchronous decoupling (**Amazon SQS / EventBridge**) in upcoming coursework/projects, and begin contributing to open-source repositories via `good first issue` tasks.

### 6. Conclusion
**First Cloud AI Journey: Community Day** offered a comprehensive, deeply practical view of the AWS ecosystem—from beginner intern lessons to enterprise-scale engineering practices. The event strengthened both my technical knowledge and my motivation to grow into a disciplined, well-rounded cloud and data engineer.
