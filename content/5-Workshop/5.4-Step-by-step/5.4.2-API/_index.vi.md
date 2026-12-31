---
title: "Lambda, Cognito và API Gateway"
date: 2026-12-30
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

### Bước 4. Hàm Lambda - để chạy logic ghép trận

Tạo hai hàm với cấu hình sau:

| Cấu hình | `mm-matchmaker` | `mm-server-api` |
| --- | --- | --- |
| Runtime | Node.js 26.x | Node.js 26.x |
| Architecture | arm64 | arm64 |
| Memory, timeout | 256 MB, 10 giây | 256 MB, 10 giây |
| Role | `mm-matchmaker-role` | `mm-server-api-role` |
| Biến môi trường | `TICKETS_TABLE=mm-tickets`, `SERVERS_TABLE=mm-servers`, `MATCHES_TABLE=mm-matches` | `SERVERS_TABLE=mm-servers`, `MATCHES_TABLE=mm-matches`, `PLAYERS_TABLE=mm-players`, `SERVER_KEY_PARAM=/mm/server-key` |

`mm-matchmaker` tìm những người chờ lâu nhất và một slot FREE. Sau đó hàm ghi tất cả trong **một transaction**:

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

Chỉ cần một điều kiện sai, DynamoDB huỷ cả 4 thao tác ghi. Vì vậy một slot không bao giờ nhận hai trận, kể cả khi nhiều người bấm nút cùng lúc.

`mm-server-api` kiểm tra header `x-server-key`, rồi xử lý register, heartbeat và result.

**Kiểm tra:** thêm một slot thử vào `mm-servers` với status FREE. Chạy test event này cho `player-1`, rồi chạy lại cho `player-2`. Lần đầu trả về WAITING, lần sau trả về MATCHED. Test xong thì xoá các item thử.

```json
{
  "version": "2.0",
  "requestContext": {
    "http": { "method": "POST", "path": "/match" },
    "authorizer": { "jwt": { "claims": { "sub": "player-1" } } }
  }
}
```

Sau bước 12, tài khoản có đủ 3 hàm:

![Các hàm Lambda](/images/5-Workshop/lambda-functions.png)

### Bước 5. Cognito - để người chơi đăng nhập

1. Tạo user pool với một **public app client** tên `mm-web-client`. Không tạo client secret, vì trang web không giữ bí mật được.
2. Trong app client, mở **Login pages** và bật Hosted UI:
   - OAuth grant type: **Authorization code grant**
   - Scopes: `openid`, `email`, `phone`
   - Callback URL và sign-out URL: `https://<cloudfront-domain>/index.html` (domain này có ở bước 9, lúc đó quay lại điền)
3. Tạo user thử trong CloudShell. Mật khẩu được gõ trong terminal và không lưu vào lịch sử lệnh.

```bash
POOL=<USER_POOL_ID>
aws cognito-idp admin-create-user --user-pool-id $POOL --username p1 --message-action SUPPRESS
read -rsp "Password: " PW; echo
aws cognito-idp admin-set-user-password --user-pool-id $POOL --username p1 --password "$PW" --permanent
unset PW
```

Trang web dùng luồng authorization code có PKCE, nên game không bao giờ thấy mật khẩu.

![App client và login pages của Cognito](/images/5-Workshop/cognito-login-pages.png)

### Bước 6. API Gateway - để kiểm tra token trước khi Lambda chạy

1. Tạo **HTTP API** tên `mm-api`.
2. Thêm route `GET`, `POST` và `DELETE /match` trỏ tới `mm-matchmaker`.
3. Thêm route `POST /server/register`, `/server/heartbeat` và `/server/result` trỏ tới `mm-server-api`.
4. Tạo **JWT authorizer** tên `mm-cognito-jwt`:
   - Identity source: `$request.header.Authorization`
   - Issuer: `https://cognito-idp.ap-southeast-1.amazonaws.com/<user-pool-id>`
   - Audience: app client ID
5. Chỉ gắn authorizer vào 3 route `/match`. Các route `/server/*` dùng server key.
6. CORS: cho phép origin `https://<cloudfront-domain>`, method GET, POST, DELETE và header `authorization`, `content-type`.
7. Throttling ở stage `$default`: rate 20, burst 40.

![JWT authorizer trên các route match](/images/5-Workshop/api-authorizer.png)

**Kiểm tra:** cả hai lệnh đều trả về `401`.

```bash
API=https://<api-id>.execute-api.ap-southeast-1.amazonaws.com
curl -s -o /dev/null -w "%{http_code}\n" -X POST "$API/match"             # no token -> 401
curl -s -o /dev/null -w "%{http_code}\n" -X POST "$API/server/heartbeat"  # no server key -> 401
```
