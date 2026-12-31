---
title: "Kiểm thử"
date: 2026-12-30
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

Nhóm kiểm thử từng phần trước, rồi kiểm thử cả hệ thống trên web thật.

### Kết quả kiểm thử

| Bài test | Kết quả mong đợi | Kết quả |
| --- | --- | --- |
| Gọi API không có token | 401 | Đạt |
| 20 người chơi và 3 server cùng lúc (test cục bộ) | Mỗi server chỉ nhận một trận | Đạt |
| Người chơi tắt game khi đang chờ (test cục bộ) | Người đó không bị ghép trận | Đạt |
| Hai người chơi trên web | Vào cùng một server qua `wss` | Đạt (04/12/2026) |
| Không ai chơi | Luôn có sẵn 1 máy | Đạt (08/12/2026) |
| Có thêm trận mới | Group tự thêm máy | Đạt (08/12/2026) |
| Tắt một server khi đang có trận | Trận chuyển sang ABORTED, người chơi về sảnh, máy được thay | Đạt (08/12/2026) |
| Kết nối thẳng tới IP của server | Timeout | Đạt (11/12/2026) |
| Dư máy hơn 5 phút | Group bớt máy sau 325 giây | Đạt (11/12/2026) |
| 3 trận (6 người chơi) trên một máy | Các trận chạy cùng lúc | Đạt (19/12/2026) |

### Thời gian khởi động khi có và không có warm pool

Nhóm đo ngày 08/12/2026, khi 4 người tìm trận cùng lúc. Lúc đó mỗi máy chỉ chạy một trận.

| | Không có warm pool | Có warm pool |
| --- | --- | --- |
| Server mới sẵn sàng sau | Khoảng 2 phút | Khoảng 17-22 giây |
| Cặp người chơi thứ hai | Chờ 3 phút rồi bị huỷ | Vào trận sau khoảng 40 giây |

### Log

Mỗi hàm ghi một dòng JSON cho mỗi sự kiện, nên rất dễ tìm. Câu truy vấn CloudWatch Logs Insights này cho thấy lịch sử co giãn của `mm-fleet-monitor`:

```
fields @timestamp, @message
| filter @message like /SCALE|DESIRED|DEAD|PROTECTION|FLEET_TICK/
| sort @timestamp desc
```

Các sự kiện hay dùng: `SCALE_OUT`, `SCALE_IN_PENDING`, `SCALE_IN`, `SERVER_DEAD`, `MATCH_ABORTED`, `PROTECTION_SET`.

### Metric

Dashboard `mm-demo` cho thấy số slot trống, slot bận, số người chờ và số máy. Nhóm chơi 3 trận cùng lúc ngày 31/12/2026:

![Dashboard trong lúc test](/images/5-Workshop/dashboard.png)

- **14:41:** `BusyServers` là 3, `FreeServers` là 0. Fleet Monitor cần (3 + 2) / 3, làm tròn lên thành 2 máy, nên `DesiredServers` tăng từ 1 lên 2 ngay trong lần kiểm tra đó.
- **14:42:** máy thứ 2 đã InService. Có 6 slot và tất cả đều trống vì các trận đã xong.
- Máy dư chỉ bị bớt sau 5 phút dư liên tục.

### Cảnh báo

AWS Budgets theo dõi chi phí tháng và gửi email cảnh báo tới địa chỉ đã xác minh. Nhóm không dùng CloudWatch alarm để co giãn, vì Fleet Monitor tự kiểm tra server và đổi số máy mỗi phút.
