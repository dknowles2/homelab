# Power and UPS

wernstrom shuts itself down cleanly when the UPS is running out. The UPS is an
APC Back-UPS ES 600M1 that also powers calculon. Its battery was replaced on
2026-12-18. At the usual load of about 39% it estimates 6 to 7 minutes of
runtime.

## How it works

- The UPS connects to wernstrom by USB. NUT runs in the `nut-upsd` container in
  CT 106 and serves its status on port 3493. The container cannot power off the
  host.
- `ups-guard.service` on wernstrom (`/usr/local/sbin/ups-guard`) reads that
  status every 5 seconds, shuts the host down when needed, and writes UPS
  metrics for node_exporter.
- It sends the "on battery" and "shutting down" alerts straight to
  Alertmanager, because metrics and rules are too slow for a 90 second
  countdown. See [Alerting](alerting.md) for the other UPS alerts.

## When it shuts down

Only while the UPS is on battery, and when any of these is true:

- it has been on battery for 90 seconds
- it reports a low battery twice in a row
- after 30 seconds, the estimated runtime is 5 minutes or less

That is early on purpose. A full shutdown took about 3 min 15 s on 2026-12-20,
because VM 100 (unifi) was short of memory and ran into Proxmox's 3 minute
limit. With more memory, VM 100 shut down in 26 seconds the same day. A full
shutdown of wernstrom has not been timed since. If a guest hangs, it can still
take over 3 minutes.

Losing contact with the UPS on mains power sends an alert but never shuts
anything down. If contact is lost while on battery, the 90 seconds keep
counting until the UPS reports mains power again.

## Test it

Dry run, which logs instead of powering off. While the UPS is on mains it only
watches, so stop it with Ctrl-C:

```bash
ssh -t root@wernstrom ups-guard --dry-run
```

To test for real, unplug the UPS from the wall for about 20 seconds while
nearby. Expect an "on battery" email and no shutdown. This has not been done
yet; the logic was tested against a simulated UPS.

## After a power cut

After a clean shutdown wernstrom may stay off until someone presses the power
button. Whether a BIOS "restore on AC power loss" setting helps has not been
checked; it can only work if the UPS cuts its output before power returns.
