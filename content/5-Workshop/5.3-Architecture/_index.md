---
title: "Architecture and data flow"
date: 2026-12-30
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### Architecture diagram

![Architecture diagram](/images/2-Proposal/architecture.png)

![The 12 steps on the diagram](/images/2-Proposal/architecture-steps.png)

### Data flow

- **Player flow (1-7):** the browser loads the game from CloudFront, signs in with Cognito and calls `POST /match`. When a match is ready, the browser opens a WSS connection through CloudFront to the right server.
- **Game server flow (8-9):** a new EC2 instance downloads the build, reads the server key and waits in the warm pool. When it is needed, it starts 3 server processes. Each process registers a slot, sends heartbeats and reports results.
- **Fleet Monitor flow (10-12):** every minute, a Lambda function marks dead slots, sets the number of instances and sends metrics to CloudWatch.

The [Proposal](../../2-proposal/) explains each step in detail.

### Data model

| Table | Partition key | What it stores | Status values |
| --- | --- | --- | --- |
| `mm-tickets` | `sub` | One ticket for each player in the queue | WAITING, MATCHED, CANCELLED |
| `mm-servers` | `serverId` (`<instance-id>:<port>`) | One item for each server slot | FREE, BUSY, DEAD |
| `mm-matches` | `matchId` | One item for each match and its result | ASSIGNED, ENDED, ABORTED |
| `mm-players` | `sub` | Wins and losses of each player | - |

### API

| Route | Who calls it | How it is protected | What it does |
| --- | --- | --- | --- |
| `POST /match` | Player | Cognito JWT | Join the queue and try to match |
| `GET /match` | Player, every 1.5 seconds | Cognito JWT | Get the status, and the server address when matched |
| `DELETE /match` | Player | Cognito JWT | Leave the queue |
| `POST /server/register` | Game server | `x-server-key` header | Add a slot as FREE |
| `POST /server/heartbeat` | Game server, every 10 seconds | `x-server-key` header | Say "I am alive" and get the assigned match |
| `POST /server/result` | Game server | `x-server-key` header | End the match and set the slot to FREE |
