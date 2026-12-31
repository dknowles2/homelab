# Guests

Six guests run on wernstrom, all on bridge `vmbr0` and all set to start at
boot. Every root disk lives on `nvmepool`.

| ID | Name | Type | Purpose | IP | vCPU | RAM | Root disk |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 100 | unifi | VM | UniFi network controller | 192.168.9.2 (VLAN 99) | 2 | 4 GiB | 32 GB |
| 101 | elzar | VM | General-purpose Linux VM; heaviest disk writer (~67 GB/day) | 192.168.1.24 | 8 | 6 GiB | 60 GB |
| 105 | haos | VM | Home Assistant OS (see [Home Assistant](home-assistant.md)) | 192.168.1.11 | 4 | 4 GiB | 50 GB |
| 106 | docker | LXC, unprivileged | Docker host for Frigate and other containers | 192.168.1.4 (DHCP) | 10 | 8 GiB, no swap | 36 GB |
| 107 | samba | LXC, unprivileged | SMB shares: backups, Time Machine, Duplicati, scans | 192.168.1.3 (static) | 2 | 1 GiB | 8 GB |
| 108 | metrics | LXC, unprivileged | VictoriaMetrics, vmagent, vmalert, Alertmanager, Grafana | 192.168.1.240 (DHCP) | 2 | 2 GiB | 32 GB |

## CT 106 docker

- Devices passed in: `/dev/apex_0` (Coral), `/dev/dri/renderD128` and
  `/dev/dri/card0` (iGPU for video decode), `/dev/kfd`. All belong to group 992,
  except `card0`, which belongs to group 44.
- Bind mounts: `/mnt/frigate` (the mergerfs union) at both `/mnt/data` and
  `/frigate/data`; `/tank/data/scans` at `/scans`.
