# Open items

As of 2026-12-20, except where an item says otherwise.

- [x] Put the Gmail app password in CT 108 so alerts are delivered (done
      2026-12-18, see [Alerting](alerting.md))
- [x] Investigate GuestSwapFail on VM 101 elzar (done 2026-12-31:
      false alerts from a harmless kernel counter, see
      [Alerting](alerting.md))
- [ ] Unplug the UPS for about 20 seconds to test `ups-guard` for real (see
      [Power and UPS](power.md))
- [x] Find out why VM 100 unifi sometimes ignores shutdown requests for 3 min
      (done 2026-12-20: it was short of memory. It now has 4 GiB and shut down
      in 26 seconds)
- [ ] Time a full wernstrom shutdown at the next reboot, now that VM 100 is
      fixed (see [Power and UPS](power.md#when-it-shuts-down))
- [x] Set up an external dead-man's switch for the Watchdog alert (done
      2026-12-20 with healthchecks.io, see
      [Alerting](alerting.md#outside-check-healthchecksio))
- [x] Copy backups off-site (done 2026-12-20: nightly to BorgBase, see
      [Backups](backups.md#off-site-borgbase))
- [ ] Confirm BorgBase compaction is scheduled monthly; without it pruned
      archives are never freed
- [ ] Do one full off-site restore drill, for example VM 100's disk into a
      scratch VM
- [ ] Find out why the Duplicati backup on tank has had no new files since
      2026-08-12
- [x] Restore admin SSH access to calculon (done 2026-12-20), then reverify
      the router details in [Network](network.md) (done 2026-12-29)
- [ ] Untick the pf input in OPNsense Services → Telegraf → Input
- [ ] Remove `two_node: 1` from corosync the next time farnsworth is on, and
      bump `config_version` to 7
- [x] Document which VLAN carries which subnet (done 2026-12-18, see
      [Network](network.md#vlans))
- [ ] Document which Wi-Fi network uses which VLAN (set in UniFi)
- [ ] Plan a replacement for nvmepool's Intel 660p: 52% of rated endurance
      used on 2026-12-20. Check that wear has slowed from about 8% a month now
      that Frigate's cache is in memory
- [ ] Plan replacements for the 7+ year old tank disks
- [ ] Check how close you have to be for the StarView kiosks' proximity
      sensors to wake them (added 2026-12-29, see
      [Kiosks](kiosks.md#camera))
- [ ] Reserve 192.168.1.71 and 192.168.1.19 for the StarView kiosks in DHCP, if
      they are not already (added 2026-12-29)
- [ ] Get genmon working again, then add the generator alerts (added
      2026-12-29, see [Home Assistant](home-assistant.md#generator))
- [ ] Confirm the door chime's volume fix is installed on the device (added
      2026-12-29, see [Home Assistant](home-assistant.md#esphome))
- [ ] Optional: scrape Home Assistant into VictoriaMetrics
