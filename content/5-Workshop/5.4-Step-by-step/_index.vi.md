---
title: "Hướng dẫn từng bước"
date: 2026-12-30
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

Dựng hệ thống theo thứ tự này. Cuối mỗi phần có bước kiểm tra để phát hiện lỗi sớm.

1. [Database và IAM role](5.4.1-database-iam/) - để lưu hàng chờ, server và trận đấu
2. [Lambda, Cognito và API Gateway](5.4.2-api/) - để đăng nhập và ghép trận
3. [VPC và security group](5.4.3-network/) - để game server có mạng an toàn
4. [S3 và CloudFront](5.4.4-web/) - để phát game và định tuyến kết nối game
5. [EC2 Auto Scaling và warm pool](5.4.5-game-server/) - để chạy game server
6. [Fleet Monitor và dashboard](5.4.6-fleet-monitor/) - để co giãn và theo dõi server
