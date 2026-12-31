---
title: "Proposal"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Multiplayer Matchmaking & Auto-scaling Game Server on AWS

## 1. Problem Statement

### 1.1 Overview

In the past few years, as technology, game engines and development tools have become more accessible to the public, many individuals and small studios can create and publish their own games. However, online game development introduces additional challenges beyond gameplay development.

### 1.2 Main challenges

- **P1. High investment in physical hardware:** Refurbishing old server racks and other devices for a simple online boxing game may cost between $500 and $1,000, which is unsuitable for developers with tight budgets.
- **P2. Maintenance costs:** After deployment, server operation and maintenance may cost between $100 and $300 per month, excluding recovery costs when incidents occur.
- **P3. Complex server configuration:** A seamless online experience requires systems for automatic matchmaking, traffic routing, dynamic scaling based on real-time demand, and player synchronization.
- **P4. Security risks:** Incorrectly configured authentication, authorization and data protection can expose player information and game services to security threats.
- **P5. Lack of resilience when a server fails:** A self-hosted service can be disrupted by incidents such as power outages or fire. Without backups and recovery mechanisms, data may be lost and the game service may become unavailable.

### 1.3 Goal

We want a system that a small team can run with a low budget, little manual work, better security and automatic recovery when a server fails.

## 2. Proposed Solution

### 2.1 Overview

We build a matchmaking and auto-scaling system on AWS for a browser game. Serverless services handle the web page, sign-in and matchmaking. Amazon EC2 runs the game servers, and their number follows the number of matches.

| Item | Description |
| --- | --- |
| Game | 2D boxing, 1 against 1, runs in the web browser (Unity WebGL) |
| Who it helps | Players who want a quick match, and small teams that need game servers |
| Region | Singapore (`ap-southeast-1`), 2 Availability Zones |
| Capacity | 3 matches per instance, up to 4 instances: 12 matches (24 players) at the same time |
| Estimated cost | $34.11 per month for the Demo scenario (section 5) |

### 2.2 How we solve each problem

| Problem | Our solution | Main AWS services |
| --- | --- | --- |
| P1. High investment in physical hardware | There is no hardware to buy. We create the servers on Amazon EC2 when we need them, and 3 matches share one instance. | EC2, EC2 Auto Scaling, Lambda |
| P2. Maintenance costs | AWS repairs and replaces the hardware. We pay for the hours that the servers run, about $34.11 per month for the Demo scenario. AWS Budgets tracks the monthly cost and sends an alert. | EC2, Lambda, DynamoDB on-demand, AWS Budgets |
| P3. Complex server configuration | Lambda matches the players, a CloudFront Function routes each connection, and the Fleet Monitor sets the number of instances. The game server runs the match and keeps both players in sync. Every game server is created from one Launch Template and starts 3 server processes by itself, so nobody has to set it up by hand. | Lambda, CloudFront, EC2 Launch Template, EC2 Auto Scaling, EventBridge Scheduler, S3 |
| P4. Security risks | Cognito manages the passwords, so the game never sees them. Data is encrypted at rest in DynamoDB and S3, and the server key is a SecureString in Parameter Store. Players connect with HTTPS and WSS, and the game servers accept connections only from CloudFront. | Cognito, API Gateway, CloudFront, DynamoDB, S3, Parameter Store, IAM, Shield Standard |
| P5. Lack of resilience when a server fails | DynamoDB keeps copies of the data in 3 Availability Zones, and the game servers can run in 2 Availability Zones. Each game server sends a heartbeat every 10 seconds. A slot that is silent for more than 45 seconds gets no new match, and the failed instance is replaced. | DynamoDB, EC2 Auto Scaling, Lambda, EventBridge Scheduler, CloudWatch |

### 2.3 Main functions

