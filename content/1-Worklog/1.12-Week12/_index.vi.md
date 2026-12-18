---
title: "Worklog Tuần 12"
date: 2026-12-15
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12

* Soạn sẵn quy trình và checklist dọn dẹp tài nguyên AWS của Tầng Serving (Thành viên 3) cùng bước `Unsubscribe` QuickSight để thực hiện xóa sạch vào cuối tháng 12 sau khi chấm điểm xong, đồng thời theo dõi AWS Budgets.
* Ôn tập, hệ thống hóa lại những kiến thức cần thiết và các phần quan trọng nhất đã học trong kỳ thực tập.
* Dành khoảng thời gian cuối kỳ thực tập (sau mốc nộp báo cáo tối 19/12 đến **01/01/2027**) để nhớ lại toàn bộ chặng đường 3 tháng tại FCAJ và xác định hướng phát triển tiếp theo.

### Các công việc đã triển khai trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ 2 – Thứ 3 | - Soạn sẵn quy trình và checklist dọn dẹp tài nguyên Phần 3 đúng thứ tự (tắt và xóa CloudFront + OAC, xóa API Gateway, xóa Query Lambda, làm trống và xóa S3 Web bucket, xóa bảng DynamoDB `aqi_city`, dọn CloudWatch Logs & IAM Role) cùng bước `Unsubscribe` QuickSight để đến cuối tháng 12 thực hiện xóa đồng bộ <br> - Theo dõi AWS Budgets và Billing Console bảo đảm chi phí trong tầm kiểm soát | 21/12/2026 | 22/12/2026 | [Checklist Clean-up 5.4.5](/vi/5-workshop/5.4-api-web/5.4.5-demo-testing-cleanup/) <br> [Kiểm soát FinOps 5.4.6](/vi/5-workshop/5.4-api-web/5.4.6-quicksight/) |
| Thứ 4 – Thứ 6 | - Ôn tập và hệ thống hóa lại những kiến thức trọng tâm, cần thiết nhất đã tích lũy: **IAM Least Privilege**, **S3 Data Lakehouse & tối ưu truy vấn Athena** (Parquet/ORC, Partitioning, kích thước file), **thiết kế schema DynamoDB**, **kiến trúc Serverless Lambda + API Gateway + CloudFront OAC** và **quản trị QuickSight SCP & FinOps** <br> - Lưu trữ gọn gàng mã nguồn, bộ unit test, tài liệu Schema Contract và các chứng nhận hoàn thành khóa học | 23/12/2026 | 25/12/2026 | [Blog 1](/vi/3-blogsposted/3.1-blog1/) <br> [Workshop Phần 5.4](/vi/5-workshop/5.4-api-web/) |
| Thứ 7 – Thứ 6 tuần sau | - Nhớ lại toàn bộ hành trình 3 tháng thực tập (`01/10/2026 – 01/01/2027`), nhìn lại góp ý của các anh chị Admin FCAJ và nhóm, đồng thời lập kế hoạch học tiếp chuyên ngành Data Engineering cùng chứng chỉ AWS | 26/12/2026 | 01/01/2027 | [Tự đánh giá](/vi/6-self-evaluation/) <br> [Chia sẻ & Góp ý](/vi/7-feedback/) |

### Kết quả tuần 12 & Nhớ lại hành trình thực tập

Nhìn lại trọn vẹn **3 tháng thực tập (01/10/2026 – 01/01/2027)** sau khi hoàn thành mốc nộp báo cáo tối ngày 19/12:

* **Ôn lại những nền tảng quan trọng từ cơ bản đến hệ thống chạy thật:** Tháng 10, em bắt đầu từ những kiến thức nền tảng nhất như tạo tài khoản AWS Free Tier, cấu hình IAM, AWS Budgets, AWS CLI và kiếm từng badge đầu tiên trên AWS Builder Center. Sang tháng 11, em hoàn thành hai khóa học **AWS Cloud Practitioner Essentials** và **Data Engineering on AWS - Foundations**, đồng thời viết và đăng **Blog số 1** về tối ưu Athena trên S3. Đến tháng 12, em trực tiếp thiết kế Schema Contract DynamoDB, viết Query Lambda Python kèm unit test, dựng API Gateway + S3 riêng tư + CloudFront OAC, thiết lập phân quyền QuickSight SCP/FinOps và đưa trang Web AQI & Thời tiết chạy thật với tốc độ phản hồi ~14 ms. Việc ôn lại toàn bộ các phần trọng tâm này và chuẩn bị sẵn kế hoạch dọn dẹp tài nguyên ở tuần cuối giúp em nắm chắc hơn tư duy đánh đổi kiến trúc, bảo mật và tối ưu chi phí.
* **Trưởng thành qua cộng đồng và làm việc nhóm:** Tham gia đủ 04 sự kiện (**Buildrathon Kickoff**, **AWS Cloud & AI Day Hanoi Watch Party**, **FCAJ Community Day** và **AWS Student Community Day Vietnam 2026**) cùng quá trình phối hợp trong nhóm 4 thành viên giúp em hiểu rõ giá trị của việc thống nhất Contract rõ ràng, tuân thủ quy trình Git branch, tư duy tối ưu chi phí và thái độ làm việc tôn trọng, hòa đồng.
* **Định hướng sau kỳ thực tập:** Từ nền tảng đã tích lũy tại FCAJ, em dự định đào sâu hơn mảng **Data Engineering trên AWS** (Amazon Athena, AWS Glue, kiến trúc Lakehouse Parquet, cùng Infrastructure as Code với AWS CDK/Terraform) và chuẩn bị thi chứng chỉ AWS Cloud trong thời gian tới.
