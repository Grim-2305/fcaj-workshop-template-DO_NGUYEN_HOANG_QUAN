---
title: "EC2 Auto Scaling và warm pool"
date: 2026-12-30
weight: 5
chapter: false
pre: " <b> 5.4.5. </b> "
---

{{% notice warning %}}
Từ phần này bắt đầu tốn tiền. Một máy `t3.small` đang chạy tốn khoảng $0.032 mỗi giờ, tính cả public IPv4. Một máy stopped trong warm pool tốn khoảng $0.77 mỗi tháng cho ổ EBS.
{{% /notice %}}

### Bước 11. Launch template, Auto Scaling group và warm pool - để chạy game server

**A. Upload bản build server - để mỗi máy tự tải về**

Upload `Server.zip` lên `mm-builds-baro`. File zip có thư mục `Server/` chứa file `BoxingServer.x86_64`.

**B. Launch template - để mọi server giống nhau**

Tạo launch template `mm-gameserver-lt`:

| Cấu hình | Giá trị |
| --- | --- |
| AMI | Amazon Linux 2023 (x86_64) |
| Instance type | `t3.small`, credit option Standard |
| Key pair | Không có (dùng Session Manager) |
| Security group | `mm-gameserver-sg` |
| IAM instance profile | `mm-gameserver-role` |
| Metadata | Bắt buộc IMDSv2 |
| User data | Script bên dưới |

```bash
#!/bin/bash
# Do not use "set -x": it would print the server key to the log
set -euo pipefail
exec > /var/log/mm-userdata.log 2>&1
REGION=ap-southeast-1
PORTS="7777 7778 7779"

# 1. Download the game server build
dnf install -y unzip
mkdir -p /opt/mm && cd /opt/mm
aws s3 cp s3://mm-builds-baro/Server.zip . --region $REGION --only-show-errors
unzip -oq Server.zip
chmod +x Server/BoxingServer.x86_64

# 2. Save the server key in a file that only root can read
KEY=$(aws ssm get-parameter --name /mm/server-key --with-decryption \
      --region $REGION --query Parameter.Value --output text)
( umask 077; printf 'MM_SERVER_KEY=%s\n' "$KEY" > /etc/mm-server.env )
unset KEY

# 3. start.sh runs on every boot, one time for each port
cat > /opt/mm/start.sh <<'EOS'
#!/bin/bash
PORT="${1:?port is required}"
T=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
md() { curl -sf -H "X-aws-ec2-metadata-token: $T" http://169.254.169.254/latest/meta-data/$1; }
ID=$(md instance-id)

# Is this instance going to the warm pool or to InService?
STATE=""
for i in $(seq 1 30); do
  STATE=$(md autoscaling/target-lifecycle-state || true)
  [ -n "$STATE" ] && break
  sleep 2
done

# Tell the Auto Scaling group that the instance is ready
done_hook() {
  aws autoscaling complete-lifecycle-action --region ap-southeast-1 \
    --auto-scaling-group-name mm-asg --lifecycle-hook-name mm-launch-hook \
    --instance-id "$ID" --lifecycle-action-result CONTINUE >/dev/null 2>&1 || true
}

# Warm pool: do not start the game server, wait until the instance is stopped
if [[ "$STATE" == Warmed:* ]]; then
  done_hook
  exec sleep infinity
fi

# InService: start the game server on this port
done_hook
exec /opt/mm/Server/BoxingServer.x86_64 -port "$PORT" -logFile "/opt/mm/server-$PORT.log" \
  -serverId "$ID:$PORT" -publicIp "$(md public-ipv4)" -publicHost "$(md public-hostname)"
EOS
chmod +x /opt/mm/start.sh
chown -R ec2-user:ec2-user /opt/mm

# 4. One systemd template for all ports: mm-server@7777, mm-server@7778, mm-server@7779
cat > /etc/systemd/system/mm-server@.service <<'EOS'
[Unit]
Description=FCAJ boxing game server (port %i)
After=network-online.target
Wants=network-online.target

[Service]
User=ec2-user
WorkingDirectory=/opt/mm/Server
EnvironmentFile=/etc/mm-server.env
ExecStart=/opt/mm/start.sh %i
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOS

systemctl daemon-reload
for P in $PORTS; do systemctl enable --now "mm-server@$P"; done
```

Script chạy 3 process ở port 7777, 7778 và 7779. Nhóm đã đo một process: khoảng 136 MB RAM và 2-3% CPU. Vì vậy 3 trận dùng chung được một máy nhỏ.

Đây là version mà Auto Scaling group đang dùng:

![Launch template version 3](/images/5-Workshop/launch-template.png)

**C. Auto Scaling group - để thay máy bị lỗi**

Tạo `mm-asg` với launch template bản **Latest**, 2 public subnet, và min **0**, desired **0**, max **4**. Không thêm scaling policy, vì Fleet Monitor tự đặt desired capacity.

**D. Lifecycle hook - để chờ máy chuẩn bị xong**

Trong **Instance management > Lifecycle hooks**, tạo `mm-launch-hook`: transition **Instance launch**, heartbeat timeout **600** giây, default result **ABANDON**. Máy nào không chuẩn bị xong sẽ bị loại bỏ.

**E. Warm pool - để server mới khởi động nhanh**

Trong **Instance management > Warm pool**, tạo warm pool: instance state **Stopped**, minimum size **1**, và bật **Reuse on scale in**.

{{% notice note %}}
Tạo lifecycle hook và quyền IAM trước khi tạo warm pool. Nếu không, máy đầu tiên phải chờ 10 phút cho tới khi hook hết giờ.
{{% /notice %}}

**Kiểm tra:** các máy trong warm pool chuyển sang `Warmed:Stopped` sau khoảng 2 phút. Sau đó đặt desired capacity là 1. Khi máy đã InService, `mm-servers` có 3 slot FREE, mỗi port một slot:

![Ba slot trống trong mm-servers](/images/5-Workshop/mm-servers-items.png)

Auto Scaling group có một máy InService, lifecycle hook và 3 máy stopped trong warm pool:

![Auto Scaling group, lifecycle hook và warm pool](/images/5-Workshop/asg-warm-pool.png)

Trang EC2 cũng cho thấy điều này: một máy đang chạy và 3 máy stopped, ở 2 Availability Zone.

![Các máy EC2](/images/5-Workshop/ec2-instances.png)

Item `__fleet_state__` là của Fleet Monitor (bước 12). Muốn xem bên trong server, mở **Session Manager** và chạy:

```bash
systemctl status 'mm-server@*'
journalctl -u mm-server@7777 -n 20
```