- **Automatic matchmaking:** Players press one button. A Lambda function pairs two players and reserves a free slot in one database transaction, so one slot never gets two matches.
- **Automatic scaling:** The Fleet Monitor runs every minute, counts the busy slots and sets the number of instances. It keeps 2 spare slots and removes extra instances after 5 minutes.
- **Fast startup:** Prepared instances wait in a warm pool. A new server is ready in about 17-22 seconds.
- **One address for players:** Players always connect to CloudFront. A CloudFront Function sends each connection to the right instance and port, so we do not need a Load Balancer or a certificate on each server.

We build this with basic AWS services instead of Amazon GameLift, because we want to learn how each part works and control the cost.

### 2.4 Goals and results

| Goal | Result |
| --- | --- |
| Two players are matched automatically and join the same server | Works on the live website |
| One slot never gets two matches | Passed a local test with 20 players and 3 servers |
| Host 3 matches (6 players) on one instance | Passed on 19/12/2026 |
| Add and remove instances automatically | Scale-out at the next one-minute check. Scale-in after 325 seconds in our test |
| Shorter startup for new servers | About 17-22 seconds with the warm pool, instead of about 2 minutes for a new instance |
| Detect a failed server and replace it | The match is aborted, the players go back to the lobby and the instance is replaced |

### 2.5 Scope

- **In scope:** sign-in, matchmaking, game servers, automatic scaling, server failure handling, monitoring and cost control.
- **Out of scope:** complex gameplay, graphics, payments and running in more than one Region.

## 3. End-to-end Workflow

The step numbers match the arrows 1-12 on the architecture diagram. One EC2 instance runs 3 server processes. Each process is one slot and hosts one match, so one instance can host 3 matches (6 players) at the same time.

![Architecture diagram](/images/2-Proposal/architecture.png)

![The 12 steps on the diagram](/images/2-Proposal/architecture-steps.png)

### A. Player flow

1. The player opens the game page over HTTPS. Amazon CloudFront gets the Unity WebGL build from a private S3 bucket (`mm-web-baro`) using OAC.
2. The page redirects the player to the Amazon Cognito Hosted UI to sign in. Cognito sends back an authorization code, and the page exchanges it for a JWT.
3. The player clicks "Find match" and the client calls `POST /match` with the JWT. API Gateway (`mm-api`) checks the token with its JWT authorizer.
4. API Gateway calls the `mm-matchmaker` Lambda function. The function takes the player ID (`sub`) from the token, not from the request body.
5. `mm-matchmaker` saves a ticket in `mm-tickets`. Then it looks for another waiting player and a FREE slot in `mm-servers`.
6. When both are found, one DynamoDB transaction updates the two tickets, sets the slot to BUSY and creates the match in `mm-matches`. The client polls `GET /match` every 1.5 seconds and receives the host, port and match token.
7. The client connects to `wss://<cloudfront>/ws/<host>/<port>`. The CloudFront Function `mm-ws-router` sends the connection to the right EC2 instance and port (7777-7779), and the server checks the match token before the player joins.

The server runs the game logic and decides the winner. The match ends by KO or when the 90 seconds are over. The server reports the result (step 9) and the players go back to the lobby.

### B. Game server flow

8. A new EC2 instance downloads the server build from `mm-builds-baro` through the S3 Gateway Endpoint and reads the server key from Parameter Store. The Auto Scaling group then stops it and keeps it in the warm pool.
9. When more capacity is needed, the instance starts, becomes InService and runs 3 server processes. Each process calls `mm-server-api` to register its slot as FREE, send a heartbeat every 10 seconds and report the result after each match.

### C. Fleet Monitor flow

10. EventBridge Scheduler calls the `mm-fleet-monitor` Lambda function every minute. A slot with no heartbeat for more than 45 seconds is marked DEAD.
11. The function calculates `desired = ceil((BUSY slots + 2) / 3)` and sets the desired capacity of `mm-asg`. It adds instances right away, but removes them only after 5 minutes of extra capacity, and instances with a running match are protected from scale-in.
12. The function sends metrics (free slots, busy slots, waiting players, desired instances) to CloudWatch. The `mm-demo` dashboard shows them.

