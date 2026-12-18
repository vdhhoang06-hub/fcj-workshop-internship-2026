---
title: "Worklog Tuần 10"
date: 2026-12-07
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

* Lập trình hoàn chỉnh mã nguồn `03-api-web/` trên nhánh `feat/03-api-web` (Query Lambda, script nạp dữ liệu mẫu, unit tests và giao diện Web tĩnh Chart.js).
* Triển khai toàn bộ hạ tầng Tầng Serving trên **AWS Region `ap-southeast-2` (Sydney)** bằng AWS Management Console, tuân thủ Least Privilege và tối ưu Free Tier.
* Kiểm thử API cùng giao diện HTTPS với dữ liệu mẫu và tạo Pull Request vào nhánh `dev`.

### Các công việc đã triển khai trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ 2 – Thứ 3 | - Viết `03-api-web/lambda_query/lambda_function.py` (Python 3.12, phân loại 6 mức US EPA, chuyển đổi `Decimal`, endpoint `GET /aqi?city=<city\|all>`), `iam/query_lambda_policy.json` và script `seed_sample_data.py` <br> - Xây dựng giao diện Web Chart.js (`index.html`, `styles.css`, `app.js`, `config.js`) và viết 6 unit test (`tests/test_query_lambda.py`) | 07/12/2026 | 08/12/2026 | [AWS Lambda Python Docs](https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html) <br> [Tài liệu Chart.js](https://www.chartjs.org/docs/latest/) |
| Thứ 4 | - Triển khai Tầng Serving trên AWS Console (`ap-southeast-2`): tạo bảng DynamoDB `aqi_city` (On-Demand) và nạp 10 bản ghi mẫu (`5 CURRENT + 5 HISTORY_24H`) <br> - Tạo IAM Role `urban-aqi-query-lambda-role`, tạo `urban-aqi-query-lambda` (256 MB, 10s, không VPC), dựng REST API `urban-aqi-public-api` (`/aqi` `GET` Lambda Proxy Integration, CORS, stage `prod` bật throttling 10/20, tắt Cache) <br> - Tạo S3 bucket Web riêng tư (`Block all public access`), upload 4 file tĩnh và cấu hình CloudFront Distribution với **OAC** (`https://d3jno4jzd8ctqc.cloudfront.net`, tắt WAF) | 09/12/2026 | 09/12/2026 | [Hướng dẫn CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| Thứ 5 – Thứ 6 | - Kiểm thử trực tiếp Public API và giao diện HTTPS CloudFront cho đủ 5 thành phố <br> - Bàn giao link API, link Web Live Demo và tài liệu hướng dẫn cho nhóm, đồng thời tạo PR từ `feat/03-api-web` vào `dev` | 10/12/2026 | 11/12/2026 | [API Gateway Throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html) |

### Kết quả đạt được tuần 10

* Triển khai thành công toàn bộ **Tầng Serving** trên AWS (`ap-southeast-2`) tối ưu trong hạn mức Free Tier: **DynamoDB (`aqi_city`)**, **IAM Role quyền tối thiểu**, **Query Lambda**, **API Gateway (`urban-aqi-public-api`)** và **S3 riêng tư + CloudFront OAC** (`https://d3jno4jzd8ctqc.cloudfront.net`).
* Chạy đạt toàn bộ **6/6 unit tests** trong `test_query_lambda.py` cho logic phân loại US EPA, xử lý `Decimal`/`null`, cắt 24h và kiểm soát lỗi 400/404.
* Bàn giao đầy đủ endpoint và tài liệu tích hợp cho các thành viên khác qua Pull Request vào `dev`.
