---
title: "Week 12 Worklog"
date: 2026-12-15
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives

* Prepare the step-by-step AWS resource clean-up checklist and teardown order so all temporary Serving Layer and QuickSight resources can be safely deleted at the end of December after final grading, while monitoring AWS Budgets.
* Review and consolidate the essential, most important AWS and Data Engineering knowledge gained throughout the internship.
* Reflect on the entire 3-month FCAJ internship journey (leading up to **January 1, 2027**) and set concrete post-internship goals.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon – Tue | - Prepared the complete clean-up checklist and teardown sequence for Member 3 resources (CloudFront + OAC, API Gateway, Query Lambda, S3 Web bucket, DynamoDB `aqi_city`, CloudWatch Logs & IAM Role) and the QuickSight `Unsubscribe` procedure to execute cleanly at the end of December after grading <br> - Monitored AWS Budgets & Billing Console to keep usage safe | 21/12/2026 | 22/12/2026 | [Clean-up Checklist 5.4.5](/5-workshop/5.4-api-web/5.4.5-demo-testing-cleanup/) <br> [QuickSight FinOps 5.4.6](/5-workshop/5.4-api-web/5.4.6-quicksight/) |
| Wed – Fri | - Reviewed and systematized the core, most important topics learned across the internship: **IAM Least Privilege**, **S3 Data Lakehouse & Athena query optimization** (Parquet/ORC, partitioning, file sizing), **DynamoDB schema design**, **Serverless Lambda + API Gateway + CloudFront OAC**, and **QuickSight multi-account SCP & FinOps** <br> - Archived codebase, unit tests, schema contracts, and certificates cleanly | 23/12/2026 | 25/12/2026 | [Blog Post 1](/3-blogsposted/3.1-blog1/) <br> [Workshop Section 5.4](/5-workshop/5.4-api-web/) |
| Sat – Next Fri | - Reflected on the complete 3-month internship journey (`01/10/2026 – 01/01/2027`), reviewed feedback from FCAJ Admins and teammates, and outlined next steps for Data Engineering & AWS certifications | 26/12/2026 | 01/01/2027 | [Self-evaluation](/6-self-evaluation/) <br> [Sharing and Feedback](/7-feedback/) |

### Week 12 Achievements & Journey Reflection

Looking back across the full **3 months (October 1, 2026 – January 1, 2027)** after submitting our final report on the evening of December 19:

* **Consolidating essential skills from basics to a live Serverless system:** In October, I started from scratch with AWS Free Tier, IAM, Budgets, CLI, and AWS Builder Center starter badges. In November, I earned completion certificates for **AWS Cloud Practitioner Essentials** and **Data Engineering on AWS - Foundations**, and published **Blog Post 1** on Athena/S3 optimization. In December, I designed a DynamoDB schema contract, wrote Python Lambda + unit tests, configured API Gateway + private S3 + CloudFront OAC, set up QuickSight SCP/FinOps permissions, and shipped a real HTTPS Air Quality Dashboard responding in ~14 ms. Reviewing these core building blocks and preparing the clean-up plan in the final week helped lock in both architectural trade-offs and security/cost habits.
* **Growing through community & teamwork:** Attending 4 technical events (**Buildrathon Kickoff**, **AWS Cloud & AI Day Hanoi Watch Party**, **FCAJ Community Day**, and **AWS Student Community Day Vietnam 2026**) and working within a 4-member team taught me how clear contracts, Git branch discipline, cost awareness, and mutual respect turn individual tasks into a working end-to-end architecture.
* **Next steps after the internship:** Building on this foundation, I plan to deepen my hands-on **Data Engineering on AWS** skills (Athena, Glue, Parquet Lakehouse pipelines, and Infrastructure as Code with AWS CDK/Terraform) and prepare for my AWS Cloud certification.
