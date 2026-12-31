---
title: "Chuẩn bị"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### Tài khoản và quyền

- Một tài khoản AWS đã bật MFA cho root user.
- Một IAM user có quyền quản trị để làm việc hằng ngày trên console. Nhóm không tạo access key dài hạn. Mọi lệnh CLI trong workshop chạy bằng **AWS CloudShell**.
- Tài khoản mới có thể phải được AWS Support xác minh thì mới tạo được CloudFront distribution. Nhóm đã phải mở support case cho việc này.

### Region

Dùng **Asia Pacific (Singapore) `ap-southeast-1`** cho mọi tài nguyên. CloudFront và IAM là dịch vụ global.

### Công cụ

- Unity 6 có **Web Build Support** và **Linux Dedicated Server Build Support**.
- Hai bản build từ cùng một commit: client WebGL, và server Linux nén thành `Server.zip`.
- Trình duyệt web. Dùng thêm cửa sổ ẩn danh để thử hai người chơi cùng lúc.

Game dùng Netcode for GameObjects có bật WebSocket, vì trình duyệt không dùng được UDP. Bạn có thể thay game của nhóm bằng bất kỳ server nào nhận WebSocket trên một port.

### Kiểm soát chi phí trước khi bắt đầu

{{% notice warning %}}
Workshop này có tốn tiền. Một game server đang chạy tốn khoảng $0.032 mỗi giờ (EC2 và public IPv4). Khi bật lịch chạy của Fleet Monitor, luôn có ít nhất một máy chạy, khoảng $23-24 mỗi tháng. Làm xong nhớ theo trang [Dọn dẹp](../5.7-cleanup/).
{{% /notice %}}

1. Mở **AWS Budgets** và tạo cost budget theo tháng, có cảnh báo qua email. Nhớ mở email xác minh của AWS, vì cảnh báo chỉ gửi tới địa chỉ đã xác minh.
2. Mở **Billing** và xem số credit còn lại.

### Cách đặt tên

Mọi tài nguyên bắt đầu bằng `mm-` và có tag `Project`, `Owner`, để dễ tìm và dễ xoá. Tên bucket S3 không được trùng trên toàn thế giới, nên hãy thay `mm-web-baro` và `mm-builds-baro` bằng tên của bạn. Trong các policy, thay `ACCOUNT_ID` bằng ID tài khoản của bạn.
