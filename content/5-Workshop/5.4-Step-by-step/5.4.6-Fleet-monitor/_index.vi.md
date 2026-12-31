---
title: "Fleet Monitor và dashboard"
date: 2026-12-30
weight: 6
chapter: false
pre: " <b> 5.4.6. </b> "
---

### Bước 12. Fleet Monitor - để co giãn số máy và tìm server chết

**A. IAM policy - để giới hạn những gì hàm được thay đổi**

Tạo `mm-fleet-monitor-role` với `AWSLambdaBasicExecutionRole` và policy này. Hàm chỉ thay đổi được Auto Scaling group của nhóm, và chỉ ghi metric được vào namespace của nhóm.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadAndMarkServers",
      "Effect": "Allow",
      "Action": ["dynamodb:Query", "dynamodb:GetItem", "dynamodb:UpdateItem"],
      "Resource": [
        "arn:aws:dynamodb:ap-southeast-1:ACCOUNT_ID:table/mm-servers",
        "arn:aws:dynamodb:ap-southeast-1:ACCOUNT_ID:table/mm-servers/index/status-index"
      ]
    },
    {
      "Sid": "CountWaitingPlayers",
      "Effect": "Allow",
      "Action": "dynamodb:Query",
      "Resource": "arn:aws:dynamodb:ap-southeast-1:ACCOUNT_ID:table/mm-tickets/index/status-createdAt-index"
    },
    {
      "Sid": "AbortMatches",
      "Effect": "Allow",
      "Action": "dynamodb:UpdateItem",
      "Resource": "arn:aws:dynamodb:ap-southeast-1:ACCOUNT_ID:table/mm-matches"
    },
    {
      "Sid": "ReadGroup",
      "Effect": "Allow",
      "Action": "autoscaling:DescribeAutoScalingGroups",
      "Resource": "*"
    },
    {
      "Sid": "ScaleGroup",
      "Effect": "Allow",
      "Action": [
        "autoscaling:SetDesiredCapacity",
        "autoscaling:SetInstanceProtection",
        "autoscaling:TerminateInstanceInAutoScalingGroup"
      ],
      "Resource": "arn:aws:autoscaling:ap-southeast-1:ACCOUNT_ID:autoScalingGroup:*:autoScalingGroupName/mm-asg"
    },
    {
      "Sid": "PutMetrics",
      "Effect": "Allow",
      "Action": "cloudwatch:PutMetricData",
      "Resource": "*",
      "Condition": { "StringEquals": { "cloudwatch:namespace": "Matchmaking" } }
    }
  ]
}
```

**B. Hàm Lambda - để tính số máy**

Tạo `mm-fleet-monitor`: Node.js 26.x, arm64, 256 MB, timeout 30 giây, không đặt trong VPC. Các biến môi trường chính:

| Biến | Giá trị | Ý nghĩa |
| --- | --- | --- |
| `ASG_NAME` | `mm-asg` | Group cần co giãn |
| `SLOTS` | 3 | Số slot trên một máy |
| `BUFFER` | 2 | Số slot trống luôn giữ sẵn |
| `DEAD_AFTER_SEC` | 45 | Slot không có heartbeat quá thời gian này là DEAD |
| `SCALE_IN_DELAY_SEC` | 300 | Thời gian chờ trước khi bớt máy |
| `DEAD_TTL_SEC` | 3600 | Thời gian trước khi TTL được xoá item DEAD |
| `TERMINATE_DEAD` | true | Thay máy khi mọi slot của máy đã chết |

Hàm cũng cần tên bảng ở `SERVERS_TABLE`, `TICKETS_TABLE` và `MATCHES_TABLE`. Phần chính của code:

```javascript
// Number of instances we need: keep BUFFER free slots, SLOTS slots per instance
const wanted = clamp(Math.ceil((busySlots + BUFFER) / SLOTS), group.MinSize, group.MaxSize);

// Add instances now, remove instances only after a delay
async function decideDesired(current, wanted, now) {
  if (wanted >= current) {
    if (wanted > current) log("SCALE_OUT", { from: current, to: wanted });
    await clearSurplus();
    return wanted;
  }
  const since = await getSurplusSince();
  if (since === null) {
    await setSurplusSince(now);
    log("SCALE_IN_PENDING", { current, wanted, delaySec: SCALE_IN_DELAY_MS / 1000 });
    return current;
  }
  const surplusSec = Math.round((now - since) / 1000);
  if (now - since < SCALE_IN_DELAY_MS) return current;
  await clearSurplus();
  log("SCALE_IN", { from: current, to: wanted, surplusSec });
  return wanted;
}
```

Với công thức này, 0-1 trận cần 1 máy, 2-4 trận cần 2 máy, 5-7 trận cần 3 máy, và từ 8 trận trở lên cần 4 máy (mức tối đa).

**C. EventBridge Scheduler - để chạy hàm mỗi phút**

Tạo schedule `mm-fleet-monitor-every-minute`: rate **1 minute**, flexible time window **Off**, target `mm-fleet-monitor`, input `{}`, retry **0**. Không cần retry, vì một phút sau hàm sẽ chạy lại.

![Schedule đang bật](/images/5-Workshop/eventbridge-schedule.png)

**D. CloudWatch dashboard - để nhìn hệ thống khi demo**

Tạo dashboard `mm-demo` với các metric trong namespace `Matchmaking`: `FreeServers`, `BusyServers`, `WaitingPlayers`, `DesiredServers` và `InServiceInstances`. Dùng statistic **Maximum** và period **1 minute**. Có thể tạo biểu đồ bằng tay, hoặc mở **Actions > View/edit source** rồi dán code này:

```json
{
  "widgets": [
    {
      "type": "metric", "x": 0, "y": 0, "width": 12, "height": 7,
      "properties": {
        "title": "Game server slots",
        "region": "ap-southeast-1",
        "view": "timeSeries", "stacked": false,
        "stat": "Maximum", "period": 60,
        "metrics": [
          ["Matchmaking", "FreeServers"],
          ["Matchmaking", "BusyServers"]
        ],
        "yAxis": { "left": { "min": 0 } }
      }
    },
    {
      "type": "metric", "x": 12, "y": 0, "width": 12, "height": 7,
      "properties": {
        "title": "Waiting players and instances",
        "region": "ap-southeast-1",
        "view": "timeSeries", "stacked": false,
        "stat": "Maximum", "period": 60,
        "metrics": [
          ["Matchmaking", "WaitingPlayers"],
          ["Matchmaking", "DesiredServers"],
          ["Matchmaking", "InServiceInstances"]
        ],
        "yAxis": { "left": { "min": 0 } }
      }
    }
  ]
}
```

Đặt log retention của 3 hàm là 7 ngày.

**Kiểm tra:** log của `mm-fleet-monitor` có một dòng `FLEET_TICK` mỗi phút. Khi không ai chơi, `wanted` là 1.

![Một dòng log FLEET_TICK](/images/5-Workshop/fleet-monitor-log.png)
