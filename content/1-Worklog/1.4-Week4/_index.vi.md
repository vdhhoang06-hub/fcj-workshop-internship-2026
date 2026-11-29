---
title: "Worklog Tuần 4"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

* Bắt đầu lộ trình tự học bài bản trên nền tảng **AWS Skill Builder**, trọng tâm là khóa học **AWS Cloud Practitioner Essentials**.
* Tham gia sự kiện **First Cloud AI Journey: Community Day (FCAJ Community Day)** để học hỏi kinh nghiệm thực tế từ các chuyên gia và anh chị cựu thực tập sinh về kiến trúc Serverless, Agentic AI trong SDLC, Amazon SQS và các nguồn tài nguyên dành cho sinh viên.

### Các công việc đã triển khai trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ 3 | - Khám phá danh mục khóa học nhập môn trên AWS Skill Builder <br> - Đăng ký và bắt đầu học khóa **AWS Cloud Practitioner Essentials** (Giới thiệu AWS, lợi ích điện toán đám mây, các dịch vụ Compute cốt lõi) | 27/10/2026 | 27/10/2026 | [AWS Skill Builder - Get Started](https://skillbuilder.aws/category/getstarted) <br> [AWS Cloud Practitioner Essentials](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials/8D79F3AVR7) |
| Thứ 4 – Thứ 6 | - Tiếp tục học các chương về Hạ tầng toàn cầu (Global Infrastructure: Region, Availability Zone, Edge Location) và Mạng (Networking) trong khóa AWS Cloud Practitioner Essentials | 28/10/2026 | 30/10/2026 | [AWS Cloud Practitioner Essentials](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials/8D79F3AVR7) |
| Thứ 7 | - Tham dự sự kiện **First Cloud AI Journey: Community Day** (08:30 – 12:30 tại tòa nhà Bitexco Financial Tower, Quận 1, TP.HCM) <br> - Ghi chép chi tiết 6 phiên chia sẻ: lộ trình học AWS & Student Verification, Software Factory với Agentic AI, kinh nghiệm làm Web Game Serverless, AWS Lambda Web Function/Adapter, hệ thống bất đồng bộ với Amazon SQS và đóng góp mã nguồn mở | 31/10/2026 | 31/10/2026 | [Báo cáo chi tiết Sự kiện 3](/vi/4-eventparticipated/4.3-event3/) |

### Kết quả đạt được tuần 4

* Chính thức triển khai việc học **AWS Cloud Practitioner Essentials** trên **AWS Skill Builder** và hoàn thành các học phần đầu về khái niệm đám mây, dịch vụ tính toán và hạ tầng toàn cầu.
* Tham gia trọn vẹn sự kiện **FCAJ Community Day** và đúc kết được nhiều kinh nghiệm thực tiễn:
  * Biết cách xác thực tài khoản sinh viên (**Student Verification**) để tiếp cận các nguồn tài nguyên học tập chính hãng của AWS.
  * Nắm được các lỗi thực tế cần tránh khi triển khai Serverless (lỗi polling giữa Lambda và SQS gây tốn requests, gộp chung IAM Role, lưu secret trực tiếp vào biến môi trường) và tầm quan trọng của IaC (AWS CDK/CloudFormation).
  * Hiểu rõ cơ chế tách rời hệ thống bất đồng bộ với **Amazon SQS** (Standard vs. FIFO, Visibility Timeout, Long Polling, Dead Letter Queue).
* Tổng hợp và chia sẻ lại ghi chú sự kiện cho các bạn cùng lớp để cùng tránh các lỗi phổ biến khi thực hành AWS.
