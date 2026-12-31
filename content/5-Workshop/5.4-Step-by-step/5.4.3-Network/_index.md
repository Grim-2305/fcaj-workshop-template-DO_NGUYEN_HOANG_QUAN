---
title: "VPC and security group"
date: 2026-12-30
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
---

### Step 7. VPC - to give the game servers a network in 2 Availability Zones

Open **VPC > Create VPC > VPC and more**:

| Setting | Value |
| --- | --- |
| Name | `mm-vpc` |
| IPv4 CIDR | `10.0.0.0/16` |
| Availability Zones | 2 |
| Public subnets | 2 |
| Private subnets | 0 |
| NAT gateways | None |
| VPC endpoints | S3 Gateway |
| DNS hostnames, DNS resolution | Enabled |

Then turn on **auto-assign public IPv4 address** for both subnets. The game servers need a public address because CloudFront connects to them.

We do not use a NAT Gateway, which saves about $43 per month. The S3 Gateway Endpoint is free, and the server build does not go through the internet.

**Check:** the resource map shows 2 public subnets, one route table, the Internet Gateway and the S3 endpoint.

![VPC resource map](/images/5-Workshop/vpc-resource-map.png)

### Step 8. Security group - to accept connections only from CloudFront

Create the security group `mm-gameserver-sg` in `mm-vpc` with one inbound rule:

| Type | Port range | Source |
| --- | --- | --- |
| Custom TCP | 7777-7779 | Prefix list `com.amazonaws.global.cloudfront.origin-facing` |

AWS manages this prefix list and updates the CloudFront IP ranges in it. There is no rule for port 22, because we use Session Manager instead of SSH.

![Security group inbound rule](/images/5-Workshop/security-group.png)

**Check:** after step 11, run this command from your own computer. It must time out, because your computer is not CloudFront.

```bash
curl --max-time 5 http://<PUBLIC_IPV4>:7777/ws
```