- Docker containers:

  | Container | Purpose |
  | --- | --- |
  | frigate (0.19.0-beta1) | NVR with Coral object detection |
  | nginx-proxy-manager | Internal reverse proxy and certificates (ports 80, 81, 443) |
  | portainer (EE) + portainer_agent | Docker management UI |
  | cloudflare-tunnel | Cloudflare tunnel connector |
  | watchtower | Automatic image updates |
  | rtl-433 | SDR receiver for 433 MHz sensors. Stopped: the receiver moved to the Raspberry Pi flamo (192.168.1.125) on 2026-12-29 (see [433 MHz sensors](home-assistant.md#433-mhz-sensors)). Kept here as the way back |
  | nut-upsd | Serves UPS status on port 3493 (see [Power and UPS](power.md)) |
  | gdrive_sync | Google Drive sync |
  | rss2email | Emails new posts from RSS feeds (see [rss2email](#rss2email)) |

### Image cleanup

Watchtower removes only the images it replaces. Frigate is upgraded by changing
its version tag, so each upgrade used to leave about 3 GB behind.
`frigate-image-prune.timer` in CT 106 runs `/usr/local/sbin/frigate-image-prune`
every Sunday at 04:30. It keeps the Frigate image in use plus the newest other
one for rollback, removes the rest, and leaves all other images alone. If no
container uses a Frigate image, it stops without deleting anything.

To see what it would remove:

```bash
ssh root@wernstrom "pct exec 106 -- frigate-image-prune --dry-run"
```

### Frigate

- Config: `/frigate/config/config.yml`. It holds an API key; treat the file as
  a secret.
- Detector: Coral via `edgetpu`, model from Frigate+.
- User: Frigate runs as uid 1000, not root. `EXTRA_GROUPS: "992,44"` in the
  Portainer stack gives it access to the Coral and the iGPU.
- File owner: config and media belong to uid 1000 in CT 106, which is uid 101000
  on wernstrom. CT 106 cannot change the owner of media files, because mergerfs
  refuses it. Do that on wernstrom, on `/mnt/frigate-ssd/media` and
  `/mnt/frigate-hdd/media`.
- go2rtc: the version in the Frigate image. An executable file named
  `/frigate/config/go2rtc` would replace it.
- Doorbell: the Nest doorbell streams through go2rtc. Its Google credentials are
  in `/frigate/config/secrets.yaml`. Home Assistant uses a different Google
  client for Nest.
  - Google ends each session after about 10 minutes, and go2rtc connects again.
    The stream's clock restarts each time, so the camera uses
    `preset-rtsp-generic`, which uses the arrival time. With
    `preset-rtsp-restream`, Frigate lost recordings after a reconnect.
  - Live view uses a second stream, `doorbell_live`, which passes through FFmpeg
    without re-encoding the video. The Nest stream does not give its size at the
    start, so browsers showed the picture too wide.
- Camera on/off: Frigate remembers a camera that was turned off in its UI. This
  overrides `enabled` in `config.yml`, also after a restart.
- Video cache: `/tmp/cache` is a 1 GB tmpfs, set in the Portainer stack. It
  normally uses under 100 MB, counted against CT 106's 8 GiB. Without it,
  Frigate writes about 360 GB a day to nvmepool:

  ```yaml
  volumes:
    - type: tmpfs
      target: /tmp/cache
      tmpfs:
        size: 1000000000
  ```

- Retention: 30 days for continuous, motion, alert and detection recordings.
- Semantic search (small) and face recognition (large) are on. LPR, audio
  transcription and bird classification are off.
- Cameras at 5 fps: front-porch, backyard, back_yard_right, driveway,
  basement, garage. doorbell is disabled; haunted_house_a and haunted_house_b
  report 0 fps.

### rss2email

Checks RSS feeds every 30 minutes and emails each new post to David's Gmail,
from `bot@knowles.xyz`. It runs Debian's `rss2email` package.

- Portainer stack `rss2email`. The image is stock `debian:trixie-slim`, and
  `/opt/rss2email/run.sh` installs the package when the container is created.
  Watchtower recreates the container when Debian updates the image, which
  also updates rss2email.
- Feeds and mail settings: `/opt/rss2email/data/rss2email.cfg`. It holds the
  app password; treat the file as a secret. `rss2email.json` beside it records
  which posts have been sent.
- Mail goes through `smtp.gmail.com:587`, logging in as `bot@knowles.xyz`, a
  separate Workspace user with an app password.
- The Home Assistant contributors blog feed has only summaries, so
  `/opt/rss2email/hooks/full_article.py` fetches each post's page and puts
  the article in the email. If the page layout changes, the email falls back to
  the summary and the log shows a `WARNING`.

To edit the feeds:

```bash
ssh -t root@wernstrom pct exec 106 -- nano /opt/rss2email/data/rss2email.cfg
```

Each feed is a `[feed.<name>]` section with a `url =` line. Changes apply at
the next check, without a restart. A new feed emails every post it already
lists, so mark those as sent before the next check. Give the feed's name
(the part after `feed.`), or this also skips unsent posts from other feeds:

```bash
ssh root@wernstrom pct exec 106 -- docker exec -e PYTHONPATH=/hooks rss2email r2e -c /data/rss2email.cfg -d /data/rss2email.json run --no-send <name>
```

`r2e` exits successfully even when a send fails, so check the log for `ERROR`
lines. A post that fails is retried at the next check. Gmail refused the first
logins with `534 5.7.9 Please log in with your web browser`; turning off the
login challenge for `bot` in the Workspace admin console (the user's Security
section, for 10 minutes) fixed it.

## CT 107 samba

Bind mounts from tank:

| Host path | Container path |
| --- | --- |
| `/tank/data/backup` | `/srv/backup` |
| `/tank/data/backup/TimeMachine` | `/srv/backup/TimeMachine` |
| `/tank/data/backup/duplicati` | `/srv/backup/duplicati` |
| `/tank/data/scans` | `/srv/scans` |

It took 192.168.1.3 from the decommissioned host leela on 2026-09-03.

## VMs

- **elzar** and **haos** run qemu-guest-agent and are also Tailscale nodes.
- **unifi** uses public resolvers (`1.1.1.1`, `8.8.8.8`) rather than the
  router. Keep it at 4 GiB with ballooning off. With 2 GiB it ran short of
  memory and took over 3 minutes to shut down.
