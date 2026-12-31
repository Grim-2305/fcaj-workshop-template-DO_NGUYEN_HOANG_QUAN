---
title: "Bản đề xuất"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Hệ thống ghép trận và game server tự co giãn trên AWS

## 1. Vấn đề cần giải quyết

### 1.1 Tổng quan

Vài năm gần đây, công nghệ, game engine và công cụ phát triển ngày càng dễ tiếp cận, nên nhiều cá nhân và studio nhỏ có thể tự làm và phát hành game. Tuy nhiên, làm game online có thêm nhiều thách thức ngoài phần gameplay.

### 1.2 Các thách thức chính

- **P1. Chi phí đầu tư phần cứng cao:** Tân trang tủ server cũ và các thiết bị khác cho một game boxing online đơn giản có thể tốn từ $500 đến $1,000, không phù hợp với người làm game có kinh phí hẹp.
- **P2. Chi phí bảo trì:** Sau khi triển khai, việc vận hành và bảo trì server có thể tốn từ $100 đến $300 mỗi tháng, chưa tính chi phí khôi phục khi có sự cố.
- **P3. Cấu hình server phức tạp:** Để người chơi có trải nghiệm liền mạch, cần có các hệ thống ghép trận tự động, định tuyến, co giãn theo nhu cầu thực tế và đồng bộ người chơi.
- **P4. Rủi ro bảo mật:** Xác thực, phân quyền và bảo vệ dữ liệu cấu hình sai có thể làm lộ thông tin người chơi và khiến dịch vụ game bị tấn công.
- **P5. Khó phục hồi khi server hỏng:** Dịch vụ tự đặt server có thể gián đoạn vì sự cố như mất điện hoặc cháy. Nếu không có bản sao lưu và cơ chế phục hồi, dữ liệu có thể mất và game có thể ngừng hoạt động.

### 1.3 Mục tiêu

Nhóm muốn có một hệ thống mà nhóm nhỏ có thể vận hành với kinh phí thấp, ít việc thủ công, bảo mật tốt hơn và tự phục hồi khi server hỏng.

## 2. Giải pháp đề xuất

### 2.1 Tổng quan

Nhóm xây dựng hệ thống ghép trận và tự co giãn trên AWS cho một game chạy trên trình duyệt. Các dịch vụ serverless lo phần trang web, đăng nhập và ghép trận. Amazon EC2 chạy game server, số máy thay đổi theo số trận.

| Tiêu chí | Mô tả |
| --- | --- |
| Game | Boxing 2D, 1 đấu 1, chạy trên trình duyệt (Unity WebGL) |
| Đối tượng | Người chơi muốn vào trận nhanh, và các nhóm nhỏ cần game server |
| Region | Singapore (`ap-southeast-1`), 2 Availability Zone |
| Sức chứa | 3 trận mỗi máy, tối đa 4 máy: 12 trận (24 người chơi) cùng lúc |
| Chi phí ước tính | $34.11 mỗi tháng cho kịch bản Demo (mục 5) |

### 2.2 Cách giải quyết từng vấn đề

| Vấn đề | Giải pháp của nhóm | Dịch vụ AWS chính |
| --- | --- | --- |
| P1. Chi phí đầu tư phần cứng cao | Không phải mua phần cứng. Nhóm tạo server trên Amazon EC2 khi cần, và 3 trận dùng chung một máy. | EC2, EC2 Auto Scaling, Lambda |
| P2. Chi phí bảo trì | AWS lo việc sửa và thay phần cứng. Nhóm trả tiền theo số giờ server chạy, khoảng $34.11 mỗi tháng cho kịch bản Demo. AWS Budgets theo dõi chi phí tháng và gửi cảnh báo. | EC2, Lambda, DynamoDB on-demand, AWS Budgets |
| P3. Cấu hình server phức tạp | Lambda ghép người chơi, CloudFront Function định tuyến từng kết nối, và Fleet Monitor đặt số máy. Game server chạy trận đấu và đồng bộ hai người chơi. Mọi game server được tạo từ cùng một Launch Template và tự chạy 3 process server, nên không ai phải cài đặt bằng tay. | Lambda, CloudFront, EC2 Launch Template, EC2 Auto Scaling, EventBridge Scheduler, S3 |
| P4. Rủi ro bảo mật | Cognito quản lý mật khẩu, nên game không bao giờ thấy mật khẩu. Dữ liệu trong DynamoDB và S3 được mã hoá khi lưu trữ, server key là SecureString trong Parameter Store. Người chơi kết nối bằng HTTPS và WSS, game server chỉ nhận kết nối từ CloudFront. | Cognito, API Gateway, CloudFront, DynamoDB, S3, Parameter Store, IAM, Shield Standard |
| P5. Khó phục hồi khi server hỏng | DynamoDB giữ các bản sao dữ liệu ở 3 Availability Zone, và game server chạy được ở 2 Availability Zone. Mỗi game server gửi heartbeat 10 giây một lần. Slot im lặng quá 45 giây sẽ không nhận trận mới, và máy lỗi được thay. | DynamoDB, EC2 Auto Scaling, Lambda, EventBridge Scheduler, CloudWatch |

