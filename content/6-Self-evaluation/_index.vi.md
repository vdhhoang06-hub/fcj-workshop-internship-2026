---
title: "Tự đánh giá"
date: 2026-12-15
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong suốt quá trình thực tập trong chương trình **First Cloud AI Journey (FCAJ)** tại **Công ty TNHH Amazon Web Services Việt Nam** (từ **01/10/2026** đến **01/01/2027**), em đã có cơ hội quý báu để kết nối kiến thức chuyên ngành **Kỹ thuật Dữ liệu (Data Engineering)** tại Trường Đại học Công nghệ Kỹ thuật TP.HCM (HCM-UTE) với môi trường làm việc chuyên nghiệp và hệ sinh thái điện toán đám mây AWS.

Trong kỳ thực tập, em đã xây dựng được nền tảng vững chắc về các dịch vụ AWS cốt lõi (IAM, EC2, VPC, S3, RDS, DynamoDB, AWS Budgets và AWS CLI), hoàn thành 02 khóa học trên AWS Skill Builder (**AWS Cloud Practitioner Essentials** và **Data Engineering on AWS - Foundations**), chủ động xây dựng hồ sơ cùng badges trên **AWS Builder Center**, tham dự đầy đủ 04 sự kiện công nghệ (**Buildrathon Kickoff cùng CMC Global**, **AWS Cloud & AI Day Hanoi – Watch Party**, **FCAJ Community Day** và **AWS Student Community Day Vietnam 2026** ngày 21/11), viết hoàn chỉnh **Blog số 1** về tối ưu truy vấn Amazon Athena trên S3, và trực tiếp triển khai **Phần 5.4 (Tầng Serving: DynamoDB, Query Lambda, Public REST API, Web tĩnh S3 + CloudFront OAC và Thiết lập QuickSight đa tài khoản SCP/IAM/FinOps)** cho hệ thống **Serverless Urban AQI & Weather Data Lakehouse** của nhóm.

Để nhìn nhận khách quan quá trình rèn luyện của bản thân, em xin tự đánh giá theo từng tiêu chí dưới đây:

### Bảng tự đánh giá theo tiêu chí