**If a server fails during a match:** the Fleet Monitor marks its slots DEAD and sets the match to ABORTED with the reason `SERVER_DEAD`. The players go back to the lobby and can search again, and the Auto Scaling group replaces the instance.

## 4. AWS Service Responsibilities

The workload runs in the Singapore Region (`ap-southeast-1`). CloudFront, IAM, AWS Budgets and Shield Standard are global services.

| Layer | AWS Service | Responsibility |
| --- | --- | --- |
| **Edge & Web** | Amazon CloudFront (`mm-web`) | Delivers the web game over HTTPS and carries the game connection over WSS, so the EC2 servers do not need their own certificate. |
| | CloudFront Function (`mm-ws-router`) | Reads `/ws/<host>/<port>` and routes the player to the right server process. It replaces a Load Balancer, which has an hourly cost. |
| | Amazon S3 (`mm-web-baro`) | Stores the Unity WebGL build. The bucket is private and only CloudFront can read it (OAC). |
| | Amazon S3 (`mm-builds-baro`) | Stores the Linux server build (`Server.zip`) that EC2 downloads. The bucket is private. |
| **Authentication** | Amazon Cognito (User Pool + Hosted UI, app client `mm-web-client`) | Signs players in with the authorization code flow and issues the JWT. The game never handles the password. |
| **API** | Amazon API Gateway HTTP API (`mm-api`) | Receives `/match` calls from players and `/server/*` calls from game servers. It checks the JWT on `/match` and limits the request rate. HTTP API is cheaper than REST API. |
| **Matchmaking (control plane)** | AWS Lambda (`mm-matchmaker`) | Manages tickets and creates matches in one transaction, so one slot never gets two matches. |
| | AWS Lambda (`mm-server-api`) | Handles register, heartbeat and result calls from the game servers. It checks the server key on every call. |
| | AWS Lambda (`mm-fleet-monitor`) | Finds dead slots, aborts their matches, sets the number of EC2 instances and sends metrics. |
| **Data** | Amazon DynamoDB (`mm-tickets`) | Stores the matchmaking queue, one ticket per player. Old tickets are deleted by TTL. |
| | Amazon DynamoDB (`mm-servers`) | Stores every server slot (`<instance-id>:<port>`) and its status: FREE, BUSY or DEAD. |
| | Amazon DynamoDB (`mm-matches`) | Stores each match: players, slot, status, winner and end reason. |
| | Amazon DynamoDB (`mm-players`) | Stores the wins and losses of each player. All 4 tables use on-demand mode, so they cost almost $0 when nobody plays. |
| **Game servers (compute)** | Amazon EC2 (t3.small) | Runs 3 Unity Dedicated Server processes on ports 7777-7779, so 3 matches share the cost of one instance. |
| | EC2 Launch Template (`mm-gameserver-lt`) | Defines the AMI, instance type, IAM role, security group and User Data for every game server. |
| | Amazon EC2 Auto Scaling group (`mm-asg`) | Keeps the number of instances set by the Fleet Monitor (min 0, max 4) across 2 AZs and replaces failed instances. |
| | Warm pool of `mm-asg` | Keeps prepared instances in the stopped state. A server is ready in about 17-22 seconds instead of about 2 minutes, and a stopped instance only pays for its EBS volume. |
| | Lifecycle hook (`mm-launch-hook`) | Makes the Auto Scaling group wait until the instance reports that it is ready. A failed instance is removed. |
| **Networking** | Amazon VPC (`mm-vpc`) | Hosts the game servers in 2 public subnets in 2 AZs. There is no NAT Gateway, which saves its hourly cost. |
| | Internet Gateway (`mm-igw`) | Connects the public subnets to the internet, for the game traffic from CloudFront and the calls to `mm-api`. |
| | S3 Gateway Endpoint (`mm-s3-endpoint`) | Lets EC2 download the server build from S3 without using the internet. It is free. |
| | Security group (`mm-gameserver-sg`) + CloudFront managed prefix list | Allows TCP 7777-7779 only from CloudFront, so nobody can connect directly to a server IP. SSH is closed. |
| **Scaling & Monitoring** | Amazon EventBridge Scheduler (`mm-fleet-monitor-every-minute`) | Starts the Fleet Monitor every minute. We do not use scaling alarms because the formula in the function is easier to read and test. |
| | Amazon CloudWatch | Stores the Lambda logs for 7 days, the custom metrics (namespace `Matchmaking`) and the `mm-demo` dashboard. |
| **Security & Operations** | AWS IAM (users and roles) | Gives each Lambda function and the EC2 instances their own role with only the permissions they need. |
| | AWS Systems Manager Parameter Store (`/mm/server-key`) | Stores the server API key as a SecureString, so the key is not in the code or in the build. |
| | AWS Systems Manager Session Manager | Opens a shell on an EC2 instance without SSH keys and without port 22. |
| | AWS Budgets | Sends an alert when the monthly cost is close to the limit. |
| | AWS CloudShell | Runs AWS CLI commands from the console, for example to create test users. No long-term access key is needed. |
| | AWS Shield Standard | Protects CloudFront from common DDoS attacks. It is on by default and free. |

