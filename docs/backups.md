# Backups

Every guest has hourly snapshots, replicated to tank within about 15 minutes,
and a weekly full archive. The host configuration is archived daily. All of it
lives on tank, inside the same machine. A nightly encrypted copy of most of
it goes off-site to BorgBase (see [Off-site](#off-site-borgbase)).

| Guest | Weekly vzdump | sanoid policy (source) | syncoid replica on tank | Worst-case loss if nvmepool dies |
| --- | --- | --- | --- | --- |
| 100 unifi | yes | production | `tank/backup/vm-100-disk-0` | ~1 h 15 min |
| 101 elzar | yes | high_churn | `tank/backup/vm-101-disk-0` | ~1 h 15 min |
| 105 haos | yes | production | `tank/backup/vm-105-disk-0` | ~1 h 15 min |
| 106 docker | yes, root disk only | production | `tank/backup/subvol-106-disk-0` | ~1 h 15 min for root; Frigate media not backed up |
| 107 samba | yes, root disk only | production | `tank/backup/subvol-107-disk-0` | ~1 h 15 min; share data lives on tank |
| 108 metrics | yes | production | `tank/backup/subvol-108-disk-0` | ~1 h 15 min |

sanoid templates:

| Template | Hourly | Daily | Monthly | Takes snapshots |
| --- | --- | --- | --- | --- |
| production | 12 | 7 | 2 | yes |
| high_churn | 6 | 4 | 1 | yes |
| backup | 12 | 7 | 2 | no (prune only, for replicas) |
| backup_high_churn | 6 | 4 | 1 | no (prune only, for replicas) |

## How each layer works

- **vzdump:** job `backup-7989ed81-d166`, every Saturday 02:00, all guests,
  snapshot mode, zstd, keep 8 (eight weeks). Target is storage `tank-backups`
  at `/tank/pve-backups/dump`, guarded by `is_mountpoint /tank/pve-backups`.
  Only failures are emailed.
- **sanoid:** `sanoid.timer` runs it every 15 min, but the templates keep
  hourly, daily and monthly snapshots, so a new one appears once an hour. It
  runs with `TZ=UTC`, so snapshot names are in UTC. The packaged
  `/etc/cron.d/sanoid` line does nothing on a systemd host.
- **syncoid:** six lines in `/etc/cron.d/syncoid`, every 15 min, with
  `--no-sync-snap`. It sends only snapshots sanoid has already made, so
  a replica can be up to about 1 h 15 min behind the live guest: an hour
  between snapshots plus the wait for the next run.
- **Host config:** `pve-host-backup.timer`, daily at 03:00, writes
  `/tank/pve-backups/host/wernstrom-<date>.tar.zst` (~650 KB, keep 30). Each
  archive holds `/etc/pve`, a consistent copy of `config.db`, the relevant
  `/etc` subtrees, `/usr/local`, `/root`, and manifests: package list, pool
  layout, blkid and PVE versions.
- **Other data on tank:** `tank/data/backup/TimeMachine` (Mac backups through
  samba) and `tank/data/backup/duplicati`.

Backup freshness is exported by `backup-metrics` and alerted on (see
[Alerting](alerting.md)).

## Off-site (BorgBase)

Nightly, encrypted, append-only copies to a BorgBase repository (US region,
Small plan: 250 GB included, flexible up to 1 TB), using Borg 1.4 and
borgmatic 1.9 from Debian. Started 2026-12-20.

| Set | Config | What is read | Archive name |
| --- | --- | --- | --- |
| Files | `/etc/borgmatic.d/1-files.yaml` | CT 106, 107 and 108 (newest *daily* sanoid snapshot of the replica on tank, mounted read-only at `/mnt/offsite/ctNNN`); `/tank/pve-backups/host`; `/tank/data/backup/duplicati`; `/tank/data/backup/video` (clips exported from Frigate); two old documents folders on the backup share | `wernstrom-files-<time>` |
| VM disks | `/etc/borgmatic.d/2-disks.yaml` | VM 100 and VM 101 whole disks: a read-only clone (`volmode=dev`) of the newest daily snapshot of the replica, at `tank/offsite-tmp/vmNNN`, linked from `/mnt/offsite/vmNNN.img` | `wernstrom-disks-<time>` |

- **Schedule:** `offsite-backup.timer`, daily at 04:00 (up to 5 min late,
  `Persistent=true`). `offsite-backup.service` runs
  `borgmatic --config /etc/borgmatic.d`: create, prune to 7 daily and 4 weekly
  per set, a repository check every 2 weeks and an archive check monthly.
  Debian's own `borgmatic.timer` is masked; its sandbox can't mount
  snapshots or see `/dev`.
- **Mounts and clones:** `/usr/local/sbin/offsite-snapshots mount|umount
  ct|vm|all`, called by borgmatic's hooks and, as a safety net, by the
  service's `ExecStopPost`. Reading the replicas keeps the load off nvmepool.
- **Consistency:** the snapshots are crash-consistent, as if the power had
  been cut at midnight. Databases (VictoriaMetrics, Grafana, UniFi) recover
  from that state the same way they would after an outage.
- **Why two sets:** the VM disks need `read_special`, which makes Borg read
  block devices as files. With it on, Borg also opens named pipes and blocks
  forever; CT 106's Docker layers contain several. So the files set keeps it
  off, and the disks set holds nothing but the two images.
- **Encryption:** `repokey-blake2`, encrypted on wernstrom before upload. The
  passphrase is in `/etc/borgmatic/passphrase` (root only). The passphrase and
  an exported copy of the repository key are in 1Password.
- **Append-only:** wernstrom's SSH key (`/root/.ssh/borgbase_ed25519`) has
  append-only access in BorgBase. It can add and prune archives, but nothing
  is erased until BorgBase's own compaction runs, so a compromised host can't
  destroy the history. borgmatic's `compact` action is skipped for that reason.
  Tested 2026-12-20: a deleted and compacted 50 MB test archive stayed counted
  against the quota.
- **Monitoring:** the service touches `/var/lib/offsite-backup/last-success`
  only when borgmatic succeeds; `backup-metrics` exports it and
  `OffsiteBackupStale` fires after 36 h. BorgBase also emails if it sees no
  new backup, which still works when wernstrom is down.
- **Size on 2026-12-20:** 182 GB stored (files 153 GB, VM disks 25 GB), from
  281 GB read. The first run took 1 h 25 min at about 35-45 MB/s. Expected
  growth is about 0.8 GB a night.
- **Left out on purpose:** VM 105 Home Assistant (its own backups go to Nabu
  Casa and Google Drive), Time Machine, photos (in Google Photos) and music on
  the backup share, and Frigate recordings.

To restore, see [Runbooks](runbooks.md#restore-from-borgbase).

## Gaps

- Off-site covers only what is listed under [Off-site](#off-site-borgbase).
  Losing the machine loses Time Machine and the photo and music folders on
  tank, which exist elsewhere or are not wanted.
- Frigate recordings (~11 TB) are not backed up; 30-day retention makes them
  disposable by design.
- tank's two disks are more than 7 years old.
