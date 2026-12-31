---
title: "Kiến trúc và luồng dữ liệu"
date: 2026-12-30
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### Sơ đồ kiến trúc

![Sơ đồ kiến trúc](/images/2-Proposal/architecture.png)

![12 bước trên sơ đồ](/images/2-Proposal/architecture-steps.png)

### Luồng dữ liệu

- **Luồng người chơi (1-7):** trình duyệt tải game từ CloudFront, đăng nhập bằng Cognito và gọi `POST /match`. Khi có trận, trình duyệt mở kết nối WSS qua CloudFront tới đúng server.
- **Luồng game server (8-9):** máy EC2 mới tải bản build, đọc server key rồi chờ trong warm pool. Khi cần, máy chạy 3 process server. Mỗi process đăng ký một slot, gửi heartbeat và gửi kết quả trận.
- **Luồng Fleet Monitor (10-12):** mỗi phút, một hàm Lambda đánh dấu slot chết, đặt số máy và gửi metric lên CloudWatch.

Trang [Bản đề xuất](../../2-proposal/) giải thích chi tiết từng bước.

### Data model

| Bảng | Partition key | Lưu gì | Các trạng thái |
| --- | --- | --- | --- |
| `mm-tickets` | `sub` | Mỗi người chơi trong hàng chờ có một vé | WAITING, MATCHED, CANCELLED |
| `mm-servers` | `serverId` (`<instance-id>:<port>`) | Mỗi slot server là một item | FREE, BUSY, DEAD |
| `mm-matches` | `matchId` | Mỗi trận là một item, kèm kết quả | ASSIGNED, ENDED, ABORTED |
| `mm-players` | `sub` | Số trận thắng và thua của từng người | - |

### API

| Route | Ai gọi | Bảo vệ bằng gì | Làm gì |
| --- | --- | --- | --- |
| `POST /match` | Người chơi | Cognito JWT | Vào hàng chờ và thử ghép trận |
| `GET /match` | Người chơi, mỗi 1.5 giây | Cognito JWT | Lấy trạng thái, và địa chỉ server khi đã ghép xong |
| `DELETE /match` | Người chơi | Cognito JWT | Rời hàng chờ |
| `POST /server/register` | Game server | Header `x-server-key` | Thêm một slot FREE |
| `POST /server/heartbeat` | Game server, mỗi 10 giây | Header `x-server-key` | Báo "tôi còn sống" và nhận trận được giao |
| `POST /server/result` | Game server | Header `x-server-key` | Kết thúc trận và chuyển slot về FREE |
