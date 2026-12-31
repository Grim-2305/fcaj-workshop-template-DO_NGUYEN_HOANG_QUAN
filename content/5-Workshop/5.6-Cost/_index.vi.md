---
title: "Chi phí"
date: 2026-12-30
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### Ước tính

Nhóm dùng AWS Pricing Calculator ngày 29/12/2026, giá On-Demand ở Singapore. Bản ước tính đầy đủ: [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=e8323b3f4ac93638c1104daef9c6d70a0ceb31d1)

| | Demo | Game nhỏ | Game đông |
| --- | --- | --- | --- |
| Người chơi mỗi tháng | 20 | 1,000 | 3,000 |
| Số trận mỗi tháng | 10 | 47,450 | 156,950 |
| Số máy lúc cao điểm (4 giờ mỗi ngày) | 2 | 5 | 15 |
| Amazon EC2 (t3.small) | 22.48 | 32.12 | 64.25 |
| Amazon EBS (gp3) | 3.07 | 15.36 | 15.36 |
| Public IPv4 | 4.26 | 6.08 | 12.17 |
| Amazon API Gateway | 1.15 | 2.78 | 7.01 |
| AWS Lambda | 0.32 | 0.77 | 1.92 |
| Amazon DynamoDB | 1.02 | 2.40 | 5.94 |
| Amazon CloudFront | 0.04 | 5.84 | 18.11 |
| Amazon S3 | 0.01 | 0.01 | 0.01 |
| Amazon CloudWatch | 1.76 | 2.12 | 3.05 |
| **Tổng mỗi tháng (USD)** | **34.11** | **67.48** | **127.82** |

Bản ước tính giả định hệ thống chạy 24/7. Với một workshop ngắn, bạn chỉ trả tiền cho số giờ server chạy, khoảng $0.032 mỗi giờ cho mỗi máy, cộng một khoản nhỏ cho các dịch vụ khác.

### Chi phí thật

Ngày 31/12/2026, AWS Budgets báo tháng 12 đã dùng **$9.43**, dự báo cả tháng $10.28. Số này thấp hơn mức Demo trong bản ước tính, vì server không chạy 24/7 suốt cả tháng.

![AWS Budgets ngày 31/12/2026](/images/5-Workshop/budget.png)

### Cách nhóm giảm chi phí

| Lựa chọn | Tác dụng |
| --- | --- |
| 3 trận trên một máy | Tiết kiệm khoảng $34 mỗi tháng (Game nhỏ) và $128 mỗi tháng (Game đông) |
| Dự phòng 2 slot, không phải 2 máy | Tiết kiệm khoảng $23 mỗi tháng |
| Warm pool gồm các máy stopped | Mỗi máy dự phòng tốn khoảng $0.77 mỗi tháng |
| Không dùng NAT Gateway | Tiết kiệm khoảng $43 mỗi tháng và phí dữ liệu |
| Không dùng Load Balancer | Tiết kiệm khoảng $18-20 mỗi tháng |
| Lambda, HTTP API, DynamoDB on-demand | Gần như $0 khi không ai chơi |
| Chỉ giữ log 7 ngày | Chi phí lưu log không tăng dần |

Các số tiết kiệm là nhóm tự tính, không nằm trong bản ước tính của Pricing Calculator.