### 2.3 Chức năng chính

- **Ghép trận tự động:** Người chơi bấm một nút. Hàm Lambda ghép hai người và giữ một slot trống trong một transaction của database, nên một slot không bao giờ nhận hai trận.
- **Tự co giãn:** Fleet Monitor chạy mỗi phút, đếm số slot đang bận và đặt số máy. Hàm giữ 2 slot dự phòng và bớt máy dư sau 5 phút.
- **Khởi động nhanh:** Các máy đã chuẩn bị chờ sẵn trong warm pool. Server mới sẵn sàng sau khoảng 17-22 giây.
- **Một địa chỉ cho người chơi:** Người chơi luôn kết nối tới CloudFront. CloudFront Function đưa từng kết nối tới đúng máy và đúng port, nên nhóm không cần Load Balancer hay chứng chỉ riêng trên từng server.

Nhóm dùng các dịch vụ AWS cơ bản thay cho Amazon GameLift, vì muốn hiểu cách từng phần hoạt động và kiểm soát được chi phí.

### 2.4 Mục tiêu và kết quả

| Mục tiêu | Kết quả |
| --- | --- |
| Hai người chơi được ghép tự động và vào cùng một server | Chạy được trên web thật |
| Một slot không bao giờ nhận hai trận | Đạt trong bài test cục bộ với 20 người chơi và 3 server |
| Chạy 3 trận (6 người chơi) trên một máy | Đạt ngày 19/12/2026 |
| Tự thêm và bớt máy | Thêm máy ở lần kiểm tra kế tiếp (mỗi phút một lần). Bớt máy sau 325 giây trong bài test |
| Rút ngắn thời gian khởi động server mới | Khoảng 17-22 giây khi có warm pool, thay vì khoảng 2 phút với máy mới hoàn toàn |
| Phát hiện server lỗi và thay máy | Trận bị huỷ, người chơi quay về sảnh và máy được thay |

### 2.5 Phạm vi

- **Có làm:** đăng nhập, ghép trận, game server, tự co giãn, xử lý server lỗi, giám sát và kiểm soát chi phí.
- **Không làm:** gameplay phức tạp, đồ hoạ, thanh toán và chạy ở nhiều Region.

## 3. Luồng hoạt động từ đầu đến cuối

Số bước khớp với mũi tên 1-12 trên sơ đồ kiến trúc. Mỗi máy EC2 chạy 3 process server. Mỗi process là một slot và chạy một trận, nên một máy chạy được 3 trận (6 người chơi) cùng lúc.

![Sơ đồ kiến trúc](/images/2-Proposal/architecture.png)

![12 bước trên sơ đồ](/images/2-Proposal/architecture-steps.png)

### A. Luồng người chơi

