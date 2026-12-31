---
title: "Clean-up"
date: 2026-12-30
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

### After each session - to stop paying for servers

The order is important. If the schedule is still on, the Fleet Monitor starts a new instance after one minute.

1. **EventBridge Scheduler:** disable `mm-fleet-monitor-every-minute`.
2. **Auto Scaling group:** in **Instance management**, check that no instance is protected from scale-in. If there is one, remove the protection.
3. Set the desired capacity of `mm-asg` to **0**.
4. If you will not use the system for some days, delete the warm pool.
5. **EC2 > Instances:** check that no instance is running.
6. Check that there is no Elastic IP or NAT Gateway, also in other Regions.

### At the end - to delete everything

Delete the resources in this order:

1. EventBridge schedule
2. Warm pool, then the Auto Scaling group, then the launch template
3. CloudWatch dashboard
4. API Gateway, then the 3 Lambda functions
5. DynamoDB tables
6. Cognito user pool
7. CloudFront: disable the distribution, wait, then delete the distribution and the function
8. S3: empty both buckets with all versions, then delete them
9. Parameter `/mm/server-key`
10. S3 Gateway Endpoint, then the VPC and the security group
11. CloudWatch log groups
12. IAM roles
13. AWS Budgets, after the last bill is checked

**Check:** wait one day, then open **Billing** and make sure there is no new cost. The billing data can be about one day late, so do not use it to check if a server is still running.
