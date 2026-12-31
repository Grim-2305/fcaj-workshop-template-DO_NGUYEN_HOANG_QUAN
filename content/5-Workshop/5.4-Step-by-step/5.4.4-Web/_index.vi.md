---
title: "S3 và CloudFront"
date: 2026-12-30
weight: 4
chapter: false
pre: " <b> 5.4.4. </b> "
---

### Bước 9. S3 và CloudFront - để phát game qua HTTPS

1. Tạo hai bucket S3. Giữ **Block Public Access** bật cho cả hai, và bật versioning.
   - `mm-web-baro`: bản build WebGL (`index.html`, `auth.js`, `Build/`, `TemplateData/`)
   - `mm-builds-baro`: bản build server `Server.zip`

   ![Hai bucket trong S3 console](/images/5-Workshop/s3-buckets.jpg)

2. Build client WebGL với Gzip và bật **Decompression Fallback**. Sau đó upload lên `mm-web-baro`.
3. Tạo CloudFront distribution `mm-web` với origin `mm-web-baro`. Dùng **Origin Access Control (OAC)** và chép bucket policy mà CloudFront đưa ra vào bucket. Đặt default root object là `index.html`, và viewer protocol policy là **Redirect HTTP to HTTPS**.

   ![Block Public Access đang bật cho bucket web](/images/5-Workshop/s3-block-public-access.png)

4. Quay lại bước 5 và 6. Thêm domain CloudFront vào callback URL của Cognito và vào cấu hình CORS của API.

**Kiểm tra:** `https://<cloudfront-domain>` mở trang đăng nhập Cognito, rồi vào game. Mở thẳng URL của object trong S3 thì bị Access Denied.

### Bước 10. CloudFront Function - để đưa từng người chơi tới đúng server và port

Trình duyệt đang ở trang HTTPS chỉ mở được kết nối mã hoá `wss://`. Nhóm không muốn mỗi máy EC2 có một chứng chỉ riêng, nên CloudFront lo phần mã hoá và một function chọn server.

1. Tạo CloudFront Function `mm-ws-router` (runtime `cloudfront-js-2.0`) với code này. Sau đó bấm **Publish**.

```javascript
import cf from 'cloudfront';

const HOST_RE = /^ec2-[0-9-]+\.ap-southeast-1\.compute\.amazonaws\.com$/;
const PORTS = { '7777': true, '7778': true, '7779': true };

function deny() {
  return { statusCode: 403, statusDescription: 'Forbidden' };
}

function handler(event) {
  const req = event.request;
  const parts = req.uri.split('/'); // ['', 'ws', host, port]
  if (parts.length < 3 || parts.length > 4 || parts[1] !== 'ws') return deny();

  const host = parts[2];
  const port = parts.length === 4 ? parts[3] : '7777';
  if (!HOST_RE.test(host) || !PORTS[port]) return deny();

  cf.updateRequestOrigin({
    domainName: host,
    customOriginConfig: {
      port: Number(port),
      protocol: 'http',
      sslProtocols: ['TLSv1.2'],
    },
  });
  req.uri = '/ws';
  return req;
}
```

2. Thêm origin thứ hai tên `mm-ws-placeholder`. Đây chỉ là origin tạm, vì function đổi origin cho từng request.
3. Thêm behavior `/ws*` với origin này. Tắt cache, đặt viewer protocol policy là **HTTPS only**, và gắn function vào **Viewer request**.

![Hai behavior của CloudFront](/images/5-Workshop/cloudfront-behaviors.png)

Function chỉ nhận tên máy EC2 trong Region của nhóm và port 7777-7779. Mọi request khác nhận 403.

![CloudFront Function đã được publish](/images/5-Workshop/cloudfront-function.png)

**Kiểm tra:** trên trình duyệt, mở **Developer tools > Network > WS** khi đang trong trận. Kết nối tới `wss://<cloudfront-domain>/ws/<host>/<port>` có status **101**.

{{% notice tip %}}
Sau khi upload bản build web mới, tạo invalidation cho `/*` và thử bằng cửa sổ ẩn danh. File cũ trong cache có thể làm game bị lỗi.
{{% /notice %}}
