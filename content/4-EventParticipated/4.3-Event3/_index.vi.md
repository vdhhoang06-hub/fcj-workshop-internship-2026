---
title: "Sự kiện 3"
date: 2026-10-31
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# First Cloud AI Journey: Community Day (FCAJ Community Day)

### 1. Thông tin sự kiện
* **Tên sự kiện:** First Cloud AI Journey: Community Day (FCAJ Community Day)
* **Thời gian:** Thứ Bảy, ngày 31/10/2026, từ 08:30 đến 12:30
* **Địa điểm:** Tòa nhà Bitexco Financial Tower, số 2 đường Hải Triều, Bến Nghé, Quận 1, TP. Hồ Chí Minh
* **Vai trò tham gia:** Người tham dự

### 2. Mục tiêu và vai trò tham gia
Em tham gia sự kiện với vai trò người tham dự, với mục tiêu học hỏi lộ trình tiếp cận điện toán đám mây AWS, tìm hiểu thực tế ứng dụng Agentic AI trong quy trình phát triển phần mềm doanh nghiệp, cũng như tiếp thu các bài học kinh nghiệm về kiến trúc Serverless, xử lý bất đồng bộ và văn hóa đóng góp mã nguồn mở. Thông qua các phiên chia sẻ từ chuyên gia doanh nghiệp và các anh chị cựu thực tập sinh, em mong muốn củng cố tư duy kỹ thuật, học hỏi cách tối ưu chi phí và định hình phương pháp tự học hiệu quả cho bản thân.

### 3. Nội dung chính tiếp thu

#### 3.1. Lộ trình học AWS cho người mới bắt đầu và tận dụng tài nguyên cho sinh viên
Phiên mở đầu do bạn **Trương Minh Tuấn** (sinh viên Đại học FPT, thực tập tại First Cloud AI Journey) chia sẻ về cách tiếp cận các dịch vụ AWS bài bản và tiết kiệm chi phí nhất cho sinh viên:
* **Ba nền tảng hỗ trợ học tập trọng tâm:** **AWS Study Group** (hệ thống bài lab thực hành từng bước có hướng dẫn tiếng Việt), **AWS Skill Builder** (kho lý thuyết, bài thi thử và lab thực hành) và **AWS Builder Center** (cộng đồng sinh viên, bài viết kỹ thuật và các cuộc thi Hackathon).
* **Chính sách ưu đãi dành cho sinh viên:** Hướng dẫn chi tiết cách xác thực tài khoản sinh viên (**Student Verification**) bằng thẻ sinh viên hoặc thời khóa biểu để nhận gói **AWS Skill Builder Subscription** trị giá $449/năm miễn phí, đồng thời hoàn thành chuỗi nhiệm vụ để tích lũy voucher thi chứng chỉ AWS trị giá $100.
* **Lưu ý khi làm lab thực hành:** Tận dụng gói $200 credit khi đăng ký tài khoản AWS mới và bắt buộc phải dọn dẹp (**clean up**) tài nguyên sau khi thực hành để tránh phát sinh chi phí ngoài tầm kiểm soát.

#### 3.2. Lessons Learned from Building Software Factory với Agentic AI
Phiên trình bày chuyên sâu của anh **Henry Đức Bùi** (Head of Engineering tại CloudThinker) về kinh nghiệm thực tế đưa Agentic AI vào chu trình phát triển phần mềm (SDLC) tại doanh nghiệp:
* **Đột phá về năng suất làm việc:** Nhờ ứng dụng AI Agent, một nhóm kỹ sư 5–6 người có thể tự động hóa và merge gần 3.000 Pull/Merge Requests trong vòng một tháng.
* **Chuyển đổi tư duy thảo luận (Discussion Mindset):** Không chỉ thảo luận giữa con người với nhau (*Human-only discussion*), mà cần đưa AI vào tham gia ngay từ đầu; con người giữ vai trò định hướng và đưa ra quyết định (*Make Decision*), còn AI đề xuất giải pháp và thực thi. Phong cách viết prompt nên theo hướng mở rộng (*Divergent*) thay vì gò bó (*Convergent*).
* **Mô hình Control Folder và kiểm thử tự động:** Quản lý nhiều repository qua một thư mục điều khiển duy nhất kèm file chỉ dẫn `agent.md`. Để tin tưởng cho AI tự động merge code, nhóm áp dụng kiểm thử đầu-cuối (**End-to-End Testing**), yêu cầu AI chụp ảnh so sánh Before/After giao diện hoặc tự quay video quy trình hoạt động.
* **Giải quyết nút thắt tài nguyên tính toán (Compute Bottleneck):** Khi chi phí token không còn là rào cản chính, giới hạn chuyển sang năng lực máy tính và hệ thống CI/CD. Nhóm tối ưu bằng cách caching kết quả kiểm thử và dùng server chuyên biệt xử lý lint, migration, giúp giảm hơn 70–80% thời gian chạy CI/CD.

