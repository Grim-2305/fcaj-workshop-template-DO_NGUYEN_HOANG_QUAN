---
title: "Prerequisites"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

### Account and permissions

- An AWS account with MFA on the root user.
- An IAM user with administrator access for daily work in the console. We do not create long-term access keys. All CLI commands in this workshop run in **AWS CloudShell**.
- A new account may have to be verified by AWS Support before it can create a CloudFront distribution. We had to open a support case for this.

### Region

Use **Asia Pacific (Singapore) `ap-southeast-1`** for all resources. CloudFront and IAM are global services.

### Tools

- Unity 6 with **Web Build Support** and **Linux Dedicated Server Build Support**.
- Two builds from the same commit: a WebGL client, and a Linux server packed as `Server.zip`.
- A web browser. Use a private window to test two players at the same time.

The game uses Netcode for GameObjects with WebSocket turned on, because a web browser cannot use UDP. You can replace our game with any server that listens for WebSocket on a port.

### Cost control before you start

{{% notice warning %}}
This workshop is not free. One running game server costs about $0.032 per hour (EC2 and public IPv4). When the Fleet Monitor schedule is on, at least one server is always running, about $23-24 per month. Follow the [Clean-up](../5.7-cleanup/) page when you finish.
{{% /notice %}}

1. Open **AWS Budgets** and create a monthly cost budget with an email alert. Open the verification email from AWS, because the alert only goes to a verified address.
2. Open **Billing** and check the credits that you have left.

### Naming

All resources start with `mm-` and have the tags `Project` and `Owner`, so they are easy to find and delete. S3 bucket names are unique in the world, so replace `mm-web-baro` and `mm-builds-baro` with your own names. In the policies, replace `ACCOUNT_ID` with your account ID.
