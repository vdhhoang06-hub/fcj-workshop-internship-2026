---
title: "Week 11 Worklog"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

* Verify end-to-end live data integration between Member 1 (Ingestion), Member 2 (ETL Worker), and Member 3 (DynamoDB + Public REST API + CloudFront Web Dashboard), and configure **Amazon QuickSight** multi-account SCP/IAM permissions and FinOps controls for Member 4.
* Capture AWS Console and live HTTPS demo screenshots and complete bilingual documentation for **Workshop Section 5.4** (`5.4.1`-`5.4.6`).
* Meet with all 4 team members from Wednesday to Friday to merge all 3 group Blog posts and all 4 Workshop sections, review the entire report website, and submit on **Saturday evening, December 19, 2026**.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon – Tue | - Verified live hourly data written by Member 2 into `aqi_city` (10 items / 28.5 KB across 5 cities) and confirmed live CloudFront dashboard (`https://d3jno4jzd8ctqc.cloudfront.net`) rendering real readings (`14.18 ms` Lambda latency, `208 ms` total load) <br> - Resolved Organizations SCP `us-east-1` denial and configured **Amazon QuickSight** permissions (`TV4QuickSightAthenaPolicy`, standard `Admin`/`Author` seats, and FinOps guardrails) for Member 4 (`5.4.6`), capturing Console and Web screenshots | 14/12/2026 | 15/12/2026 | [Live Demo Dashboard](https://d3jno4jzd8ctqc.cloudfront.net) <br> [Workshop 5.4.5](/5-workshop/5.4-api-web/5.4.5-demo-testing-cleanup/) <br> [Workshop 5.4.6](/5-workshop/5.4-api-web/5.4.6-quicksight/) |
| Wed – Fri | - Held full 4-member team syncs to consolidate and merge all **3 group Blog posts** (`3-BlogsPosted`) and merge all **4 members' Workshop sections** (`5.1`–`5.5`, including my Section `5.4.1`–`5.4.6` bilingual documentation) | 16/12/2026 | 18/12/2026 | [Workshop Section 5.4](/5-workshop/5.4-api-web/) <br> [Blogs Posted](/3-blogsposted/) |
| Sat | - Reviewed all bilingual pages, sidebar navigation, images, and links across the report website <br> - Verified GitHub Actions deployment and submitted the final report on **Saturday, December 19, 2026** | 19/12/2026 | 19/12/2026 | [FCAJ Project Rules](https://hcm-rules.awsfcaj.com/project/content) |

### Week 11 Achievements

* Confirmed real end-to-end live data flowing hourly from Ingestion → ETL Worker → `aqi_city` → `urban-aqi-query-lambda` (`14.18 ms`) → API Gateway → CloudFront HTTPS Web Dashboard, and enabled Amazon QuickSight safely for Member 4.
* Completed bilingual documentation for **Workshop Section 5.4** (`5.4.1`–`5.4.6`) and collaborated with all 4 teammates to merge the 3 Blogs and full Workshop report.
* Completed full bilingual verification and submitted the final report on **December 19, 2026**.
