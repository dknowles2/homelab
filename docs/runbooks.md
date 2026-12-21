# Runbooks

## Update packages

unattended-upgrades installs Debian packages nightly. Proxmox and Tailscale
packages are left to this manual step, because a plain `apt upgrade` holds
back packages that need new dependencies and can leave Proxmox half-updated.
The HostUpdatesPending alert emails if they wait more than 14 days.

1. On wernstrom: `apt update && apt dist-upgrade`. New kernels install, but the
   pin keeps 6.17.13-21 booting.
2. Confirm DKMS built gasket for every kernel: `dkms status gasket`.
3. Reboot when convenient. Afterwards check `uname -r`, that `/dev/apex_0`
   exists, and Coral inference in Frigate (8–14 ms is healthy).

## Try a new kernel without risk

1. Confirm `dkms status gasket` lists the new kernel as installed.
2. `proxmox-boot-tool kernel pin <version> --next-boot` boots it once; the next
   reboot returns to the pinned kernel.
3. Watch Coral inference for at least a day. The 7.0 regression took
   inference from ~8 ms to ~700 ms, and a Frigate restart did not clear it.
4. If it is good: `proxmox-boot-tool kernel pin <version>`. If not: reboot.

## Restore a guest

- **To a point within the last day or week:** with the guest stopped, roll back
  its sanoid snapshot (`zfs rollback`), or clone the snapshot to inspect files.
  The replicas on tank hold the same snapshots.
- **To a weekly point, or if nvmepool is lost:** restore the vzdump archive
  from storage `tank-backups` in the PVE UI.
- **If nvmepool is lost but tank survives:** `zfs send` the replica from
  `tank/backup/<disk>` back to a new pool. It is up to about 1 h 15 min behind.

## Restore from BorgBase

Needs the BorgBase login (with its second factor), and the passphrase and
repository key from 1Password. The repository URL is in the BorgBase control
panel and in `/etc/borgmatic.d/*.yaml`. Any machine with Borg 1.4 works; it
does not have to be wernstrom.

1. `export BORG_REPO=<repository URL>`, then `read -rs BORG_PASSPHRASE; export
   BORG_PASSPHRASE` so the passphrase stays out of shell history. On
   a machine other than wernstrom, add an SSH key to the repository in BorgBase
   first, and `borg key import $BORG_REPO <key file>` if the repository's own
   copy of the key is damaged.
2. `borg list` to pick an archive (`wernstrom-files-*` or `wernstrom-disks-*`).
3. Files: `borg extract ::wernstrom-files-<time> mnt/offsite/ct107/etc` (paths
   have no leading slash). Container files keep their shifted owners
   (100000 and up), so restore them into a container's disk as root.
4. A VM disk: `borg extract --stdout ::wernstrom-disks-<time>
   mnt/offsite/vm101.img > vm-101.raw`, then attach it with
   `qm importdisk <vmid> vm-101.raw <storage>`.
5. Restore the host configuration from the newest
   `tank/pve-backups/host/wernstrom-*.tar.zst` in the files archive, then
   follow [Rebuild the host](#rebuild-the-host-boot-module-dies).

## Add something to the off-site backup

- A folder: add it to `source_directories` in `/etc/borgmatic.d/1-files.yaml`.
  Check it for named pipes first (`find <dir> -type p`); they are fine in this
  set, which has `read_special` off.
- A container or VM disk: add it to `CT_ITEMS` or `VM_ITEMS` in
  `/usr/local/sbin/offsite-snapshots`, then add `/mnt/offsite/<name>` to
  `1-files.yaml` (containers) or `/mnt/offsite/<name>.img` to `2-disks.yaml`
  (VMs). The disk must have a replica on tank with daily snapshots.
- Then `borgmatic --config /etc/borgmatic.d config validate`, and run
  `systemctl start offsite-backup.service` to send it now.

## Rebuild the host (boot module dies)

1. Install PVE from the ISO on a new boot device.
2. `zpool import nvmepool` and `zpool import tank`.
3. Extract the newest `/tank/pve-backups/host/wernstrom-*.tar.zst` over `/`.
   Review `manifests/` first: packages, pool layout, boot info. If pmxcfs comes
   up empty, restore `/etc/pve` from `manifests/config.db`.
4. Reinstall packages from `manifests/dpkg-selections.txt`, including
   `gasket-dkms` and the kernel headers, then pin the kernel.
5. Reboot. Guests start from their existing disks.

## Add a guest to the snapshot and replication schedule

1. In `/etc/sanoid/sanoid.conf`, add `[nvmepool/<disk>]` with
   `use_template = production` and `[tank/backup/<disk>]` with
   `use_template = backup`. Use `high_churn` and `backup_high_churn` for busy
   disks.
2. Add a matching line to `/etc/cron.d/syncoid`:
   `*/15 * * * * root /usr/sbin/syncoid nvmepool/<disk> tank/backup/<disk> --no-sync-snap --quiet`
3. Run `TZ=UTC sanoid --take-snapshots`, then one manual `syncoid` for the
   initial full send.
4. `backup-metrics` picks up the new datasets automatically, so the backup
   alerts cover them.

## Run commands on OPNsense

The root shell is csh, which mangles quoting. Send scripts through `sh`:

```bash
ssh root@192.168.1.1 /bin/sh -s <<'EOF2'
pfctl -sn
EOF2
```

Make firewall changes through the GUI or the MVC models
(`/usr/local/opnsense/mvc/app/models/OPNsense/Firewall/`), never by editing
`/conf/config.xml` directly. Back up `/conf/config.xml` first; System →
Configuration → History also keeps prior versions.
