---
title: "Step-by-step lab guide"
date: 2026-12-30
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

Build the system in this order. Each part has a check at the end, so you can find a problem early.

1. [Database and IAM roles](5.4.1-database-iam/) - to store the queue, servers and matches
2. [Lambda, Cognito and API Gateway](5.4.2-api/) - to sign players in and match them
3. [VPC and security group](5.4.3-network/) - to give the game servers a safe network
4. [S3 and CloudFront](5.4.4-web/) - to deliver the game and route the game connection
5. [EC2 Auto Scaling and warm pool](5.4.5-game-server/) - to run the game servers
6. [Fleet Monitor and dashboard](5.4.6-fleet-monitor/) - to scale and watch the servers
