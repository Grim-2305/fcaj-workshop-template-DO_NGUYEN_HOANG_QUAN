---
title: "Dọn dẹp"
date: 2026-12-30
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### Sau mỗi buổi - để không tốn tiền server

Thứ tự rất quan trọng. Nếu lịch chạy vẫn còn bật, Fleet Monitor sẽ bật máy mới sau một phút.

1. **EventBridge Scheduler:** disable `mm-fleet-monitor-every-minute`.
2. **Auto Scaling group:** trong **Instance management**, kiểm tra không còn máy nào được bảo vệ khỏi scale-in. Nếu còn thì gỡ bảo vệ.
3. Đặt desired capacity của `mm-asg` về **0**.
4. Nếu không dùng trong vài ngày, xoá warm pool.
5. **EC2 > Instances:** kiểm tra không còn máy nào đang chạy.
6. Kiểm tra không có Elastic IP hay NAT Gateway, kể cả ở Region khác.

### Khi kết thúc - để xoá toàn bộ

Xoá tài nguyên theo thứ tự:

1. Schedule của EventBridge
2. Warm pool, rồi Auto Scaling group, rồi launch template
3. CloudWatch dashboard
4. API Gateway, rồi 3 hàm Lambda
5. Các bảng DynamoDB
6. Cognito user pool
7. CloudFront: disable distribution, chờ xong, rồi xoá distribution và function
8. S3: làm trống cả hai bucket, gồm mọi version, rồi xoá bucket
9. Parameter `/mm/server-key`
10. S3 Gateway Endpoint, rồi VPC và security group
11. Các log group của CloudWatch
12. Các IAM role
13. AWS Budgets, sau khi đã xem hoá đơn cuối cùng

**Kiểm tra:** chờ một ngày, rồi mở **Billing** để chắc chắn không có chi phí mới. Số liệu billing có thể trễ khoảng một ngày, nên đừng dùng nó để biết server còn chạy hay không.
