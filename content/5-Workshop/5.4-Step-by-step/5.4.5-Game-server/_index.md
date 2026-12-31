---
title: "EC2 Auto Scaling and warm pool"
date: 2026-12-30
weight: 5
chapter: false
pre: " <b> 5.4.5. </b> "
---

{{% notice warning %}}
From this part, resources cost money. A running `t3.small` costs about $0.032 per hour with its public IPv4 address. A stopped instance in the warm pool costs about $0.77 per month for its EBS volume.
{{% /notice %}}

### Step 11. Launch template, Auto Scaling group and warm pool - to run the game servers

**A. Upload the server build - so each instance can download it**

Upload `Server.zip` to `mm-builds-baro`. The zip has a folder `Server/` with the file `BoxingServer.x86_64`.

**B. Launch template - to make every server the same**

Create the launch template `mm-gameserver-lt`:

| Setting | Value |
| --- | --- |
| AMI | Amazon Linux 2023 (x86_64) |
| Instance type | `t3.small`, credit option Standard |
| Key pair | None (we use Session Manager) |
| Security group | `mm-gameserver-sg` |
| IAM instance profile | `mm-gameserver-role` |
| Metadata | IMDSv2 required |
| User data | The script below |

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

The script starts 3 processes on ports 7777, 7778 and 7779. We measured one process: about 136 MB of RAM and 2-3% CPU. So 3 matches can share one small instance.

This is the version that the Auto Scaling group uses now:

![Launch template version 3](/images/5-Workshop/launch-template.png)

**C. Auto Scaling group - to replace failed instances**

Create `mm-asg` with the **Latest** version of the launch template, the 2 public subnets, and the sizes min **0**, desired **0**, max **4**. Do not add a scaling policy, because the Fleet Monitor sets the desired capacity.

**D. Lifecycle hook - to wait until the instance is prepared**

In **Instance management > Lifecycle hooks**, create `mm-launch-hook`: transition **Instance launch**, heartbeat timeout **600** seconds, default result **ABANDON**. If an instance cannot finish its setup, it is removed.

**E. Warm pool - to start new servers fast**

In **Instance management > Warm pool**, create a warm pool: instance state **Stopped**, minimum size **1**, and **Reuse on scale in** turned on.

{{% notice note %}}
Create the lifecycle hook and the IAM permission before the warm pool. If not, the first instance waits 10 minutes for the hook timeout.
{{% /notice %}}

**Check:** the instances in the warm pool become `Warmed:Stopped` after about 2 minutes. Then set the desired capacity to 1. After the instance is InService, `mm-servers` has 3 FREE slots, one for each port:

![Three free slots in mm-servers](/images/5-Workshop/mm-servers-items.png)

The Auto Scaling group has one InService instance, the lifecycle hook and 3 stopped instances in the warm pool:

![Auto Scaling group, lifecycle hook and warm pool](/images/5-Workshop/asg-warm-pool.png)

The EC2 console shows the same: one instance is running and 3 are stopped, in 2 Availability Zones.

![EC2 instances](/images/5-Workshop/ec2-instances.png)

The item `__fleet_state__` belongs to the Fleet Monitor (step 12). To look inside the server, open **Session Manager** and run:

```bash
systemctl status 'mm-server@*'
journalctl -u mm-server@7777 -n 20
```
