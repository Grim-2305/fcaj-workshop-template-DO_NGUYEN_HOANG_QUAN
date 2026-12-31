---
title: "Blog 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---
# CloudFront as the entry point for game servers: it stops Wi-Fi eavesdroppers, but not DoS yet

{{% notice note %}}
This is the English version of my post in the AWS Study Group. [Original post in Vietnamese](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2385702188861406/)
{{% /notice %}}

In our FCAJ project, my team makes a 1v1 boxing game that runs in the browser (Unity WebGL), with many EC2 game servers that scale automatically. Each match uses a WebSocket connection to a different server. This post is about how I put the game connection behind Amazon CloudFront, what it solves, what it does not solve, and what to do next.

### The problem

The game page uses `https`, so the browser only allows `wss://` (encrypted WebSocket). It blocks `ws://` with a mixed content error. But an ACM certificate cannot be attached directly to EC2, and each match is on a different server. If players connect directly to `ws://IP:7777`, the match data is not encrypted. Anyone on the same coffee shop Wi-Fi can read it and change it.

![Direct connection compared with CloudFront](/images/3-Blog/blog1-compare.png)

### My solution (already running)

1. The player connects to `wss://<cloudfront>/ws/<public DNS of the server>`.
2. The behavior `/ws*` runs a CloudFront Function at the viewer request. The function reads the server name in the path, changes the origin to `<server>:7777`, and sets the path back to `/ws`.
3. The function only accepts names like `ec2-...ap-southeast-1.compute.amazonaws.com`. Other paths get a 403. So nobody can use my distribution as a proxy to a strange server.

Result: two browsers signed in, were matched and played a full match over `wss`.

![Game connection through CloudFront](/images/3-Blog/blog1-flow.png)

### What it solves: a third person on the network

The part from the player to CloudFront is encrypted with TLS. A person on the same Wi-Fi can still see the CloudFront domain, but cannot read or change the data.

### What it does not solve

- The part from CloudFront to EC2 is `http`/`ws` inside the AWS network, without encryption. I accept this for the demo.
- It does not stop a player from cheating. The server has to check the input (server-authoritative). This is not about the connection.

### Risk: DoS through another CloudFront distribution

When I wrote this post, port 7777 on EC2 was open to `0.0.0.0/0`. An attacker did not need my distribution. They could:

- Connect directly to the EC2 IP and skip CloudFront.
- Create their own distribution, set my EC2 as the origin and send junk traffic. That distribution does not have my function, so my function cannot stop it.

CloudFront does not stop a flood by itself. AWS Shield Standard is included, but it mostly protects the network layers (3 and 4). It is not enough for the application layer, such as WebSocket.

### Next steps that I proposed

1. Open port 7777 only to the managed prefix list `com.amazonaws.global.cloudfront.origin-facing`. Direct connections from strangers are blocked.
2. This prefix list has the IPs of every CloudFront distribution, also the ones of other people. So a secret header is needed too: my function adds it to every request, and the game server closes connections with a missing or wrong header.
3. The server closes connections without a valid match token early, and limits the number of connections per IP.

![Proposed defense model](/images/3-Blog/blog1-defense.png)

In this model, the security group blocks direct connections. The header check on the game server blocks other distributions.

The header only works if the server can read it during the WebSocket handshake. I have not tested this on the Unity dedicated server.

{{% notice tip %}}
**Update after the post:** step 1 is done. Since 11/12/2026 the security group only accepts CloudFront, and a direct connection to the server IP times out. Since 18/12/2026 each instance runs 3 servers on ports 7777-7779, and the path is `/ws/<host>/<port>`. The secret header is still future work.
{{% /notice %}}

### What I learned

- `wss` through CloudFront solves eavesdropping on the network. It does not solve attacks.
- Hiding the server IP is not enough. The direct door must be closed (security group), and the source must be checked (secret header).
- I should write clearly what is done and what is only a proposal, so readers do not misunderstand.

### References

- [Change the origin with CloudFront Functions](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/helper-functions-origin-modification.html)
- [CloudFront managed prefix list](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/LocationsOfEdgeServers.html)
- [AWS Shield features](https://aws.amazon.com/shield/features/)