| STT | Tiêu chí | Tốt | Khá | Trung bình | Nhận xét cụ thể |
| --- | --- | :---: | :---: | :---: | --- |
| 1 | **Kiến thức chuyên môn** | ✅ | ☐ | ☐ | Em nắm vững nền tảng các nhóm dịch vụ AWS cốt lõi (Compute, Storage, Networking, Database, Security, Cost Management). Đã hoàn thành cả hai khóa **AWS Cloud Practitioner Essentials** và **Data Engineering on AWS - Foundations**, đồng thời vận dụng kiến thức S3 Lakehouse, Amazon Athena và DynamoDB vào Blog số 1 cùng đồ án nhóm. |
| 2 | **Khả năng tự học & nghiên cứu** | ✅ | ☐ | ☐ | Chủ động khai thác các nguồn tài liệu chính thống từ AWS Study Group, AWS Skill Builder, AWS Builder Center và tài liệu kỹ thuật AWS. Em có thói quen ghi chép cẩn thận tại các sự kiện và tự nghiên cứu cơ chế tối ưu Amazon Athena (Parquet vs. CSV/JSON, Small Files Problem, Over-partitioning) để viết Blog số 1. |
| 3 | **Tính chủ động trong công việc** | ☐ | ✅ | ☐ | Em chủ động hoàn thành các bước onboarding, cấu hình AWS & Budgets, tham dự sự kiện, học chứng chỉ và bàn giao đúng hạn code Tầng Serving (`03-api-web/`) kèm tài liệu chốt schema bàn giao cho nhóm. Em vẫn muốn rèn thêm sự chủ động đặt câu hỏi phản biện kiến trúc sớm hơn trong các buổi họp nhóm. |
| 4 | **Kỷ luật & tuân thủ quy định** | ✅ | ☐ | ☐ | Chấp hành nghiêm túc nội quy của chương trình FCAJ, giữ trật tự và tác phong đúng mực tại văn phòng, tuân thủ quy trình Git branch (`feat/03-api-web` → `dev`) cũng như kỷ luật kiểm soát chi phí AWS Free Tier (không gắn VPC/NAT Gateway, tắt API Cache, tắt WAF và dọn dẹp tài nguyên đúng thứ tự). |
| 5 | **Kỹ năng giao tiếp** | ☐ | ✅ | ☐ | Em giao tiếp lễ phép, rõ ràng và tôn trọng khi trao đổi, nhờ các anh chị hướng dẫn hoặc phối hợp cùng nhóm. Em đã viết tài liệu chốt Schema và hướng dẫn triển khai rõ ràng, đồng thời mong muốn rèn luyện thêm sự tự tin khi thuyết trình kỹ thuật trực tiếp. |
| 6 | **Làm việc nhóm (Teamwork)** | ✅ | ☐ | ☐ | Luôn giữ tinh thần hòa đồng, tôn trọng và hợp tác tốt với mọi người trong nhóm cũng như tập thể, không để xảy ra xích mích. Hỗ trợ tải dữ liệu lịch sử OpenAQ (`part 3`), phối hợp nhịp nhàng với Thành viên 2 qua DynamoDB Contract và chia sẻ ghi chú sự kiện cho các bạn. |
| 7 | **Năng lực giải quyết vấn đề** | ☐ | ✅ | ☐ | Đã giải quyết tốt bài toán giữ độ trễ API dưới 50ms (đo thực tế trên Lambda đạt `14,18 ms`) tối ưu trong hạn mức Free Tier, xử lý an toàn kiểu `Decimal` và trường cảm biến `null`, gỡ lỗi SCP `us-east-1` khi kích hoạt QuickSight và viết 6 unit test ngoại tuyến (`test_query_lambda.py`). Em muốn thực hành thêm việc truy vết log/sự cố ở quy mô hệ thống lớn hơn. |
| 8 | **Đóng góp cho Workshop** | ✅ | ☐ | ☐ | Thiết kế và triển khai hoàn chỉnh **Tầng Serving & Thiết lập BI (Phần 5.4)** cho hệ thống **Serverless Urban AQI & Weather Data Lakehouse** tại `ap-southeast-2`: bảng DynamoDB `aqi_city` (On-Demand), IAM Role Least Privilege, Query Lambda Python 3.12 (`14,18 ms`), REST API Gateway có Throttling & CORS, Web tĩnh S3 riêng tư + CloudFront OAC chạy thật trên HTTPS, cấu hình QuickSight SCP/IAM/FinOps cho Thành viên 4, unit test và tài liệu Lab Guide song ngữ (`5.4.1`–`5.4.6`). |
| 9 | **Đánh giá tổng thể** | ✅ | ☐ | ☐ | Em nhận thấy bản thân đã tiến bộ rõ rệt từ việc học nền tảng AWS đến việc tự tay triển khai và nghiệm thu thành công một hệ thống API & Web Serverless thực tế trong hạn mức Free Tier, đồng thời có kế hoạch rõ ràng để tiếp tục đào sâu mảng Kỹ thuật Dữ liệu. |

### Điểm mạnh của bản thân

* **Kỷ luật tự học và hoàn thành mục tiêu:** Hoàn thành đều đặn lộ trình AWS Skill Builder (2 chứng nhận), tham gia đủ 4 sự kiện, viết Blog số 1 và bàn giao trọn vẹn Tầng Serving chạy thật ở `ap-southeast-2`.
* **Tác phong nghiêm túc, hòa đồng:** Tuân thủ tốt nội quy của đơn vị thực tập, lắng nghe tiếp thu góp ý từ các anh chị và duy trì mối quan hệ hòa thuận với các bạn.
* **Ghi chép trung thực, có hệ thống:** Tổng hợp đầy đủ kiến thức từ quá trình tự học, sự kiện và tài liệu bàn giao kỹ thuật mà không phóng đại số liệu chưa kiểm chứng.

### Điểm cần cải thiện và kế hoạch rèn luyện

* **Tăng cường thực hành Data Engineering & tự động hóa IaC:** Mở rộng từ thao tác AWS Console và Lambda Python sang tự động hóa toàn bộ Lakehouse pipeline (AWS Glue, Athena, Step Functions) bằng **AWS CDK / Terraform**.
* **Nâng cao kỹ năng quan sát và xử lý sự cố:** Thực hành sâu hơn việc giám sát hệ thống, phân tích log và cảnh báo qua **Amazon CloudWatch** trên các hệ thống có lưu lượng lớn.
* **Cải thiện kỹ năng trình bày kỹ thuật:** Rèn luyện khả năng trình bày ý tưởng kiến trúc, giải thích các lựa chọn kỹ thuật và dự toán chi phí tự tin hơn trong các buổi trao đổi với nhóm và các anh chị.
