---
title: "Demo và bài học"
date: 2026-12-30
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

### Video demo

{{< youtube 5icdm7IUJYM >}}

Link: [https://youtu.be/5icdm7IUJYM](https://youtu.be/5icdm7IUJYM). Video dài 2 phút 11 giây, không có tiếng. Account ID và địa chỉ server đã được che.

Màn hình có 4 cửa sổ. Hai cửa sổ phía trên là hai người chơi. Góc dưới bên trái là bảng `mm-servers`, góc dưới bên phải là dashboard `mm-demo`. Video cho thấy:

- Hai người chơi đăng nhập, tìm trận và đánh với nhau.
- Trong lúc đánh, một slot đổi từ FREE sang BUSY. Hết trận, slot trở về FREE.
- Dashboard hiện slot bận trễ hơn, vì Fleet Monitor chạy mỗi phút một lần.

### Demo trực tiếp

Game chạy tại [https://d2t9n26dud37kh.cloudfront.net](https://d2t9n26dud37kh.cloudfront.net). Người chơi mới có thể tự tạo tài khoản ở trang đăng nhập.

Các bước demo:

1. Mở trang và đăng nhập. Nếu chưa có tài khoản, bấm **Create an account**.

   ![Trang đăng ký](/images/5-Workshop/sign-up.png?width=400px)

2. Bấm **Find match**. Ở một cửa sổ ẩn danh khác, đăng nhập tài khoản thứ hai và làm tương tự.

   ![Màn hình chính của game](/images/5-Workshop/game-home.png)

   ![Đang tìm trận](/images/5-Workshop/game-finding.png)

3. Hai người được ghép và đánh trong cùng một trận.

   ![Trận bắt đầu](/images/5-Workshop/game-start.png)

   ![Trong trận](/images/5-Workshop/game-fight.png)

4. Trong lúc đánh, slot trong `mm-servers` là BUSY và dashboard `mm-demo` hiện một slot bận.
5. Hết trận, kết quả được lưu vào `mm-matches` và slot trở về FREE.

   ![Kết quả trận](/images/5-Workshop/game-result.png)

### Khó khăn và cách giải quyết

| Khó khăn | Cách giải quyết |
| --- | --- |
| Trình duyệt không dùng được UDP, và trang HTTPS không mở được kết nối `ws://` không mã hoá | Dùng WebSocket qua CloudFront, nên người chơi luôn dùng `wss://` |
| CloudFront chỉ có một địa chỉ, nhưng người chơi phải tới các server khác nhau | CloudFront Function đọc host và port trong đường dẫn rồi đổi origin |
| Khi 4 người tìm trận cùng lúc, cặp thứ hai chờ quá lâu và bị huỷ | Thêm warm pool và lifecycle hook, server sẵn sàng sau khoảng 17-22 giây |
| Dữ liệu từ index của DynamoDB có thể hơi cũ, nên server còn sống có thể bị đánh dấu DEAD | Đọc lại từng slot bằng consistent read trước khi đánh dấu |
| Máy bị thêm rồi bớt liên tục khi người chơi vào ra | Chỉ bớt máy sau 5 phút dư liên tục |
| `set -x` trong user data in server key ra file log | Bỏ `set -x` và đổi key mới |
| Gõ sai tên biến (`SLOT` thay vì `SLOTS`) làm hàm dùng giá trị mặc định là 1 | Kiểm tra giá trị trong log `DESIRED_CHANGED` sau mỗi lần sửa |
| Một server quên tắt đã chạy khoảng 29 giờ | Viết các bước dọn theo đúng thứ tự và làm theo sau mỗi buổi |

### Hướng phát triển

- Tạo hạ tầng bằng CloudFormation để dựng lại được từ một template.
- Kiểm thử hệ thống bằng bot giả lập nhiều người chơi.
- Cho server tự báo khi tắt, và bảo vệ máy ngay khi vừa nhận trận.
- Bật point-in-time recovery cho DynamoDB.
- Thử Spot Instances để giảm chi phí EC2.
