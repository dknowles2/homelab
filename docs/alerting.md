# Alerting

Alerts are emailed through Gmail. Delivery was confirmed with a test alert on
2026-12-18.

## Set the Gmail app password

The password must be an app password for the PVE sender account, not its normal
login password; Google rejects that with `534 Application-specific password
required`. Run this in zsh and paste it at the prompt. Input is hidden, and
anything that is not 16 lowercase letters is refused:

```bash
read -rs "pw?App password: "; pw=${pw//[[:space:]]/}; if [[ $pw =~ '^[a-z]{16}$' ]]; then printf %s "$pw" | ssh root@wernstrom "pct exec 108 -- tee /etc/prometheus/gmail-app-password >/dev/null" && echo " Saved"; else echo " Not an app password, nothing saved"; fi; unset pw
```

Alertmanager needs no restart. Failed sends show up in
`alertmanager_notification_requests_failed_total{integration="email"}` on
port 9093.

## Pipeline

```mermaid
flowchart LR
    vm[(VictoriaMetrics)] --> vmalert["vmalert<br/>32 rules, every 1 min"]
    vmalert --> am["Alertmanager<br/>group, inhibit, repeat"]
    am --> gmail["Gmail SMTP<br/>smtp.gmail.com:587"]
    am -- "Watchdog, every 5 min" --> hc["healthchecks.io<br/>emails if pings stop"]
    vmalert -. alert state .-> vm
    ups["ups-guard on wernstrom"] --> am
```

- Rules: `/etc/vmalert/rules/homelab.yml`. Alert state is written back to
  VictoriaMetrics, so pending `for:` timers survive a restart.
- Routing: `/etc/prometheus/alertmanager.yml`. Alerts are grouped by alert
  name and instance and repeat every 12 h; a resolved alert also sends a mail.
  The sender is the same Gmail account PVE uses. UpsOnBattery and
  UpsShuttingDown skip the 30 s grouping delay. HostUpdatesPending is a
  reminder, so it repeats every 3 days instead (Alertmanager keeps its sent
  log for 5 days, so longer repeats aren't reliable).

## Outside check (healthchecks.io)

Everything above runs inside the house, so it can't report its own death. The
always-firing Watchdog alert closes that gap: Alertmanager's `watchdog`
receiver posts it to a healthchecks.io check (`homelab-watchdog`, period
5 min, grace 10 min), and healthchecks.io emails if the pings stop for about
15 minutes. That covers a dead CT 108 or wernstrom, a lost internet
connection, and a broken mail path.

- The ping URL is a secret (anyone with it can fake pings). It is in
  `/etc/prometheus/healthchecks-watchdog-url` on CT 108, `root:prometheus`
  0640, read through `url_file`.
- The Watchdog route uses `group_interval: 1m` and `repeat_interval: 4m`.
  Alertmanager only checks for repeats on a group tick, so 5m and 5m gave a
  ping every 10 minutes.
- Check delivery with
  `alertmanager_notifications_total{integration="webhook"}` and its
  `_failed_total` on port 9093.

## Viewing and silencing alerts

Use Grafana. Debian's Alertmanager package has no web UI of its own.

- [Active alerts](https://grafana.knowles.xyz/alerting/groups?alertmanager=Alertmanager)
- [Silences](https://grafana.knowles.xyz/alerting/silences?alertmanager=Alertmanager)

If a page looks empty, check that the drop-down near the top says
**Alertmanager**, not **Grafana**. Grafana's own alerting is separate and not
used here.

"View in Grafana" in alert emails opens the active alerts page. Two files on
CT 108 set that link:

- `/etc/prometheus/alertmanager_templates/homelab.tmpl` sets the button name and
  page.
- `/etc/default/prometheus-alertmanager` sets the host with
  `--web.external-url`. `--web.route-prefix=/` keeps the local API paths
  unchanged.

## Rules

| Group | Alert | Fires when | Severity |
| --- | --- | --- | --- |
| pipeline | TargetDown | a scrape target is down for 5 min | critical |
| pipeline | ScrapePipelineDead | no wernstrom data for 10 min | critical |
| pipeline | TextfileCollectorStale | a textfile collector file is over 1 h old | warning |
| pipeline | CgroupCollectorFailing | pve-cgroup-metrics reports failure | warning |
| pipeline | OpnsensePfMetricsMissing | no pf metrics for 15 min | warning |
| host | SystemdUnitFailed | any unit failed for 5 min (covers tier-down, host backup, sanoid) | warning |
| host | HostMemoryPressure | memory PSI above 10% for 15 min | warning |
| host | GuestOomKill | an OOM kill inside a guest | warning |
| host | GuestSwapFail | a guest hit its swap limit (the cgroup `max` event) | warning |
| host | FilesystemAlmostFull | a filesystem over 85% for 30 min | warning |
| host | FilesystemFillingUp | projected full within 14 days and over 50% used | warning |
| host | HostUpdatesPending | wernstrom not fully up to date at any point in 14 days | warning |
| storage | ZpoolNotOnline | a pool leaves ONLINE | critical |
| storage | DiskSmartUnhealthy | SMART overall health fails | critical |
| storage | DiskBadSectors | any reallocated, pending or uncorrectable sector | warning |
| storage | DiskCrcErrors | new UDMA CRC errors (cable or port) | warning |
| storage | DiskTooHot | HDD over 55 °C or NVMe over 70 °C for 15 min | warning |
| storage | NvmeCriticalWarning | NVMe critical warning or new media errors | critical |
| storage | NvmeWearHigh | NVMe endurance used over 80% | warning |
| backups | SnapshotsStale | no new source snapshot for 2 h | warning |
| backups | ReplicaStale | a replica is over 3 h behind | warning |
| backups | VzdumpStale | no vzdump archive for 8 days | warning |
| backups | HostConfigBackupStale | host backup over 30 h old | warning |
| backups | OffsiteBackupStale | no successful off-site backup for 36 h | warning |
| backups | BackupMetricsMissing | backup exporter silent for 30 min | warning |
| frigate | CoralInferenceSlow | inference over 50 ms for 10 min | critical |
| frigate | CameraDown | a camera at 0 fps, unless it has been dark all week | warning |
| ups | UpsReplaceBattery | the UPS asks for a new battery for 5 min | critical |
| ups | UpsLowBattery | battery still low after 15 min | warning |
| ups | UpsNotResponding | UPS status unreadable for 10 min | warning |
| ups | UpsGuardStopped | ups-guard stopped or in dry-run mode | critical |
| meta | Watchdog | always firing; heartbeat to healthchecks.io | none |

`ups-guard` sends two more critical alerts directly, without a rule:
UpsOnBattery and UpsShuttingDown (see [Power and UPS](power.md)).

Inhibitions: DiskSmartUnhealthy suppresses DiskBadSectors on the same disk, and
ScrapePipelineDead suppresses all warnings.

GuestSwapFail watches the `max` swap event, not `fail`. The kernel also counts a
`fail` when swap has no free 2 MB stretch and it splits a large page to swap it
out. That is harmless, and it caused false alerts for VM 101 until 2026-12-31.

## Changing rules

Edit `/etc/vmalert/rules/homelab.yml` in CT 108 and validate:

```bash
/opt/victoriametrics/vmalert-prod -rule=/etc/vmalert/rules/*.yml -dryRun
systemctl reload vmalert
```

For routing changes, edit `/etc/prometheus/alertmanager.yml`, check it with
`amtool check-config`, then reload `prometheus-alertmanager`.
