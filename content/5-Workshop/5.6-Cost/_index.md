---
title: "Cost"
date: 2026-12-30
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

### Estimate

We used the AWS Pricing Calculator on 29/12/2026 with On-Demand prices in Singapore. Full estimate: [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=e8323b3f4ac93638c1104daef9c6d70a0ceb31d1)

| | Demo | Small game | Busy game |
| --- | --- | --- | --- |
| Monthly active players | 20 | 1,000 | 3,000 |
| Matches per month | 10 | 47,450 | 156,950 |
| Instances at peak (4 hours a day) | 2 | 5 | 15 |
| Amazon EC2 (t3.small) | 22.48 | 32.12 | 64.25 |
| Amazon EBS (gp3) | 3.07 | 15.36 | 15.36 |
| Public IPv4 | 4.26 | 6.08 | 12.17 |
| Amazon API Gateway | 1.15 | 2.78 | 7.01 |
| AWS Lambda | 0.32 | 0.77 | 1.92 |
| Amazon DynamoDB | 1.02 | 2.40 | 5.94 |
| Amazon CloudFront | 0.04 | 5.84 | 18.11 |
| Amazon S3 | 0.01 | 0.01 | 0.01 |
| Amazon CloudWatch | 1.76 | 2.12 | 3.05 |
| **Total per month (USD)** | **34.11** | **67.48** | **127.82** |

The estimate assumes that the system runs 24/7. For a short workshop, you only pay for the hours that the servers run, about $0.032 per hour for each instance, plus small amounts for the other services.

### Real cost

On 31/12/2026, AWS Budgets showed **$9.43** for December, and a forecast of $10.28. This is lower than the Demo estimate, because our servers did not run 24/7 for the whole month.

![AWS Budgets on 31/12/2026](/images/5-Workshop/budget.png)

### How we lower the cost

| Choice | Effect |
| --- | --- |
| 3 matches on one instance | Saves about $34 per month (Small) and $128 per month (Busy) |
| Keep 2 spare slots, not 2 spare instances | Saves about $23 per month |
| Warm pool with stopped instances | A spare instance costs about $0.77 per month |
| No NAT Gateway | Saves about $43 per month plus the data fee |
| No Load Balancer | Saves about $18-20 per month |
| Lambda, HTTP API, DynamoDB on-demand | Almost $0 when nobody plays |
| Logs kept for 7 days | No growing storage cost |

The savings are our own calculations, not a part of the Pricing Calculator estimate.
