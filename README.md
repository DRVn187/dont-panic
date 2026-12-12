# Don't Panic

KQL queries from my blog, [dont-panic.run](https://dont-panic.run/). Each folder belongs to one post. The post explains the prerequisites, the parameters and how to read the results, so start there.

## How many AVD session hosts do you need at the same time?

Post: [How many AVD session hosts do you really need at the same time?](https://dont-panic.run/how-many-avd-session-hosts-do-you-really-need-at-the-same-time/)

Folder: [kql/avd-concurrency](kql/avd-concurrency)

| File | What it returns |
| --- | --- |
| [01-host-pool-inventory.kql](kql/avd-concurrency/01-host-pool-inventory.kql) | Host pools that log connections, with pool type, users and first record |
| [02-vm-size-and-region.kql](kql/avd-concurrency/02-vm-size-and-region.kql) | VM size and region per VM. Run this one in Azure Resource Graph Explorer |
| [03-concurrency-per-hour.kql](kql/avd-concurrency/03-concurrency-per-hour.kql) | Sessions, hosts in use and hosts needed, per group per hour |
| [outputs/summary-per-group.kql](kql/avd-concurrency/outputs/summary-per-group.kql) | Peak, P99, P95 and averages per group |
| [outputs/chart-daily-peak.kql](kql/avd-concurrency/outputs/chart-daily-peak.kql) | Chart of the daily peak |
| [outputs/chart-average-working-day.kql](kql/avd-concurrency/outputs/chart-average-working-day.kql) | Chart of an average working day |

The files in `outputs` do not run on their own. Paste one over the last two lines of `03-concurrency-per-hour.kql`.

## Baselining an AVD workload

Post: [Baselining an AVD workload for Nerdio autoscale and the Nerdio Modeler](https://dont-panic.run/baselining-an-avd-workload-for-nerdio-autoscale-and-the-nerdio-modeler/)

Folder: [kql/avd-baseline](kql/avd-baseline)

| File | What it returns |
| --- | --- |
| [01-users-and-attendance.kql](kql/avd-baseline/01-users-and-attendance.kql) | Users and average attendance per host pool |
| [02-working-day-per-hour.kql](kql/avd-baseline/02-working-day-per-hour.kql) | Concurrent sessions and logons per local hour |
| [03-users-outside-standard-hours.kql](kql/avd-baseline/03-users-outside-standard-hours.kql) | Users who work outside the standard hours |
| [04-cpu-memory-per-active-sessions.kql](kql/avd-baseline/04-cpu-memory-per-active-sessions.kql) | CPU and memory per number of active sessions |
| [05-user-input-delay.kql](kql/avd-baseline/05-user-input-delay.kql) | User input delay per local hour |
| [06-round-trip-time.kql](kql/avd-baseline/06-round-trip-time.kql) | Round-trip time and bandwidth per host pool |

## How many AVD users do you really have?

Post: [Named users lie: find your real AVD numbers with two KQL queries](https://dont-panic.run/avd-mau-peak-concurrent-users-kql/)

Folder: [kql/avd-user-counts](kql/avd-user-counts)

| File | What it returns |
| --- | --- |
| [01-active-users-30-and-90-days.kql](kql/avd-user-counts/01-active-users-30-and-90-days.kql) | Unique active users over the last 30 days (MAU) and the last 90 days |
| [02-active-users-per-30-day-window.kql](kql/avd-user-counts/02-active-users-per-30-day-window.kql) | MAU per 30-day window over the last 90 days |
| [03-peak-concurrent-users.kql](kql/avd-user-counts/03-peak-concurrent-users.kql) | Peak concurrent users over the last 30 and 90 days |
| [04-peak-concurrent-users-per-host-pool.kql](kql/avd-user-counts/04-peak-concurrent-users-per-host-pool.kql) | Peak concurrent users per host pool over the last 30 and 90 days, with the moment of the peak |

These queries look back 90 days, so set the retention of `WVDConnections` to 90 days or more. Times in these queries are UTC.

## Before you run them

- The Log Analytics queries read `WVDConnections`, and some also `WVDConnectionNetworkData` or `Perf`. Those tables only fill after you switch on the host pool diagnostic settings and the AVD Insights data collection rule.
- The time zone is set to `Europe/Amsterdam`. Change it at the top of the query if you are somewhere else.


## License

[MIT](LICENSE)

