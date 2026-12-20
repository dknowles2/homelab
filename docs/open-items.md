# Open items

As of 2026-12-20.

- [x] Put the Gmail app password in CT 108 so alerts are delivered (done
      2026-12-18, see [Alerting](alerting.md))
- [x] Investigate GuestSwapFail on VM 101 elzar (no longer firing on
      2026-12-20, and swap use is zero; the cause was not found)
- [ ] Unplug the UPS for about 20 seconds to test `ups-guard` for real (see
      [Power and UPS](power.md))
- [ ] Find out why VM 100 unifi sometimes ignores shutdown requests for 3 min
- [ ] Set up an external dead-man's switch for the Watchdog alert (for example
      healthchecks.io), so a dead CT 108 or host still pages
- [ ] Copy backups off-site: the host config archive first (~650 KB/day), then
      the vzdump archives
- [ ] Restore admin SSH access to calculon (it refused the key on
      2026-12-18), then reverify [Network](network.md)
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
- [ ] Optional: scrape Home Assistant into VictoriaMetrics
