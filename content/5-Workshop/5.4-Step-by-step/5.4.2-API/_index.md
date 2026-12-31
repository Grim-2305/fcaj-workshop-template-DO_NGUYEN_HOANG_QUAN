---
title: "Lambda, Cognito and API Gateway"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

### Step 4. Lambda functions - to run the matchmaking logic

Create two functions with these settings:

| Setting | `mm-matchmaker` | `mm-server-api` |
| --- | --- | --- |
| Runtime | Node.js 26.x | Node.js 26.x |
| Architecture | arm64 | arm64 |
| Memory, timeout | 256 MB, 10 seconds | 256 MB, 10 seconds |
| Role | `mm-matchmaker-role` | `mm-server-api-role` |
| Environment variables | `TICKETS_TABLE=mm-tickets`, `SERVERS_TABLE=mm-servers`, `MATCHES_TABLE=mm-matches` | `SERVERS_TABLE=mm-servers`, `MATCHES_TABLE=mm-matches`, `PLAYERS_TABLE=mm-players`, `SERVER_KEY_PARAM=/mm/server-key` |

`mm-matchmaker` finds the oldest waiting players and a FREE slot. Then it writes everything in **one transaction**:

```javascript
await db.send(new TransactWriteCommand({
  TransactItems: [
    ticketUpdate(sub),            // my ticket: WAITING -> MATCHED
    ticketUpdate(opponent.sub),   // the other ticket: WAITING -> MATCHED
    {
      Update: {
        TableName: SERVERS_TABLE,
        Key: { serverId: server.serverId },
        UpdateExpression: "SET #status = :busy, matchId = :mid",
        ConditionExpression: "#status = :free",   // fails if another match took this slot
        ExpressionAttributeNames: { "#status": "status" },
        ExpressionAttributeValues: { ":busy": "BUSY", ":free": "FREE", ":mid": matchId },
      },
    },
    {
      Put: {
        TableName: MATCHES_TABLE,
        Item: {
          matchId, serverId: server.serverId,
          players: [opponent.sub, sub],
          matchToken, status: "ASSIGNED", startedAt: Date.now(),
        },
        ConditionExpression: "attribute_not_exists(matchId)",
      },
    },
  ],
}));
```

If one condition is false, DynamoDB cancels all 4 writes. This is why one slot never gets two matches, even when many players press the button at the same time.

`mm-server-api` checks the `x-server-key` header, then handles register, heartbeat and result.

**Check:** add a test slot in `mm-servers` with the status FREE. Then run this test event for `player-1`, and again for `player-2`. The first call returns WAITING, the second call returns MATCHED. Delete the test items after the test.

```json
{
  "version": "2.0",
  "requestContext": {
    "http": { "method": "POST", "path": "/match" },
    "authorizer": { "jwt": { "claims": { "sub": "player-1" } } }
  }
}
```

After step 12, the account has 3 functions:

![Lambda functions](/images/5-Workshop/lambda-functions.png)

### Step 5. Cognito - to sign players in

1. Create a user pool with a **public app client** named `mm-web-client`. Do not create a client secret, because a web page cannot keep a secret.
2. In the app client, open **Login pages** and turn on the Hosted UI:
   - OAuth grant type: **Authorization code grant**
   - Scopes: `openid`, `email`, `phone`
   - Callback URL and sign-out URL: `https://<cloudfront-domain>/index.html` (you get this domain in step 9, so come back and fill it in)
3. Create test users in CloudShell. The password is typed in the terminal and is not saved in the command history.

```bash
POOL=<USER_POOL_ID>
aws cognito-idp admin-create-user --user-pool-id $POOL --username p1 --message-action SUPPRESS
read -rsp "Password: " PW; echo
aws cognito-idp admin-set-user-password --user-pool-id $POOL --username p1 --password "$PW" --permanent
unset PW
```

The web page uses the authorization code flow with PKCE, so the game never sees the password.

![Cognito app client and login pages](/images/5-Workshop/cognito-login-pages.png)

### Step 6. API Gateway - to check the token before Lambda runs

1. Create an **HTTP API** named `mm-api`.
2. Add the routes `GET`, `POST` and `DELETE /match` to `mm-matchmaker`.
3. Add the routes `POST /server/register`, `/server/heartbeat` and `/server/result` to `mm-server-api`.
4. Create a **JWT authorizer** named `mm-cognito-jwt`:
   - Identity source: `$request.header.Authorization`
   - Issuer: `https://cognito-idp.ap-southeast-1.amazonaws.com/<user-pool-id>`
   - Audience: the app client ID
5. Attach the authorizer to the 3 `/match` routes only. The `/server/*` routes use the server key.
6. CORS: allow the origin `https://<cloudfront-domain>`, the methods GET, POST, DELETE and the headers `authorization`, `content-type`.
7. Throttling on the `$default` stage: rate 20, burst 40.

![JWT authorizer on the match routes](/images/5-Workshop/api-authorizer.png)

**Check:** both commands return `401`.

```bash
API=https://<api-id>.execute-api.ap-southeast-1.amazonaws.com
curl -s -o /dev/null -w "%{http_code}\n" -X POST "$API/match"             # no token -> 401
curl -s -o /dev/null -w "%{http_code}\n" -X POST "$API/server/heartbeat"  # no server key -> 401
```
