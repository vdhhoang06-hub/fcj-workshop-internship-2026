---
title: "Week 10 Worklog"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

* Implement the complete `03-api-web/` codebase on branch `feat/03-api-web` (Query Lambda, seed script, unit tests, and Chart.js frontend).
* Deploy all Serving Layer AWS services in **Region `ap-southeast-2` (Sydney)** via the AWS Management Console following Least Privilege and Free Tier cost controls.
* Verify API and HTTPS static web functionality with seeded data and open a Pull Request into `dev`.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon – Tue | - Implemented `03-api-web/lambda_query/lambda_function.py` (Python 3.12, 6-tier US EPA classifier, `Decimal` JSON serializer, `GET /aqi?city=<city\|all>`), `iam/query_lambda_policy.json`, and `scripts/seed_sample_data.py` <br> - Built the static Chart.js frontend (`index.html`, `styles.css`, `app.js`, `config.js`) and wrote 6 offline unit tests (`tests/test_query_lambda.py`) | 07/12/2026 | 08/12/2026 | [AWS Lambda Python Docs](https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html) <br> [Chart.js Documentation](https://www.chartjs.org/docs/latest/) |
| Wed | - Deployed Serving Layer on AWS Console (`ap-southeast-2`): created `aqi_city` DynamoDB table (On-Demand) and seeded 10 sample items (`5 CURRENT + 5 HISTORY_24H`) <br> - Created IAM Role `urban-aqi-query-lambda-role`, deployed `urban-aqi-query-lambda` (256 MB, 10s, No VPC), created REST API `urban-aqi-public-api` (`/aqi` `GET` with Proxy Integration, CORS, `prod` throttling 10/20, Cache OFF) <br> - Created private S3 web bucket (`Block all public access`), uploaded web files, and configured CloudFront Distribution with **OAC** (`https://d3jno4jzd8ctqc.cloudfront.net`, WAF disabled) | 09/12/2026 | 09/12/2026 | [CloudFront OAC Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| Thu – Fri | - Tested public API endpoints and live HTTPS CloudFront dashboard across all 5 cities <br> - Shared the Public API URL, CloudFront Demo URL, and deployment guide with teammates, and opened PR `feat/03-api-web` → `dev` | 10/12/2026 | 11/12/2026 | [API Gateway Throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html) |

### Week 10 Achievements

* Successfully shipped the full **Serving Layer** on AWS (`ap-southeast-2`) within Free Tier limits: **DynamoDB (`aqi_city`)**, **Least-Privilege IAM Role**, **Query Lambda**, **API Gateway (`urban-aqi-public-api`)**, and **Private S3 + CloudFront OAC** (`https://d3jno4jzd8ctqc.cloudfront.net`).
* Passed all **6 unit tests** in `test_query_lambda.py` covering US EPA tiers, `Decimal` & `null` safety, 24h capping, CORS preflight, and 400/404 responses.
* Handed off live endpoints and integration documentation cleanly to teammates via Pull Request to `dev`.
