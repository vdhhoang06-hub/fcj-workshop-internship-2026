---
title: "Worklog Tuần 11"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

* Nghiệm thu tích hợp End-to-End luồng dữ liệu thật từ Thành viên 1 (Ingestion), Thành viên 2 (ETL Worker) vào bảng DynamoDB `aqi_city` và giao diện Web CloudFront của Thành viên 3, đồng thời thiết lập quyền **Amazon QuickSight** đa tài khoản (SCP/IAM) và kiểm soát FinOps cho Thành viên 4.
* Lưu lại đầy đủ ảnh chụp AWS Console, ảnh demo Web thực tế và hoàn thiện tài liệu **Workshop Phần 5.4** (`5.4.1`-`5.4.6`).
* Họp đủ cả 4 thành viên vào Thứ 4, Thứ 5, Thứ 6 để gộp đủ **3 bài Blogs** và gộp toàn bộ báo cáo **Workshop** của 4 thành viên, rà soát hoàn chỉnh và nộp bài vào **tối Thứ Bảy, ngày 19/12/2026**.

### Các công việc đã triển khai trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| Thứ 2 – Thứ 3 | - Kiểm tra dữ liệu thật được Thành viên 2 ghi định kỳ vào bảng `aqi_city` (10 bản ghi / 28,5 KB cho 5 thành phố) và xác nhận Web CloudFront (`https://d3jno4jzd8ctqc.cloudfront.net`) hiển thị số liệu thật với thời gian xử lý Lambda `14,18 ms` (tổng tải `208 ms`) <br> - Xử lý lỗi SCP `us-east-1` và cấu hình **Amazon QuickSight** (`TV4QuickSightAthenaPolicy`, tài khoản `Admin`/`Author` thường, kiểm soát FinOps) cho Thành viên 4 (`5.4.6`), chụp đủ ảnh Console & Web | 14/12/2026 | 15/12/2026 | [Live Demo Dashboard](https://d3jno4jzd8ctqc.cloudfront.net) <br> [Workshop 5.4.5](/vi/5-workshop/5.4-api-web/5.4.5-demo-testing-cleanup/) <br> [Workshop 5.4.6](/vi/5-workshop/5.4-api-web/5.4.6-quicksight/) |
| Thứ 4 – Thứ 6 | - Họp toàn bộ 4 thành viên để rà soát, gộp đủ **3 bài Blogs** dùng chung (`3-BlogsPosted`) và ghép nối đầy đủ các phần báo cáo **Workshop** của 4 thành viên (bao gồm Phần `5.4.1`–`5.4.6` của em) | 16/12/2026 | 18/12/2026 | [Workshop Phần 5.4](/vi/5-workshop/5.4-api-web/) <br> [Blogs đã đăng](/vi/3-blogsposted/) |
| Thứ 7 | - Rà soát lần cuối toàn bộ nội dung song ngữ, menu điều hướng, hình ảnh và liên kết trên website báo cáo <br> - Kiểm tra GitHub Actions deploy thành công và nộp báo cáo hoàn chỉnh vào **ngày 19/12/2026** | 19/12/2026 | 19/12/2026 | [Quy định báo cáo FCAJ](https://hcm-rules.awsfcaj.com/project/content) |

### Kết quả đạt được tuần 11

* Nghiệm thu thành công luồng dữ liệu thật End-to-End từ Ingestion → ETL Worker → `aqi_city` → `urban-aqi-query-lambda` (`14,18 ms`) → API Gateway → CloudFront HTTPS Web Dashboard và thiết lập an toàn Amazon QuickSight cho Thành viên 4.
* Hoàn thiện tài liệu song ngữ **Workshop Phần 5.4** (`5.4.1`–`5.4.6`), phối hợp cùng cả 4 thành viên gộp đủ 3 bài Blogs và ghép hoàn chỉnh báo cáo Workshop nhóm.
* Kiểm tra toàn diện website báo cáo trên GitHub Pages và hoàn thành nộp bài đúng hạn vào **tối ngày 19/12/2026**.
