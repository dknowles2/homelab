# History and lessons

## Timeline

Newest first.

| Date | Event |
| --- | --- |
| 2026-12-31 | Upgraded Frigate from 0.18.4 to 0.19.0-beta1, which runs as uid 1000 instead of root. Changed the owner of 1.57 million media files from wernstrom, because mergerfs refused the change from inside CT 106. The 0.18.4 config, database and stack file are in `/frigate/backup-0.18.4` in CT 106. Going back to 0.18 needs that database. Also added the Nest doorbell as a camera, with a new Google client secret. See [Guests](guests.md#frigate) |
| 2026-12-30 | Moved the generator monitor (Raspberry Pi flexo) from the IOT VLAN to the User VLAN, on a USB Wi-Fi dongle with the built-in Wi-Fi turned off. Reserved 192.168.1.5 (Ethernet) and 192.168.1.6 (Wi-Fi) in DHCP. These are below the .10–.254 pool because the router can give a reserved address inside the pool to another device: flexo had received the addresses reserved for both Nintendo Switches. Also moved genmon.knowles.xyz to the CT 106 Cloudflare tunnel. It had not worked since leela's tunnel went down on 2026-09-03 |
| 2026-12-29 | Slimmed down the primary bathroom and office kiosks: disabled 38 packages including Google Play services, plus Spotify in the office, and turned their cameras off. Made ADB over Wi-Fi permanent on both. Did a similar cleanup on the Echo Show 5. See [Kiosks](kiosks.md) |
| 2026-12-29 | Moved the 433 MHz receiver from CT 106 to the Raspberry Pi flamo. See [Home Assistant](home-assistant.md#433-mhz-sensors) |
| 2026-12-20 | Raised VM 100 (unifi) from 2 GiB to 4 GiB and turned ballooning off. It was short of memory and had held up a wernstrom shutdown for 3 minutes |
| 2026-12-20 | Added the HostUpdatesPending alert, which emails every 3 days once wernstrom has gone 14 days without being fully up to date. unattended-upgrades only covers Debian packages, so Proxmox and Tailscale updates had no reminder. It uses the apt metrics already exported by Debian's node-exporter collectors |
| 2026-12-20 | Added an outside check: the Watchdog alert pings healthchecks.io every 5 minutes, which emails if the pings stop. Chosen over a Google Cloud alert, which would have needed a public endpoint or a service-account key on the homelab |
| 2026-12-20 | Started nightly encrypted off-site backups to BorgBase with Borg and borgmatic: 182 GB on the first run. Chose BorgBase over Backblaze B2 for per-key append-only access and its own missed-backup emails, and Borg over restic because restic's append-only mode on BorgBase blocks all pruning. Left out Home Assistant, photos, music, Time Machine and Frigate recordings |
| 2026-12-20 | Added rss2email to CT 106, emailing new feed posts from `bot@knowles.xyz`. Chose it over feed2imap-go, which files posts into IMAP folders instead of sending email, and skx/rss2email, which is archived |
| 2026-12-20 | Moved Frigate's video cache into memory. It had been writing about 360 GB a day to nvmepool, most of that SSD's wear |
| 2026-12-18 | Made Grafana the place to view and silence alerts, after briefly trying Karma. Removed Ollama from CT 106 (no models, unused), freeing 3 GB |
| 2026-12-18 | Replaced the UPS battery. Added `ups-guard` for clean shutdowns and UPS alerts |
| 2026-12-18 | CT 106's root disk reached 88% because of old Frigate images. Removed six, which brought it to 46%, and added the weekly `frigate-image-prune` job |
| 2026-12-14 | wernstrom and calculon lost power together at 21:07, about three hours after the UPS asked for a new battery. Filesystems recovered cleanly. NUT's own shutdown attempt failed because it runs in a container |
| 2026-09-25 | Alerting built (vmalert + Alertmanager, 26 rules). The email password file was left empty, so nothing was delivered until 2026-12-18 |
| 2026-09-25 | Removed leela's old WAN forwards (80, 443, 8555), a WAN SSH forward to 192.168.1.12, and leela's alias, DNS override, DHCP mapping and IoT rules. Fixed the NPM printer host (dead vouch auth). Reclaimed ~63 GB of ghost backups, ISOs and unused Frigate models |
| 2026-09-25 | Added the daily host config backup |
| 2026-09-20 | Extended sanoid/syncoid from 2 guests to all 6. Tightened vzdump's `is_mountpoint` to `/tank/pve-backups` |
| 2026-09-11 | Grafana exposed at grafana.knowles.xyz through the existing Cloudflare tunnel |
| 2026-09-09 | An OPNsense GUI save regenerated `telegraf.conf` and dropped `use_sudo`; pf graphs were silently empty for 2 days. Fixed durably with `telegraf.d/pf.conf` |
| 2026-09-06 | Metrics stack built: VictoriaMetrics, vmagent, node_exporter, cgroup collector, Grafana, OPNsense exporters, 8 dashboards |
| 2026-09 | Tried kernel 7.0.14-15. Coral inference went from ~8 ms to ~700 ms and stayed bad after a Frigate restart. Rolled back to 6.17.13-21 and pinned it. Root cause unknown; the PAT and PCIe messages seen on 7.0 also appear on healthy 6.17 |
| 2026-09-05 | Successful-backup emails suppressed; failures are still mailed |
| 2026-09-03 | Cleanups: docker prune, journal capped at 500 MB, old kernels and snapshots removed, frigate-tier-down hardened against files vanishing mid-run. The journal vacuum also destroyed the May 2026 crash logs |
| 2026-09-03 | leela decommissioned; the samba container took 192.168.1.3 |
| 2026-09-02 | tank rebuilt as a mirror (Toshiba attached to the HGST); the old zspin pool was evacuated |
| 2026-05 | Unexplained crashes on a newer kernel, possibly related to GPU passthrough to a VM (no longer used). Logs lost |

## Lessons

- **Some textfile collectors write nothing for zero.** Debian's `apt_info.py`
  drops `apt_upgrades_pending` entirely when nothing is pending, so an alert
  on it needs `or vector(0)`, or "up to date" looks like missing data.

- **Alertmanager repeats only on a group tick.** With `group_interval` and
  `repeat_interval` both 5m, the first tick lands a moment early and the
  repeat waits for the next one: every 10 minutes, not 5. Set the repeat
  shorter than the period you want.

- **Borg's `read_special` hangs on named pipes.** It is needed to read VM
  disks as files, but it also opens pipes and waits forever. Docker image
  layers contain them. Keep it in a set that holds only block devices.

- **Measure before calling something a performance problem.** Swap used and
  load average are state, not cost. Check PSI (`/proc/pressure/*`) and
  swap-in/out rates first. High swap on CT 106 turned out to be cold pages
  with zero stalls.
- **Silent failures are the common failure.** pf metrics, the Coral regression
  and alert delivery all broke without anyone being told. Every new collector
  or job should come with an alert for its output going missing.
- **GUI-managed config gets regenerated.** On OPNsense, put custom settings in
  include directories such as `telegraf.d`, not in files the GUI writes.
- **sanoid snapshot names are UTC.** Read them as UTC, not local time, when
  judging freshness.
- **IPs get reused.** Rules written for one host (leela) quietly applied to the
  next host at that address (samba). Remove firewall rules when a host is
  retired.
