---
title: "S3 and CloudFront"
date: 2026-12-30
weight: 4
chapter: false
pre: " <b> 5.4.4. </b> "
---

### Step 9. S3 and CloudFront - to deliver the web game over HTTPS

1. Create two S3 buckets. Keep **Block Public Access** on for both, and turn on versioning.
   - `mm-web-baro`: the WebGL build (`index.html`, `auth.js`, `Build/`, `TemplateData/`)
   - `mm-builds-baro`: the server build `Server.zip`

   ![The two buckets in the S3 console](/images/5-Workshop/s3-buckets.jpg)

2. Build the WebGL client with Gzip and turn on **Decompression Fallback**. Then upload it to `mm-web-baro`.
3. Create a CloudFront distribution named `mm-web` with the origin `mm-web-baro`. Use **Origin Access Control (OAC)** and copy the bucket policy that CloudFront gives you to the bucket. Set the default root object to `index.html`, and the viewer protocol policy to **Redirect HTTP to HTTPS**.

   ![Block Public Access is on for the web bucket](/images/5-Workshop/s3-block-public-access.png)

4. Go back to steps 5 and 6. Add the CloudFront domain to the Cognito callback URL and to the API CORS settings.

**Check:** `https://<cloudfront-domain>` opens the Cognito sign-in page and then the game. The S3 object URL returns Access Denied.

### Step 10. CloudFront Function - to send each player to the right server and port

A browser on an HTTPS page can only open an encrypted `wss://` connection. We do not want one certificate for each EC2 instance, so CloudFront handles the encryption and a function chooses the server.

1. Create the CloudFront Function `mm-ws-router` (runtime `cloudfront-js-2.0`) with this code. Then click **Publish**.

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

2. Add a second origin named `mm-ws-placeholder`. It is only a placeholder, because the function changes the origin for each request.
3. Add the behavior `/ws*` with this origin. Turn off caching, set the viewer protocol policy to **HTTPS only**, and attach the function to **Viewer request**.

![The two CloudFront behaviors](/images/5-Workshop/cloudfront-behaviors.png)

The function accepts only EC2 host names in our Region and ports 7777-7779. All other requests get 403.

![The CloudFront Function is published](/images/5-Workshop/cloudfront-function.png)

**Check:** in the browser, open **Developer tools > Network > WS** during a match. The connection to `wss://<cloudfront-domain>/ws/<host>/<port>` has the status **101**.

{{% notice tip %}}
After you upload a new web build, create an invalidation for `/*` and test in a private window. An old cached file can break the game.
{{% /notice %}}
