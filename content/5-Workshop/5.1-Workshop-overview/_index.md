---
title: "Workshop overview"
date: 2026-12-30
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### What we build

A small team wants to run a real-time multiplayer game without buying servers or watching them by hand. The system in this workshop does three jobs:

- **Matchmaking:** pair two players and give them a free game server.
- **Auto scaling:** add servers when more people play, and remove them when nobody plays.
- **Failure handling:** find a dead server, stop sending players to it and replace it.

### What you will learn

- Use a DynamoDB transaction to make sure that one server slot never gets two matches.
- Protect an HTTP API with a Cognito JWT authorizer.
- Use a CloudFront Function to send a WebSocket connection to the right EC2 instance and port.
- Prepare EC2 instances in a warm pool, so a new server is ready in about 17-22 seconds.
- Scale an Auto Scaling group with a Lambda function that runs every minute.

### AWS services

| Part | Services |
| --- | --- |
| Web and game connection | Amazon CloudFront, CloudFront Functions, Amazon S3 |
| Sign-in and API | Amazon Cognito, Amazon API Gateway (HTTP API) |
| Matchmaking and data | AWS Lambda, Amazon DynamoDB |
| Game servers | Amazon EC2, EC2 Auto Scaling, Amazon VPC |
| Scaling and monitoring | Amazon EventBridge Scheduler, Amazon CloudWatch |
| Security and operations | AWS IAM, AWS Systems Manager, AWS Budgets |

### Some words we use

- **Slot:** one game server process on one port. One slot hosts one match. Each EC2 instance has 3 slots.
- **Heartbeat:** a small message that each slot sends every 10 seconds to say that it is still running.
- **Fleet Monitor:** our Lambda function that checks the slots and sets the number of instances.
