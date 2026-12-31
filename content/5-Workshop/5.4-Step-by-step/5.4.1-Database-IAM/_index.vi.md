---
title: "Database và IAM role"
date: 2026-12-30
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

### Bước 1. Bảng DynamoDB - để lưu hàng chờ, server và trận đấu

Mở **DynamoDB > Create table**. Chọn **Customize settings** và **On-demand** cho cả 4 bảng. Tên phân biệt chữ hoa và chữ thường.

| Bảng | Partition key | Global secondary index | Attribute TTL |
| --- | --- | --- | --- |
| `mm-tickets` | `sub` (String) | `status-createdAt-index`: `status` (String), `createdAt` (Number) | `ttl` |
| `mm-servers` | `serverId` (String) | `status-index`: `status` (String) | `ttl` |
| `mm-matches` | `matchId` (String) | - | - |
| `mm-players` | `sub` (String) | - | - |

Khi các bảng đã Active, mở `mm-tickets` và `mm-servers`, vào **Additional settings > Time to Live** và bật với attribute `ttl`. DynamoDB sẽ tự xoá item cũ, không tốn tiền.

**Kiểm tra:** cả 4 bảng Active và dùng chế độ On-demand.

![Các bảng DynamoDB](/images/5-Workshop/dynamodb-tables.png)

### Bước 2. IAM role - để mỗi phần chỉ có đúng quyền cần dùng

Tạo mỗi hàm một role, và một role cho máy EC2.

| Role | Dùng cho | Quyền |
| --- | --- | --- |
| `mm-matchmaker-role` | Lambda `mm-matchmaker` | Đọc và ghi `mm-tickets`, `mm-servers`, `mm-matches`; ghi log của chính nó |
| `mm-server-api-role` | Lambda `mm-server-api` | GetItem, PutItem, UpdateItem trên `mm-servers`, `mm-matches`, `mm-players`; đọc server key; ghi log |
| `mm-fleet-monitor-role` | Lambda `mm-fleet-monitor` | Xem [bước 12](../5.4.6-fleet-monitor/) |
| `mm-gameserver-role` | EC2 | `AmazonSSMManagedInstanceCore` và policy bên dưới |

Sau bước 12 có đủ 5 role. Role cuối, `mm-fleet-monitor-scheduler-role`, do EventBridge Scheduler tự tạo.

![Các IAM role của project](/images/5-Workshop/iam-roles.png)

Policy của `mm-matchmaker-role`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "MatchmakerTables",
      "Effect": "Allow",
      "Action": ["dynamodb:GetItem", "dynamodb:PutItem", "dynamodb:UpdateItem", "dynamodb:Query"],
      "Resource": [
        "arn:aws:dynamodb:ap-southeast-1:ACCOUNT_ID:table/mm-tickets",
        "arn:aws:dynamodb:ap-southeast-1:ACCOUNT_ID:table/mm-tickets/index/*",
        "arn:aws:dynamodb:ap-southeast-1:ACCOUNT_ID:table/mm-servers",
        "arn:aws:dynamodb:ap-southeast-1:ACCOUNT_ID:table/mm-servers/index/*",
        "arn:aws:dynamodb:ap-southeast-1:ACCOUNT_ID:table/mm-matches"
      ]
    },
    {
      "Sid": "WriteOwnLogs",
      "Effect": "Allow",
      "Action": ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": [
        "arn:aws:logs:ap-southeast-1:ACCOUNT_ID:log-group:/aws/lambda/mm-matchmaker",
        "arn:aws:logs:ap-southeast-1:ACCOUNT_ID:log-group:/aws/lambda/mm-matchmaker:*"
      ]
    }
  ]
}
```

Transaction không cần thêm quyền riêng, vì AWS kiểm tra quyền Put và Update của từng thao tác bên trong.

Policy `mm-gameserver-access` của `mm-gameserver-role`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DownloadBuild",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::mm-builds-baro/*"
    },
    {
      "Sid": "ReadServerKey",
      "Effect": "Allow",
      "Action": "ssm:GetParameter",
      "Resource": "arn:aws:ssm:ap-southeast-1:ACCOUNT_ID:parameter/mm/server-key"
    },
    {
      "Sid": "ReportReady",
      "Effect": "Allow",
      "Action": "autoscaling:CompleteLifecycleAction",
      "Resource": "arn:aws:autoscaling:ap-southeast-1:ACCOUNT_ID:autoScalingGroup:*:autoScalingGroupName/mm-asg"
    }
  ]
}
```

{{% notice tip %}}
Khi tạo hàm Lambda, luôn tự chọn role của mình. Trong lần thử đầu tiên, role mặc định có nhiều quyền hơn hẳn mức hàm cần.
{{% /notice %}}

### Bước 3. Server key - để chỉ game server của nhóm gọi được API cho server

Chạy lệnh này trong CloudShell. Lệnh tạo một key ngẫu nhiên và không in key ra màn hình.

```bash
aws ssm put-parameter --name /mm/server-key --type SecureString \
  --value "$(openssl rand -hex 32)" --region ap-southeast-1
```

**Kiểm tra:** `/mm/server-key` có trong **Systems Manager > Parameter Store**, loại SecureString. Giá trị luôn được ẩn.

![Server key trong Parameter Store](/images/5-Workshop/parameter-store.png)
