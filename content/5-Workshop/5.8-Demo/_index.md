---
title: "Demo and lessons learned"
date: 2026-12-30
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

### Demo video

{{< youtube 5icdm7IUJYM >}}

Link: [https://youtu.be/5icdm7IUJYM](https://youtu.be/5icdm7IUJYM). The video is 2 minutes 11 seconds long and has no sound. The account ID and the server addresses are hidden.

The screen has 4 windows. The two windows at the top are the two players. At the bottom left is the table `mm-servers`, and at the bottom right is the dashboard `mm-demo`. The video shows:

- Two players sign in, find a match and fight.
- During the match, one slot changes from FREE to BUSY. After the match, it is FREE again.
- The dashboard shows the busy slot later, because the Fleet Monitor runs once every minute.

### Live demo

The game runs at [https://d2t9n26dud37kh.cloudfront.net](https://d2t9n26dud37kh.cloudfront.net). A new player can create an account on the sign-in page.

Demo steps:

1. Open the page and sign in. If you do not have an account, click **Create an account**.

   ![Sign-up page](/images/5-Workshop/sign-up.png?width=400px)

2. Click **Find match**. In another private window, sign in with a second account and do the same.

   ![Home screen of the game](/images/5-Workshop/game-home.png)

   ![Finding a match](/images/5-Workshop/game-finding.png)

3. The two players are matched and fight in the same match.

   ![The match starts](/images/5-Workshop/game-start.png)

   ![During the match](/images/5-Workshop/game-fight.png)

4. During the match, the slot in `mm-servers` is BUSY and the dashboard `mm-demo` shows one busy slot.
5. After the match, the result is saved in `mm-matches` and the slot is FREE again.

   ![The match result](/images/5-Workshop/game-result.png)

### Difficulties and solutions

| Difficulty | Solution |
| --- | --- |
| A web browser cannot use UDP, and an HTTPS page cannot open an unencrypted `ws://` connection | Use WebSocket through CloudFront, so the player always uses `wss://` |
| CloudFront has one address, but the players must reach different servers | A CloudFront Function reads the host and port from the path and changes the origin |
| When 4 players searched at the same time, the second pair waited too long and was cancelled | Add a warm pool and a lifecycle hook, so a server is ready in about 17-22 seconds |
| Data from the DynamoDB index can be a little old, so a live server could be marked DEAD | Read each slot again with a consistent read before marking it |
| Servers were added and removed again and again when players came and left | Remove an instance only after 5 minutes of extra capacity |
| `set -x` in the user data printed the server key in a log file | Remove `set -x` and change the key |
| A wrong variable name (`SLOT` and not `SLOTS`) made the function use the default value 1 | Check the values in the `DESIRED_CHANGED` log after each change |
| A server that we forgot to stop ran for about 29 hours | Write the clean-up steps in the right order and follow them after each session |

### Future work

- Create the infrastructure with CloudFormation, so it can be rebuilt with one template.
- Test the system with bots that act like many players.
- Let a server report when it stops, and protect an instance as soon as it gets a match.
- Turn on point-in-time recovery for DynamoDB.
- Try Spot Instances to lower the EC2 cost.