We do not use NAT Gateway, Load Balancer, ElastiCache or GameLift. The project is small, and these services would add cost that we do not need.

## 5. Cost

We made the estimate with the AWS Pricing Calculator on 29/12/2026. It uses On-Demand prices in the Singapore Region. We do not use Reserved Instances or Savings Plans.

Link: [https://calculator.aws/#/estimate?id=e8323b3f4ac93638c1104daef9c6d70a0ceb31d1](https://calculator.aws/#/estimate?id=e8323b3f4ac93638c1104daef9c6d70a0ceb31d1)

### 5.1 Three scenarios

| | Demo | Small game | Busy game |
| --- | --- | --- | --- |
| Monthly active players | 20 | 1,000 | 3,000 |
| Matches per month | 10 | 47,450 | 156,950 |
| Instances at peak (4 hours a day) | 2 | 5 | 15 |
| Instances outside peak | 1 | 1 | 1 |
| Maximum size of the Auto Scaling group | 4 | 20 | 20 |

The live system uses the Demo settings (maximum 4 instances). The other two scenarios show the cost if the game grows.

### 5.2 Monthly cost (USD)

| AWS Service | Demo | Small game | Busy game |
| --- | --- | --- | --- |
| Amazon EC2 (t3.small) | 22.48 | 32.12 | 64.25 |
| Amazon EBS (gp3, 8 GB) | 3.07 | 15.36 | 15.36 |
| Public IPv4 | 4.26 | 6.08 | 12.17 |
| Amazon API Gateway | 1.15 | 2.78 | 7.01 |
| AWS Lambda | 0.32 | 0.77 | 1.92 |
| Amazon DynamoDB | 1.02 | 2.40 | 5.94 |
| Amazon CloudFront | 0.04 | 5.84 | 18.11 |
| Amazon S3 | 0.01 | 0.01 | 0.01 |
| Amazon CloudWatch | 1.76 | 2.12 | 3.05 |
| Cognito, EventBridge Scheduler, Parameter Store | 0.00 | 0.00 | 0.00 |
| **Total per month** | **34.11** | **67.48** | **127.82** |
| **Total per year** | **409.32** | **809.76** | **1,533.84** |

EC2 and public IPv4 addresses are about 78% of the Demo cost. In the Small and Busy scenarios, one match costs about $0.0014 and $0.0008.

### 5.3 Cost optimization

- **3 matches on one instance:** saves about $34 per month (Small) and $128 per month (Busy) compared with one match per instance.
- **A buffer of 2 slots instead of 2 spare instances:** saves about $23 per month.
- **Warm pool:** a stopped instance only pays for its EBS volume, about $0.77 per month.
- **No NAT Gateway:** saves about $43 per month plus the data fee.
- **No Load Balancer:** the CloudFront Function routes the players, which saves about $18-20 per month.
- **Pay-per-use services:** Lambda, API Gateway and DynamoDB on-demand cost almost nothing when nobody plays.
- **Control:** AWS Budgets sends alerts, logs are kept for only 7 days, and we stop the Scheduler and the instances when we do not need them.

The savings are our own calculations from the prices above, not a part of the Pricing Calculator estimate.

## 6. Additional Information

### 6.1 AWS Well-Architected Framework

| Pillar | What we do |
| --- | --- |
| Operational Excellence | Lambda logs in JSON, a CloudWatch dashboard, a runbook, resource tags, and Session Manager instead of SSH. |
| Security | Cognito sign-in, JWT authorizer, a separate least-privilege role for each function, private S3 buckets, the server key in Parameter Store, and game ports open only to CloudFront. |
| Reliability | Game servers in 2 Availability Zones, DynamoDB data in 3 Availability Zones, heartbeats, automatic replacement of failed instances, database transactions, and scale-in protection for instances with a running match. |
| Performance Efficiency | Singapore Region close to Vietnam, CloudFront for the web game, a warm pool for fast startup, and 3 server processes per instance. |
| Cost Optimization | Automatic scaling, 3 matches per instance, no NAT Gateway or Load Balancer, and AWS Budgets. |
| Sustainability | Fewer running instances, because matches share one instance and extra instances are stopped. |

### 6.2 Timeline

| Dates (2026) | Main work | Milestone |
| --- | --- | --- |
| 27/10 - 08/11 | Choose the topic, split the work, first test of an Auto Scaling group | Project plan ready |
| 09/11 - 22/11 | Design the data model, API contract and matchmaking flow; first prototype | Matchmaker passes all local tests |
| 23/11 - 29/11 | Build DynamoDB, the matchmaker, Cognito, API Gateway and the VPC | Matchmaking works through the API |
| 30/11 - 06/12 | Build the server API, connect Unity, set up CloudFront, EC2 and Auto Scaling | First match on the website (04/12) |
| 07/12 - 13/12 | Build the Fleet Monitor, warm pool, scale-in delay and CloudFront-only access | Automatic scaling and failure handling work |
| 14/12 - 20/12 | Run 3 server processes on each instance | 3 matches on one instance (19/12) |
| 21/12 - 27/12 | Cognito Hosted UI, matchmaking screen, architecture diagram | Final version of the system |
| 28/12 - 31/12 | Cost estimate, proposal, workshop and demo video | Submission, then clean-up |

### 6.3 Risks

| Risk | Likelihood | Impact | How we handle it |
| --- | --- | --- | --- |
| Cost goes over the credit | Low | High | AWS Budgets alerts, maximum 4 instances, clean-up steps after each session |
| One instance fails and stops up to 3 matches | Low | Medium | Matches are aborted, players can search again, and the instance is replaced |
| Many players join at the same time | Medium | Medium | 2 spare slots and the warm pool. Players can wait up to 3 minutes for a slot |
| A removed instance still looks FREE for about 1 minute | Low | Medium | Known limitation. The heartbeat check marks it DEAD. Next step: the server reports when it stops |
| Players try to cheat or attack the servers | Medium | Medium | The server decides the result, each match has a token, and direct connections are blocked. More input checks are future work |
| The whole Region fails, or data is deleted by mistake | Low | High | Known limitation. The system runs in one Region. The game builds are in S3 with versioning, and a database backup is future work |
| Traffic from CloudFront to EC2 is not encrypted | Low | Medium | Accepted for this project. The connection from the player to CloudFront uses WSS |

### 6.4 Future work

- Create the infrastructure with CloudFormation, so it can be rebuilt with one template.
- Test the system with bots that act like many players.
- Let a server report when it stops, and protect an instance as soon as it gets a match.
- Turn on point-in-time recovery for DynamoDB, so the data can be restored after a mistake.
- Try Spot Instances to lower the EC2 cost.

### 6.5 References

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [What is Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [Warm pools for EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-warm-pools.html)
- [JWT authorizers for HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [CloudFront Functions, changing the origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/helper-functions-origin-modification.html)