1. Người chơi mở trang game qua HTTPS. Amazon CloudFront lấy bản build Unity WebGL từ bucket S3 private (`mm-web-baro`) bằng OAC.
2. Trang web chuyển người chơi sang Amazon Cognito Hosted UI để đăng nhập. Cognito trả về một authorization code, trang web dùng code này để đổi lấy JWT.
3. Người chơi bấm "Tìm trận", client gọi `POST /match` kèm JWT. API Gateway (`mm-api`) kiểm tra token bằng JWT authorizer.
4. API Gateway gọi Lambda `mm-matchmaker`. Hàm này lấy ID người chơi (`sub`) từ token, không lấy từ nội dung request.
5. `mm-matchmaker` lưu vé vào `mm-tickets`. Sau đó hàm tìm một người khác đang chờ và một slot FREE trong `mm-servers`.
6. Khi có đủ cả hai, một transaction DynamoDB cập nhật hai vé, chuyển slot sang BUSY và tạo trận trong `mm-matches`. Client gọi `GET /match` mỗi 1.5 giây và nhận host, port và match token.
7. Client kết nối tới `wss://<cloudfront>/ws/<host>/<port>`. CloudFront Function `mm-ws-router` đưa kết nối tới đúng máy EC2 và đúng port (7777-7779), server kiểm tra match token rồi mới cho người chơi vào trận.

Server xử lý logic của trận và quyết định người thắng. Trận kết thúc khi có KO hoặc hết 90 giây. Server gửi kết quả (bước 9) và người chơi quay về sảnh.

### B. Luồng game server

8. Máy EC2 mới tải bản build server từ `mm-builds-baro` qua S3 Gateway Endpoint và đọc server key từ Parameter Store. Sau đó Auto Scaling group tắt máy và giữ máy trong warm pool.
9. Khi cần thêm máy, máy được bật lên, chuyển sang InService và chạy 3 process server. Mỗi process gọi `mm-server-api` để đăng ký slot FREE, gửi heartbeat mỗi 10 giây và gửi kết quả sau mỗi trận.

### C. Luồng Fleet Monitor

10. EventBridge Scheduler gọi Lambda `mm-fleet-monitor` mỗi phút. Slot không có heartbeat quá 45 giây bị đánh dấu DEAD.
11. Hàm tính `desired = ceil((số slot BUSY + 2) / 3)` và đặt desired capacity cho `mm-asg`. Hàm thêm máy ngay, nhưng chỉ bớt máy sau 5 phút dư liên tục, và máy đang có trận được bảo vệ khỏi scale-in.
12. Hàm gửi metric (slot trống, slot bận, số người chờ, số máy cần) lên CloudWatch. Dashboard `mm-demo` hiển thị các metric này.

**Nếu server chết giữa trận:** Fleet Monitor đánh dấu các slot của máy là DEAD và chuyển trận sang ABORTED với lý do `SERVER_DEAD`. Người chơi quay về sảnh và có thể tìm trận lại, còn Auto Scaling group thay máy mới.

## 4. Vai trò của các dịch vụ AWS

Hệ thống chạy ở Region Singapore (`ap-southeast-1`). CloudFront, IAM, AWS Budgets và Shield Standard là dịch vụ global.

