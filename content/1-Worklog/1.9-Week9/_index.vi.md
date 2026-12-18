---
title: "Worklog Tuần 9"
date: 2026-11-30
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Chốt đề cương kiến trúc 4 tầng, chiến lược tối ưu chi phí và quy trình Git branch (`main`, `dev`, `feat/...`) cho đồ án **Serverless Urban AQI & Weather Data Lakehouse**.
* Ôn tập kỹ các dịch vụ AWS sẽ sử dụng trực tiếp trong đồ án (DynamoDB, AWS Lambda, API Gateway, S3 riêng tư + CloudFront OAC và IAM Least Privilege).
* Thiết kế bảng DynamoDB `aqi_city`, chốt tài liệu Schema Contract cho Thành viên 2, hỗ trợ tải dữ liệu lịch sử và bắt tay vào triển khai mã nguồn `03-api-web/`.

### Các công việc đã triển khai trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ 2 – Thứ 3 | - Hoàn thiện đề cương chi tiết 4 tầng kiến trúc (`Serverless Urban AQI & Weather Data Lakehouse trên AWS`) và quy tắc Git PR (`feat/03-api-web` → `dev` → `main`) <br> - Ôn tập lại các dịch vụ AWS phục vụ trực tiếp cho phần việc Tầng Serving của Thành viên 3: **DynamoDB On-Demand**, **AWS Lambda (Python 3.12)**, **API Gateway REST (Proxy Integration + Throttling)**, **S3 riêng tư + CloudFront OAC** và **IAM Least Privilege** | 30/11/2026 | 01/12/2026 | [AWS Well-Architected Cost Optimization](https://aws.amazon.com/architecture/well-architected/) <br> [Tài liệu Amazon API Gateway](https://docs.aws.amazon.com/apigateway/) |
| Thứ 4 – Thứ 5 | - Thiết kế cấu trúc bảng DynamoDB `aqi_city` (`PK: city`, `SK: type` gồm `CURRENT` và `HISTORY_24H`, xử lý an toàn trường `null`) và viết tài liệu chốt schema DynamoDB (kèm hàm `to_ddb_value()` chuyển đổi `Decimal`) bàn giao cho Thành viên 2 <br> - Hỗ trợ chạy script tải dữ liệu lịch sử OpenAQ `01-ingestion/02_download_openaq.py --part 3` (8 trạm quan trắc, tải 1.715 file `.csv.gz`) | 02/12/2026 | 03/12/2026 | [Amazon DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/) |
| Thứ 6 | - Bắt đầu triển khai mã nguồn trên nhánh `feat/03-api-web`: khởi tạo cấu trúc thư mục `03-api-web/`, viết file policy IAM quyền tối thiểu (`iam/query_lambda_policy.json`), chuẩn bị JSON mẫu và bắt đầu viết hàm Query Lambda | 04/12/2026 | 04/12/2026 | [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |

### Kết quả đạt được tuần 9

* Ôn tập vững các dịch vụ AWS dùng trong đồ án và chốt phương án triển khai Tầng Serving tiết kiệm chi phí.
* Hoàn thiện tài liệu chốt schema **DynamoDB Contract**, giúp Thành viên 2 (ETL Worker) và Thành viên 3 (API & Web) làm việc song song không bị lệch định dạng dữ liệu.
* Hỗ trợ tải **hơn 1.000 file dữ liệu lịch sử OpenAQ** của 8 trạm quan trắc (đợt 3/4) và bắt đầu triển khai code trên nhánh `feat/03-api-web`.
