---
title: "Tổng quan workshop"
date: 2026-12-30
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### Nhóm xây dựng gì

Một nhóm nhỏ muốn vận hành game nhiều người chơi theo thời gian thực mà không phải mua server hay trông server bằng tay. Hệ thống trong workshop này làm ba việc:

- **Ghép trận:** ghép hai người chơi và đưa họ vào một game server đang trống.
- **Tự co giãn:** thêm máy khi nhiều người chơi, bớt máy khi vắng người.
- **Xử lý lỗi:** tìm server đã chết, ngừng đưa người chơi vào đó và thay máy mới.

### Bạn sẽ học được gì

- Dùng transaction của DynamoDB để một slot không bao giờ nhận hai trận.
- Bảo vệ HTTP API bằng Cognito JWT authorizer.
- Dùng CloudFront Function để đưa kết nối WebSocket tới đúng máy EC2 và đúng port.
- Chuẩn bị sẵn máy EC2 trong warm pool, để server mới sẵn sàng sau khoảng 17-22 giây.
- Co giãn Auto Scaling group bằng một hàm Lambda chạy mỗi phút.

### Dịch vụ AWS

| Phần | Dịch vụ |
| --- | --- |
| Web và kết nối game | Amazon CloudFront, CloudFront Functions, Amazon S3 |
| Đăng nhập và API | Amazon Cognito, Amazon API Gateway (HTTP API) |
| Ghép trận và dữ liệu | AWS Lambda, Amazon DynamoDB |
| Game server | Amazon EC2, EC2 Auto Scaling, Amazon VPC |
| Co giãn và giám sát | Amazon EventBridge Scheduler, Amazon CloudWatch |
| Bảo mật và vận hành | AWS IAM, AWS Systems Manager, AWS Budgets |

### Một số từ dùng trong bài

- **Slot:** một process game server chạy trên một port. Một slot chạy một trận. Mỗi máy EC2 có 3 slot.
- **Heartbeat:** tin nhắn nhỏ mà mỗi slot gửi 10 giây một lần để báo rằng nó vẫn đang chạy.
- **Fleet Monitor:** hàm Lambda của nhóm, dùng để kiểm tra các slot và đặt số máy.