| Lớp | Dịch vụ AWS | Vai trò |
| --- | --- | --- |
| **Edge & Web** | Amazon CloudFront (`mm-web`) | Phát trang game qua HTTPS và chuyển kết nối game qua WSS, nên máy EC2 không cần chứng chỉ riêng. |
| | CloudFront Function (`mm-ws-router`) | Đọc `/ws/<host>/<port>` và đưa người chơi tới đúng process server. Dùng thay cho Load Balancer, vốn tốn tiền theo giờ. |
| | Amazon S3 (`mm-web-baro`) | Lưu bản build Unity WebGL. Bucket private, chỉ CloudFront đọc được (OAC). |
| | Amazon S3 (`mm-builds-baro`) | Lưu bản build server Linux (`Server.zip`) để EC2 tải về. Bucket private. |
| **Authentication** | Amazon Cognito (User Pool + Hosted UI, app client `mm-web-client`) | Cho người chơi đăng nhập theo luồng authorization code và cấp JWT. Game không xử lý mật khẩu. |
| **API** | Amazon API Gateway HTTP API (`mm-api`) | Nhận request `/match` từ người chơi và `/server/*` từ game server. Kiểm tra JWT ở `/match` và giới hạn số request. HTTP API rẻ hơn REST API. |
| **Matchmaking (control plane)** | AWS Lambda (`mm-matchmaker`) | Quản lý vé và tạo trận trong một transaction, nên một slot không bao giờ nhận hai trận. |
| | AWS Lambda (`mm-server-api`) | Xử lý register, heartbeat và result từ game server. Kiểm tra server key ở mỗi request. |
| | AWS Lambda (`mm-fleet-monitor`) | Tìm slot chết, huỷ trận của slot đó, đặt số máy EC2 và gửi metric. |
| **Data** | Amazon DynamoDB (`mm-tickets`) | Lưu hàng chờ ghép trận, mỗi người chơi một vé. Vé cũ được xoá bằng TTL. |
| | Amazon DynamoDB (`mm-servers`) | Lưu từng slot server (`<instance-id>:<port>`) và trạng thái: FREE, BUSY hoặc DEAD. |
| | Amazon DynamoDB (`mm-matches`) | Lưu từng trận: người chơi, slot, trạng thái, người thắng và lý do kết thúc. |
| | Amazon DynamoDB (`mm-players`) | Lưu số trận thắng và thua của từng người chơi. Cả 4 bảng dùng chế độ on-demand nên gần như $0 khi không có ai chơi. |
| **Game servers (compute)** | Amazon EC2 (t3.small) | Chạy 3 process Unity Dedicated Server ở port 7777-7779, nên 3 trận chia nhau chi phí của một máy. |
| | EC2 Launch Template (`mm-gameserver-lt`) | Định nghĩa AMI, loại máy, IAM role, security group và User Data cho mọi game server. |
| | Amazon EC2 Auto Scaling group (`mm-asg`) | Giữ đúng số máy do Fleet Monitor đặt (min 0, max 4) trên 2 AZ và thay máy bị lỗi. |
| | Warm pool của `mm-asg` | Giữ sẵn máy đã chuẩn bị ở trạng thái stopped. Server sẵn sàng sau khoảng 17-22 giây thay vì khoảng 2 phút, và máy stopped chỉ tốn tiền ổ EBS. |
| | Lifecycle hook (`mm-launch-hook`) | Bắt Auto Scaling group chờ tới khi máy báo đã sẵn sàng. Máy chuẩn bị lỗi sẽ bị loại bỏ. |
| **Networking** | Amazon VPC (`mm-vpc`) | Chứa game server trong 2 public subnet ở 2 AZ. Không có NAT Gateway nên tiết kiệm phí theo giờ. |
| | Internet Gateway (`mm-igw`) | Nối public subnet với internet, cho kết nối game từ CloudFront và các request tới `mm-api`. |
| | S3 Gateway Endpoint (`mm-s3-endpoint`) | Cho EC2 tải bản build server từ S3 mà không đi qua internet. Miễn phí. |
| | Security group (`mm-gameserver-sg`) + CloudFront managed prefix list | Chỉ cho TCP 7777-7779 từ CloudFront, nên không ai nối thẳng tới IP của server được. SSH đóng. |
| **Scaling & Monitoring** | Amazon EventBridge Scheduler (`mm-fleet-monitor-every-minute`) | Chạy Fleet Monitor mỗi phút. Nhóm không dùng alarm để scale vì công thức trong hàm dễ đọc và dễ kiểm thử hơn. |
| | Amazon CloudWatch | Lưu log Lambda trong 7 ngày, custom metric (namespace `Matchmaking`) và dashboard `mm-demo`. |
| **Security & Operations** | AWS IAM (user và role) | Cấp cho mỗi Lambda và cho máy EC2 một role riêng, chỉ có các quyền cần thiết. |
| | AWS Systems Manager Parameter Store (`/mm/server-key`) | Lưu khoá API của server dạng SecureString, nên khoá không nằm trong code hay bản build. |
| | AWS Systems Manager Session Manager | Mở shell vào máy EC2 mà không cần SSH key và không cần mở port 22. |
| | AWS Budgets | Gửi cảnh báo khi chi phí tháng gần tới giới hạn. |
| | AWS CloudShell | Chạy lệnh AWS CLI ngay trên console, ví dụ tạo user test. Không cần access key dài hạn. |
| | AWS Shield Standard | Bảo vệ CloudFront trước các kiểu tấn công DDoS phổ biến. Bật sẵn và miễn phí. |

Nhóm không dùng NAT Gateway, Load Balancer, ElastiCache và GameLift. Project nhỏ, các dịch vụ này sẽ làm tăng chi phí không cần thiết.

## 5. Chi phí

