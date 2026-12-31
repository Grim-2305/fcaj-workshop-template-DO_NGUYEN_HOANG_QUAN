---
title: "Testing and validation"
date: 2026-12-30
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

We tested each part alone first, then the full system on the live website.

### Test results

| Test | Expected result | Result |
| --- | --- | --- |
| Call the API without a token | 401 | Passed |
| 20 players and 3 servers at the same time (local test) | Each server gets only one match | Passed |
| A player closes the game while waiting (local test) | The player is not matched | Passed |
| Two players on the website | They join the same server through `wss` | Passed (04/12/2026) |
| Nobody plays | 1 instance stays ready | Passed (08/12/2026) |
| More matches start | The group adds instances | Passed (08/12/2026) |
| A server is terminated during a match | The match is ABORTED, players return to the lobby, the instance is replaced | Passed (08/12/2026) |
| Connect directly to the server IP | Timeout | Passed (11/12/2026) |
| Extra instance for more than 5 minutes | The group removes it after 325 seconds | Passed (11/12/2026) |
| 3 matches (6 players) on one instance | All matches run at the same time | Passed (19/12/2026) |

### Startup time with and without the warm pool

We measured this on 08/12/2026, when 4 players searched at the same time. At that time, one instance hosted only one match.

| | Without warm pool | With warm pool |
| --- | --- | --- |
| New server is ready after | About 2 minutes | About 17-22 seconds |
| Second pair of players | Waited 3 minutes and was cancelled | Joined a match after about 40 seconds |

### Logs

Each function writes one JSON line for each event, so it is easy to search. This CloudWatch Logs Insights query shows the scaling history of `mm-fleet-monitor`:

```
fields @timestamp, @message
| filter @message like /SCALE|DESIRED|DEAD|PROTECTION|FLEET_TICK/
| sort @timestamp desc
```

Useful events: `SCALE_OUT`, `SCALE_IN_PENDING`, `SCALE_IN`, `SERVER_DEAD`, `MATCH_ABORTED`, `PROTECTION_SET`.

### Metrics

The dashboard `mm-demo` shows free slots, busy slots, waiting players and the number of instances. We played 3 matches at the same time on 31/12/2026:

![Dashboard during the test](/images/5-Workshop/dashboard.png)

- **14:41:** `BusyServers` is 3 and `FreeServers` is 0. The Fleet Monitor needs (3 + 2) / 3, rounded up to 2 instances, so `DesiredServers` goes from 1 to 2 in the same check.
- **14:42:** the second instance is InService. There are 6 slots, and all of them are free because the matches are over.
- The extra instance is removed only after 5 minutes of extra capacity.

### Alerts

AWS Budgets checks the monthly cost and sends an email alert to a verified address. We do not use CloudWatch alarms for scaling, because the Fleet Monitor checks the servers and changes the capacity by itself every minute.