#### 3.3. Hành trình 3 tháng thực tập và bài học triển khai Web Game Serverless
Phiên chia sẻ của chị **Phúc Khang** (cựu thực tập sinh tại FCAJ) về hành trình tự xây dựng tựa game thẻ bài quái thú thời gian thực trên nền tảng Serverless của AWS:
* **Kiến trúc Serverless ứng dụng:** Kết hợp **AWS Lambda**, **Amazon DynamoDB**, **Amazon SQS**, **Amazon EventBridge**, **API Gateway (WebSocket/HTTP)** và **Amazon Cognito** để xác thực người dùng.
* **Những sai lầm thực tế và cách khắc phục:**
  * **Sự cố Polling giữa Lambda và SQS:** Việc để Lambda liên tục gọi kiểm tra SQS theo chu kỳ ngắn khiến hệ thống phát sinh quá nhiều requests trong gói Free Tier; giải pháp là chuyển sang cơ chế WatchDog dùng **Amazon EventBridge** để bắt sự kiện timeout/AFK.
  * **Quản lý quyền IAM:** Tránh gộp tất cả chính sách vào một IAM Role duy nhất mà phải tuân thủ nguyên tắc đặc quyền tối thiểu (**Least Privilege**), cấp role độc lập cho từng hàm Lambda.
  * **Bảo mật biến môi trường:** Không lưu trực tiếp API key hay secret key vào biến môi trường của Lambda; thay vào đó sử dụng **AWS Systems Manager Parameter Store** hoặc **AWS Secrets Manager**.
  * **Quản lý hạ tầng bằng mã (IaC):** Chuyển từ thao tác thủ công trên AWS Console sang **AWS CDK** và **CloudFormation** để quản lý hạ tầng đồng nhất và tự động hóa.

#### 3.4. AWS Lambda Web Function / Adapter – Định hình lại kiến trúc Serverless Web
Phiên phân tích kỹ thuật của anh **Thịnh Nguyễn** (DevSecOps / Cloud Engineer tại Styl Solutions) về bước tiến của AWS Lambda:
* **Hạn chế của Lambda truyền thống:** Cơ chế concurrency 1:1 (mỗi request cần một microVM riêng), độ trễ khởi động (**Cold Start**), phụ thuộc vào API Gateway để phân giải sự kiện JSON và tính phí theo tổng thời gian chạy (*Wall-clock billing*) kể cả khi hàm đang chờ cơ sở dữ liệu phản hồi.
* **Giải pháp với Lambda Web Function / Adapter:**
  * Đóng gói toàn bộ ứng dụng web (ExpressJS, FastAPI...) thành Docker container (hỗ trợ đến 10GB) chạy trực tiếp trên Lambda mà không bắt buộc có API Gateway.
  * Hỗ trợ **Multi-concurrency**, cho phép một container instance xử lý đồng thời lên tới 128 requests, giảm thiểu tối đa Cold Start cho các request nối tiếp.
  * Tích hợp trực tiếp với **Amazon CloudFront** thông qua **Origin Access Control (OAC)**, tăng cường bảo mật cho backend.
  * Cơ chế tính phí mới chỉ tính trên thời gian CPU xử lý thực tế (*CPU processing time*), giúp tiết kiệm từ 40% đến 70% chi phí điện toán.
* **Đánh đổi (Trade-off):** Thời gian khởi tạo container ban đầu lâu hơn; do đó với các tác vụ nhỏ lẻ, đơn giản (như sinh S3 presigned URL), Lambda truyền thống vẫn là lựa chọn nhanh gọn hơn.

#### 3.5. Xây dựng hệ thống bất đồng bộ với Amazon SQS
Phiên trình bày của anh **Cẩm Đào** (FCAJ) về kỹ thuật tách rời dịch vụ (*Decoupling*) và xử lý bất đồng bộ:
* **Bài toán thực tế:** Khi tích hợp tác vụ AI mất nhiều thời gian (như gọi mô hình nền tảng qua **Amazon Bedrock**), xử lý đồng bộ sẽ khiến người dùng chờ lâu và dễ nghẽn kết nối. Sử dụng **Amazon SQS** làm hàng đợi trung gian giúp phản hồi trạng thái `Pending` ngay lập tức trong khi backend xử lý ngầm.
* **Phân biệt Standard Queue và FIFO Queue:** **Standard Queue** có thông lượng gần như không giới hạn nhưng không đảm bảo tuyệt đối thứ tự tin nhắn, trong khi **FIFO Queue** đảm bảo chính xác thứ tự gửi–nhận (*First-In-First-Out*) nhưng bị giới hạn thông lượng.
* **Các cơ chế quan trọng trong SQS:** Điều chỉnh **Visibility Timeout** kết hợp Heartbeat để tránh trùng lặp tác vụ (*Race condition*); bật **Long Polling** (chờ tối đa 20 giây) để giảm request rỗng; và sử dụng **Dead Letter Queue (DLQ)** để gom các tin nhắn lỗi sau nhiều lần thử lại thất bại, bảo vệ sự ổn định cho hệ thống.

