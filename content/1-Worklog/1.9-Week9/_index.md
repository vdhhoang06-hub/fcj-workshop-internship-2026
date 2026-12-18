---
title: "Week 9 Worklog"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Finalize the 4-layer architecture outline, cost-optimization strategy, and Git branching workflow (`main`, `dev`, `feat/...`) for our **Serverless Urban AQI & Weather Data Lakehouse** project.
* Review the AWS services required for my assigned Serving Layer (DynamoDB, AWS Lambda, API Gateway, Private S3 + CloudFront OAC, and IAM Least Privilege).
* Design the `aqi_city` DynamoDB schema contract for Member 2, assist with historical data ingestion, and start building the `03-api-web/` implementation.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon – Tue | - Finalized the 4-layer project outline (`Serverless Urban AQI & Weather Data Lakehouse on AWS`) and Git PR rules (`feat/03-api-web` → `dev` → `main`) <br> - Reviewed all AWS services needed for Member 3's Serving Layer: **DynamoDB On-Demand**, **AWS Lambda (Python 3.12)**, **API Gateway REST (Proxy Integration + Throttling)**, **Private S3 + CloudFront OAC**, and **IAM Least Privilege** | 30/11/2026 | 01/12/2026 | [AWS Well-Architected Cost Optimization](https://aws.amazon.com/architecture/well-architected/) <br> [Amazon API Gateway Docs](https://docs.aws.amazon.com/apigateway/) |
| Wed – Thu | - Designed the `aqi_city` DynamoDB schema (`PK: city`, `SK: type` with `CURRENT` and `HISTORY_24H`, null-safe pollutants) and wrote the DynamoDB schema contract (including `to_ddb_value()` Decimal conversion) for Member 2 <br> - Assisted with batch historical data collection via `01-ingestion/02_download_openaq.py --part 3` (8 stations, downloading more than 1,000 `.csv.gz` measurement files) | 02/12/2026 | 03/12/2026 | [Amazon DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/) |
| Fri | - Started hands-on implementation on branch `feat/03-api-web`: set up the `03-api-web/` directory structure, authored the Least-Privilege IAM policy (`iam/query_lambda_policy.json`), prepared sample seed payloads, and began writing the Query Lambda handler | 04/12/2026 | 04/12/2026 | [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |

### Week 9 Achievements

* Reviewed and solidified how Serving Layer AWS services connect together cleanly in a cost-effective architecture.
* Delivered a clear **DynamoDB Contract** enabling Member 2 (ETL Worker) and Member 3 (API & Web) to develop in parallel without schema mismatches.
* Assisted with collecting **more than 1,000 historical OpenAQ measurement files** across 8 stations in batch 3/4 and kicked off initial coding on branch `feat/03-api-web`.
