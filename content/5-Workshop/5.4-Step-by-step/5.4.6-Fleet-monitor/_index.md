---
title: "Fleet Monitor and dashboard"
date: 2026-12-30
weight: 6
chapter: false
pre: " <b> 5.4.6. </b> "
---

### Step 12. Fleet Monitor - to scale the servers and find dead ones

**A. IAM policy - to limit what the function can change**

Create `mm-fleet-monitor-role` with `AWSLambdaBasicExecutionRole` and this policy. The function can change only our Auto Scaling group, and can write metrics only to our namespace.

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

**B. Lambda function - to calculate the number of instances**

Create `mm-fleet-monitor`: Node.js 26.x, arm64, 256 MB, timeout 30 seconds, not in a VPC. Main environment variables:

| Variable | Value | Meaning |
| --- | --- | --- |
| `ASG_NAME` | `mm-asg` | The group to scale |
| `SLOTS` | 3 | Slots on one instance |
| `BUFFER` | 2 | Free slots that we always keep |
| `DEAD_AFTER_SEC` | 45 | A slot with no heartbeat for this time is DEAD |
| `SCALE_IN_DELAY_SEC` | 300 | Wait time before removing an instance |
| `DEAD_TTL_SEC` | 3600 | Time before a DEAD item can be deleted by TTL |
| `TERMINATE_DEAD` | true | Replace an instance when all its slots are dead |

It also needs the table names `SERVERS_TABLE`, `TICKETS_TABLE` and `MATCHES_TABLE`. The main part of the code:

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

With this formula, 0-1 match needs 1 instance, 2-4 matches need 2, 5-7 matches need 3, and 8 or more matches need 4 (the maximum).

**C. EventBridge Scheduler - to run the function every minute**

Create the schedule `mm-fleet-monitor-every-minute`: rate **1 minute**, flexible time window **Off**, target `mm-fleet-monitor`, input `{}`, retry **0**. A retry is not useful, because the function runs again one minute later.

![The schedule is enabled](/images/5-Workshop/eventbridge-schedule.png)

**D. CloudWatch dashboard - to see the system during a demo**

Create the dashboard `mm-demo` with the metrics in the namespace `Matchmaking`: `FreeServers`, `BusyServers`, `WaitingPlayers`, `DesiredServers` and `InServiceInstances`. Use the statistic **Maximum** and the period **1 minute**. You can create the charts by hand, or open **Actions > View/edit source** and paste this code:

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

Set the log retention of the 3 functions to 7 days.

**Check:** the log of `mm-fleet-monitor` has one `FLEET_TICK` line every minute. When nobody plays, `wanted` is 1.

![One FLEET_TICK log line](/images/5-Workshop/fleet-monitor-log.png)