#### 3.6. Bắt đầu và duy trì tính kiên trì khi đóng góp mã nguồn mở (Open Source Software)
Phiên chia sẻ truyền cảm hứng của anh **Hưng Trần** (Cloud Native Engineer tại NAB, Top 25 AWS CDK Contributor) về phương pháp đóng góp mã nguồn mở:
* **Ba giai đoạn đóng góp:** Từ con số 0 đến PR đầu tiên, giai đoạn thử nghiệm (1–20 PRs để tìm dự án phù hợp) và giai đoạn duy trì kỷ luật bền bỉ (trên 20 PRs).
* **Bí quyết cho người mới:** Lựa chọn các issue gắn nhãn `good first issue` hoặc tham gia các đợt tái cấu trúc lớn (*Big Refactor*) đã có quy chuẩn và template rõ ràng. Giữ các Pull Request nhỏ gọn, rõ ràng, giải quyết đúng một vấn đề để Maintainer dễ dàng review và phê duyệt.
* **Tư duy chủ động tạo việc làm (Be Proactive):** Theo dõi trang **AWS "What's New"** để chủ động cập nhật tính năng mới, bổ sung region mới cho các công cụ như AWS CDK hoặc Terraform Provider thay vì chờ đợi issue.
* **Thái độ kiên trì và coi cộng đồng như đồng nghiệp:** Đóng góp mã nguồn mở cần sự kiên nhẫn vì PR có thể mất nhiều tuần mới được phản hồi; giao tiếp cởi mở và kết nối tích cực với maintainer sẽ giúp hòa nhập tốt hơn.

### 4. Hình ảnh check-in chứng minh tham gia

![Ảnh check-in Sự kiện 3 - First Cloud AI Journey Community Day](/images/4-EventParticipated/event3-checkin.png)

### 5. Bài học rút ra và đóng góp cá nhân

#### 5.1. Bài học rút ra cho bản thân
* **Chủ động tận dụng tài nguyên học tập:** AWS và cộng đồng cung cấp nhiều chương trình hỗ trợ rất giá trị cho sinh viên (AWS Skill Builder Subscription, Cloud Quest, AWS Builder Center). Em cần chủ động hoàn tất xác thực quyền lợi để nâng cao kiến thức nền tảng và tích lũy chứng chỉ chuyên môn.
* **Thực hành gắn liền với quản trị chi phí và bảo mật:** Qua những bài học thực tế từ các anh chị thực tập sinh đi trước (lỗi SQS Polling phát sinh gần 1 triệu requests, lỗi gộp chung IAM Role), em nhận thức sâu sắc rằng làm chủ Cloud không chỉ là làm hệ thống chạy được mà còn phải tối ưu kiến trúc, tuân thủ nguyên tắc **Least Privilege** và kiểm soát tài nguyên cẩn thận.
* **Thích ứng với kỷ nguyên Agentic AI và rèn luyện tính kiên trì:** AI Agent đang thay đổi mạnh mẽ cách phát triển phần mềm. Thay vì lo ngại, em cần học cách kết hợp AI hiệu quả vào giải quyết bài toán, đồng thời rèn luyện tính kỷ luật và sẵn sàng đóng góp cho cộng đồng từ những việc nhỏ nhất.

#### 5.2. Đóng góp cá nhân
* **Tham gia nghiêm túc và ghi chép đầy đủ:** Em có mặt đúng giờ, lắng nghe trọn vẹn 6 phiên chia sẻ và ghi chép chi tiết các mô hình kiến trúc, thuật ngữ kỹ thuật cùng kinh nghiệm thực tế từ các anh chị diễn giả.
* **Chia sẻ và lan tỏa kiến thức:** Sau sự kiện, em tổng hợp lại ghi chú, hướng dẫn các bạn cùng lớp và nhóm đồ án cách thực hiện **Student Verification** trên AWS Builder Center để nhận tài khoản học tập miễn phí, đồng thời nhắc lại các lỗi thường gặp khi thực hành Lambda và SQS.
* **Kế hoạch hành động:** Em dự kiến vận dụng kiến thức về hạ tầng dạng mã (**AWS CDK**) và xử lý bất đồng bộ (**Amazon SQS / EventBridge**) vào các dự án sắp tới, đồng thời thử sức với các issue nhỏ (`good first issue`) trên kho mã nguồn mở.

### 6. Kết luận
Sự kiện **First Cloud AI Journey: Community Day** đã mang đến cho em bức tranh toàn diện và rất thực tế về hệ sinh thái AWS — từ những bài học đầu đời của thực tập sinh đến kiến trúc hệ thống quy mô doanh nghiệp. Đây không chỉ là dịp để em nâng cao kiến thức chuyên môn mà còn tiếp thêm động lực giúp em kiên định hơn trên con đường trở thành kỹ sư dữ liệu và điện toán đám mây chuyên nghiệp.
