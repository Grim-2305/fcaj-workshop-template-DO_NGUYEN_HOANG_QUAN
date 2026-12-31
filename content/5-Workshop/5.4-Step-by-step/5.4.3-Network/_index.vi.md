---
title: "VPC và security group"
date: 2026-12-30
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

### Bước 7. VPC - để game server có mạng ở 2 Availability Zone

Mở **VPC > Create VPC > VPC and more**:

| Cấu hình | Giá trị |
| --- | --- |
| Tên | `mm-vpc` |
| IPv4 CIDR | `10.0.0.0/16` |
| Availability Zones | 2 |
| Public subnets | 2 |
| Private subnets | 0 |
| NAT gateways | None |
| VPC endpoints | S3 Gateway |
| DNS hostnames, DNS resolution | Enabled |

Sau đó bật **auto-assign public IPv4 address** cho cả hai subnet. Game server cần địa chỉ public vì CloudFront kết nối tới server.

Nhóm không dùng NAT Gateway, tiết kiệm khoảng $43 mỗi tháng. S3 Gateway Endpoint miễn phí, và bản build server không đi qua internet.

**Kiểm tra:** resource map có 2 public subnet, một route table, Internet Gateway và S3 endpoint.

![Resource map của VPC](/images/5-Workshop/vpc-resource-map.png)

### Bước 8. Security group - để chỉ nhận kết nối từ CloudFront

Tạo security group `mm-gameserver-sg` trong `mm-vpc` với một inbound rule:

| Type | Port range | Source |
| --- | --- | --- |
| Custom TCP | 7777-7779 | Prefix list `com.amazonaws.global.cloudfront.origin-facing` |

AWS quản lý prefix list này và tự cập nhật các dải IP của CloudFront. Không có rule cho port 22, vì nhóm dùng Session Manager thay cho SSH.

![Inbound rule của security group](/images/5-Workshop/security-group.png)

**Kiểm tra:** sau bước 11, chạy lệnh này từ máy cá nhân. Lệnh phải bị timeout, vì máy của bạn không phải CloudFront.

```bash
curl --max-time 5 http://<PUBLIC_IPV4>:7777/ws
```
