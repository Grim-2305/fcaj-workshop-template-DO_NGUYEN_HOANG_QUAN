---
title: "Database and IAM roles"
date: 2026-12-30
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
---

### Step 1. DynamoDB tables - to store the queue, servers and matches

Open **DynamoDB > Create table**. Choose **Customize settings** and **On-demand** for all 4 tables. Names are case-sensitive.

| Table | Partition key | Global secondary index | TTL attribute |
| --- | --- | --- | --- |
| `mm-tickets` | `sub` (String) | `status-createdAt-index`: `status` (String), `createdAt` (Number) | `ttl` |
| `mm-servers` | `serverId` (String) | `status-index`: `status` (String) | `ttl` |
| `mm-matches` | `matchId` (String) | - | - |
| `mm-players` | `sub` (String) | - | - |

After the tables are Active, open `mm-tickets` and `mm-servers`, go to **Additional settings > Time to Live** and turn it on with the attribute `ttl`. DynamoDB then deletes old items for free.

**Check:** all 4 tables are Active and use On-demand mode.

![DynamoDB tables](/images/5-Workshop/dynamodb-tables.png)

### Step 2. IAM roles - to give each part only the permissions it needs

Create one role for each function and one role for the EC2 instances.

| Role | Used by | Permissions |
| --- | --- | --- |
| `mm-matchmaker-role` | Lambda `mm-matchmaker` | Read and write `mm-tickets`, `mm-servers`, `mm-matches`; write its own logs |
| `mm-server-api-role` | Lambda `mm-server-api` | GetItem, PutItem, UpdateItem on `mm-servers`, `mm-matches`, `mm-players`; read the server key; write logs |
| `mm-fleet-monitor-role` | Lambda `mm-fleet-monitor` | See [step 12](../5.4.6-fleet-monitor/) |
| `mm-gameserver-role` | EC2 | `AmazonSSMManagedInstanceCore` and the policy below |

After step 12 there are 5 roles. EventBridge Scheduler creates the last one, `mm-fleet-monitor-scheduler-role`, by itself.

![IAM roles of the project](/images/5-Workshop/iam-roles.png)

Policy of `mm-matchmaker-role`:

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

A transaction needs no extra permission, because AWS checks the Put and Update permissions inside it.

Policy `mm-gameserver-access` of `mm-gameserver-role`:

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
When you create a Lambda function, always choose your own role. In our first test, the default role had much more permission than the function needed.
{{% /notice %}}

### Step 3. Server key - to let only our game servers call the server API

Run this command in CloudShell. It creates a random key and does not show it on the screen.

```bash
aws ssm put-parameter --name /mm/server-key --type SecureString \
  --value "$(openssl rand -hex 32)" --region ap-southeast-1
```

**Check:** `/mm/server-key` is in **Systems Manager > Parameter Store** with the type SecureString. The value stays hidden.

![The server key in Parameter Store](/images/5-Workshop/parameter-store.png)