Nhóm ước tính bằng AWS Pricing Calculator ngày 29/12/2026, theo giá On-Demand ở Region Singapore. Nhóm không dùng Reserved Instances hay Savings Plans.

Link: [https://calculator.aws/#/estimate?id=e8323b3f4ac93638c1104daef9c6d70a0ceb31d1](https://calculator.aws/#/estimate?id=e8323b3f4ac93638c1104daef9c6d70a0ceb31d1)

### 5.1 Ba kịch bản

| | Demo | Game nhỏ | Game đông |
| --- | --- | --- | --- |
| Người chơi mỗi tháng | 20 | 1,000 | 3,000 |
| Số trận mỗi tháng | 10 | 47,450 | 156,950 |
| Số máy lúc cao điểm (4 giờ mỗi ngày) | 2 | 5 | 15 |
| Số máy ngoài cao điểm | 1 | 1 | 1 |
| Số máy tối đa của Auto Scaling group | 4 | 20 | 20 |

Hệ thống đang chạy dùng cấu hình Demo (tối đa 4 máy). Hai kịch bản còn lại cho thấy chi phí nếu game lớn hơn.

### 5.2 Chi phí mỗi tháng (USD)

| Dịch vụ AWS | Demo | Game nhỏ | Game đông |
| --- | --- | --- | --- |
| Amazon EC2 (t3.small) | 22.48 | 32.12 | 64.25 |
| Amazon EBS (gp3, 8 GB) | 3.07 | 15.36 | 15.36 |
| Public IPv4 | 4.26 | 6.08 | 12.17 |
| Amazon API Gateway | 1.15 | 2.78 | 7.01 |
| AWS Lambda | 0.32 | 0.77 | 1.92 |
| Amazon DynamoDB | 1.02 | 2.40 | 5.94 |
| Amazon CloudFront | 0.04 | 5.84 | 18.11 |
| Amazon S3 | 0.01 | 0.01 | 0.01 |
| Amazon CloudWatch | 1.76 | 2.12 | 3.05 |
| Cognito, EventBridge Scheduler, Parameter Store | 0.00 | 0.00 | 0.00 |
| **Tổng mỗi tháng** | **34.11** | **67.48** | **127.82** |
| **Tổng mỗi năm** | **409.32** | **809.76** | **1,533.84** |

EC2 và địa chỉ public IPv4 chiếm khoảng 78% chi phí của kịch bản Demo. Ở kịch bản Game nhỏ và Game đông, một trận tốn khoảng $0.0014 và $0.0008.

### 5.3 Tối ưu chi phí

- **3 trận trên một máy:** tiết kiệm khoảng $34 mỗi tháng (Game nhỏ) và $128 mỗi tháng (Game đông) so với một trận mỗi máy.
- **Dự phòng 2 slot thay vì 2 máy:** tiết kiệm khoảng $23 mỗi tháng.
- **Warm pool:** máy stopped chỉ tốn tiền ổ EBS, khoảng $0.77 mỗi tháng.
- **Không dùng NAT Gateway:** tiết kiệm khoảng $43 mỗi tháng và phí dữ liệu.
- **Không dùng Load Balancer:** CloudFront Function định tuyến người chơi, tiết kiệm khoảng $18-20 mỗi tháng.
- **Dịch vụ trả theo lượt dùng:** Lambda, API Gateway và DynamoDB on-demand gần như không tốn tiền khi không có ai chơi.
- **Kiểm soát:** AWS Budgets gửi cảnh báo, log chỉ giữ 7 ngày, và nhóm tắt Scheduler cùng các máy khi không cần.

Các số tiết kiệm là nhóm tự tính từ đơn giá ở trên, không nằm trong bản ước tính của Pricing Calculator.

## 6. Thông tin bổ sung

### 6.1 AWS Well-Architected Framework

| Trụ cột | Nhóm đã làm |
| --- | --- |
| Operational Excellence | Log Lambda dạng JSON, dashboard CloudWatch, runbook, tag tài nguyên, dùng Session Manager thay cho SSH. |
| Security | Đăng nhập bằng Cognito, JWT authorizer, mỗi hàm một role với quyền tối thiểu, bucket S3 private, server key trong Parameter Store, port game chỉ mở cho CloudFront. |
| Reliability | Game server ở 2 Availability Zone, dữ liệu DynamoDB ở 3 Availability Zone, heartbeat, tự thay máy lỗi, transaction trong database, bảo vệ máy đang có trận khỏi scale-in. |
| Performance Efficiency | Region Singapore gần Việt Nam, CloudFront phát bản web, warm pool giúp khởi động nhanh, 3 process server mỗi máy. |
| Cost Optimization | Tự co giãn, 3 trận mỗi máy, không dùng NAT Gateway hay Load Balancer, có AWS Budgets. |
| Sustainability | Ít máy chạy hơn, vì các trận dùng chung một máy và máy dư được tắt. |

### 6.2 Timeline

| Thời gian (2026) | Việc chính | Cột mốc |
| --- | --- | --- |
| 27/10 - 08/11 | Chọn đề tài, chia việc, thử Auto Scaling group lần đầu | Có kế hoạch project |
| 09/11 - 22/11 | Thiết kế data model, API contract và luồng ghép trận; làm bản thử đầu tiên | Matchmaker qua hết test cục bộ |
| 23/11 - 29/11 | Dựng DynamoDB, matchmaker, Cognito, API Gateway và VPC | Ghép trận chạy được qua API |
| 30/11 - 06/12 | Làm API cho server, nối Unity, dựng CloudFront, EC2 và Auto Scaling | Trận đầu tiên trên web (04/12) |
| 07/12 - 13/12 | Làm Fleet Monitor, warm pool, độ trễ scale-in, chỉ cho kết nối từ CloudFront | Tự co giãn và xử lý server lỗi chạy được |
| 14/12 - 20/12 | Chạy 3 process server trên mỗi máy | 3 trận trên một máy (19/12) |
| 21/12 - 27/12 | Cognito Hosted UI, màn hình tìm trận, sơ đồ kiến trúc | Hệ thống bản cuối |
| 28/12 - 31/12 | Ước tính chi phí, proposal, workshop và video demo | Nộp bài, sau đó dọn tài nguyên |

### 6.3 Rủi ro

| Rủi ro | Khả năng | Ảnh hưởng | Cách xử lý |
| --- | --- | --- | --- |
| Chi phí vượt số credit | Thấp | Cao | Cảnh báo AWS Budgets, tối đa 4 máy, có các bước dọn sau mỗi buổi |
| Một máy chết làm dừng tối đa 3 trận | Thấp | Trung bình | Trận bị huỷ, người chơi tìm trận lại được, máy được thay |
| Nhiều người vào cùng lúc | Trung bình | Trung bình | Có 2 slot dự phòng và warm pool. Người chơi có thể chờ slot tối đa 3 phút |
| Máy đã bị tắt vẫn hiện FREE khoảng 1 phút | Thấp | Trung bình | Hạn chế đã biết. Bước kiểm tra heartbeat sẽ đánh dấu DEAD. Hướng làm tiếp: server tự báo khi tắt |
| Người chơi gian lận hoặc tấn công server | Trung bình | Trung bình | Server quyết định kết quả, mỗi trận có token, chặn kết nối thẳng. Kiểm tra input kỹ hơn là hướng phát triển |
| Cả Region hỏng, hoặc dữ liệu bị xoá nhầm | Thấp | Cao | Hạn chế đã biết. Hệ thống chỉ chạy ở một Region. Bản build game nằm trong S3 có bật versioning, còn backup database là hướng phát triển |
| Kết nối từ CloudFront tới EC2 không mã hoá | Thấp | Trung bình | Chấp nhận trong phạm vi project. Đoạn từ người chơi tới CloudFront dùng WSS |

### 6.4 Hướng phát triển

- Tạo hạ tầng bằng CloudFormation để dựng lại được từ một template.
- Kiểm thử hệ thống bằng bot giả lập nhiều người chơi.
- Cho server tự báo khi tắt, và bảo vệ máy ngay khi vừa nhận trận.
- Bật point-in-time recovery cho DynamoDB để khôi phục được dữ liệu khi lỡ xoá hoặc ghi sai.
- Thử Spot Instances để giảm chi phí EC2.

### 6.5 Tài liệu tham khảo

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Giới thiệu Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [Warm pool của EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html)
- [JWT authorizer cho HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [CloudFront Functions, đổi origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/helper-functions-origin-modification.html)
