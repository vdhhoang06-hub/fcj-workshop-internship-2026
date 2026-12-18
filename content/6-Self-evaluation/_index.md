---
title: "Self-evaluation"
date: 2026-12-15
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During my internship in the **First Cloud AI Journey (FCAJ)** program at **Amazon Web Services Viet Nam Company Limited** (from **October 1, 2026** to **December 31, 2026**), I have had a valuable opportunity to bridge my **Data Engineering** studies at Ho Chi Minh City University of Technology and Engineering (HCM-UTE) with real-world cloud computing practices on AWS.

Throughout the internship, I built a solid foundation in core AWS services (IAM, EC2, VPC, S3, RDS, DynamoDB, Budgets, and CLI), completed two AWS Skill Builder courses (**AWS Cloud Practitioner Essentials** and **Data Engineering on AWS - Foundations**), actively earned starter badges on **AWS Builder Center**, attended four technical community events (**Buildrathon Kickoff with CMC Global**, **AWS Cloud & AI Day Hanoi – Watch Party**, **FCAJ Community Day**, and **AWS Student Community Day Vietnam 2026** on 21/11), published **Blog Post 1** on optimizing Amazon Athena queries on S3, and implemented **Section 5.4 (Serving Layer: DynamoDB, Query Lambda, Public REST API, Static Web on S3 + CloudFront OAC, and QuickSight Multi-Account SCP/IAM/FinOps Setup)** for our team's **Serverless Urban AQI & Weather Data Lakehouse** project.

Below is my objective self-evaluation across the program's criteria:

### Criteria-Based Self-Evaluation

| No. | Criterion | Good | Fair | Average | Specific Comments |
| --- | --- | :---: | :---: | :---: | --- |
| 1 | **Professional Knowledge** | ✅ | ☐ | ☐ | Built solid foundational cloud knowledge across Compute, Storage, Networking, Database, Security, and Cost Management. Completed both **AWS Cloud Practitioner Essentials** and **Data Engineering on AWS - Foundations**, and applied AWS Athena, S3 Lakehouse, and DynamoDB concepts directly in Blog Post 1 and our team project. |
| 2 | **Self-learning & Research Ability** | ✅ | ☐ | ☐ | Proactively utilized AWS Study Group, AWS Skill Builder, AWS Builder Center, and official AWS documentation. Actively took structured notes at technical events and researched Athena performance optimization (Parquet vs. CSV/JSON, Small Files Problem, Over-partitioning) to write Blog Post 1. |
| 3 | **Proactiveness** | ☐ | ✅ | ☐ | Regularly stayed on top of onboarding tasks, AWS account & Budgets setup, event participation, self-paced courses, and delivering my Serving Layer (`03-api-web/`) on schedule with clear schema handoff documentation for teammates. I still aim to raise architectural questions even earlier in group projects. |
| 4 | **Discipline & Compliance** | ✅ | ☐ | ☐ | Strictly adhered to FCAJ workplace regulations, office conduct guidelines, reporting standards, Git branch workflow (`feat/03-api-web` → `dev`), and AWS Free Tier cost-control habits (No VPC/NAT Gateway, API Cache OFF, WAF OFF, structured Clean-up). |
| 5 | **Communication Skills** | ☐ | ✅ | ☐ | Communicated politely, clearly, and respectfully when asking the seniors for guidance and syncing with teammates. Documented clear integration contracts and Console deployment guides, while still wanting to improve live technical presentation confidence. |
| 6 | **Teamwork** | ✅ | ☐ | ☐ | Maintained a positive, cooperative, and harmonious attitude with everyone in the team and office without conflicts. Assisted with OpenAQ batch ingestion (`part 3`), coordinated smoothly with Member 2 on DynamoDB schema integration, and shared event notes with peers. |
| 7 | **Problem-solving Capability** | ☐ | ✅ | ☐ | Applied practical problem-solving to keep Serving Layer latency under 50ms (~14.18 ms measured in Lambda) within Free Tier limits, safely handle `Decimal` and `null` sensor fields, resolve Organizations SCP `us-east-1` blocking for QuickSight, and write 6 offline unit tests (`test_query_lambda.py`). I still want more practice debugging distributed CloudWatch/Athena logs at larger scale. |
| 8 | **Contribution to Workshop** | ✅ | ☐ | ☐ | Designed and deployed the complete **Serving Layer & QuickSight Enablement (Section 5.4)** of our **Serverless Urban AQI & Weather Data Lakehouse** on `ap-southeast-2`: DynamoDB `aqi_city` (On-Demand), Least-Privilege IAM Role, Python 3.12 Query Lambda (~14.18 ms), Regional REST API with Throttling & CORS, Private S3 + CloudFront OAC live HTTPS dashboard, multi-account QuickSight SCP/IAM/FinOps setup for Member 4, unit tests, and full bilingual Lab Guide (`5.4.1`–`5.4.6`). |
| 9 | **Overall Evaluation** | ✅ | ☐ | ☐ | Made clear, measurable growth from foundational AWS learning to shipping a real live Serverless API & Web Dashboard within Free Tier constraints, while keeping a clear plan to continue strengthening Data Engineering skills. |

### Key Strengths

* **Consistent execution & follow-through:** Completed both foundational AWS Skill Builder courses, attended 4 events, wrote Blog Post 1, and delivered a verified, sub-50ms Serverless Serving Layer in `ap-southeast-2`.
* **Professional attitude & respect:** Maintained strict compliance with FCAJ regulations, listened attentively to feedback from the seniors, and maintained harmonious relationships with my peers.
* **Honest, structured documentation:** Kept clear, factual notes from weekly learning sessions, technical events, and system contracts without fabricating unverified results.

### Areas for Improvement & Action Plan

* **Deepen hands-on Data Engineering & IaC automation:** Expand beyond Console deployment and Python Lambda to automate full Lakehouse pipelines (AWS Glue, Athena, Step Functions) using **AWS CDK / Terraform**.
* **Sharpen distributed observability & debugging:** Practice deeper troubleshooting across **Amazon CloudWatch** logs, metrics, and alarms in production-like workloads.
* **Strengthen technical communication & presentation:** Practice explaining architectural trade-offs and cost estimations more confidently during discussions with my teammates and the seniors.
