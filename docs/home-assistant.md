# Home Assistant

Home Assistant runs the lights, shades, sensors, notifications and
[kiosks](kiosks.md). It is VM 105 (haos) on wernstrom, at 192.168.1.11.

Facts were read from the live system on 2026-12-29. This page covers how the
system fits together and why. The automations themselves are in
[dknowles2/hasscfg](https://github.com/dknowles2/hasscfg).

Both repositories are public. Do not add passwords, keys, calendar addresses,
or details about the security system or when people are home.

## How it fits together

```mermaid
flowchart LR
    remote["Phones and browsers<br/>away from home"] -- "Cloudflare tunnel + Access" --> ha
    local["Browsers at home"] -- "Nginx Proxy Manager, CT 106" --> ha
    subgraph haos["haos: VM 105, 192.168.1.11"]
        mqtt["Mosquitto"] --> ha["Home Assistant"]
        ma["Music Assistant"] <--> ha
    end
    zb["SLZB-06U Zigbee coordinator<br/>192.168.3.2"] <-- "TCP 6638" --> ha
    pi["flamo: 433 MHz receiver<br/>192.168.1.125"] -- "MQTT" --> mqtt
    ble["ESPHome Bluetooth proxies"] --> ha
    frigate["Frigate, CT 106"] <--> ha
    ma -- "audio, TCP 8097" --> spk["Speakers"]
```

| Item | Value |
| --- | --- |
| Install type | Home Assistant OS, on the beta update channel |
| VM resources | See [Guests](guests.md) |
| Address at home | `casa.knowles.xyz` or `homeassistant.i.knowles.xyz`, or 192.168.1.11:8123 directly |
| Address away from home | `casa.knowles.xyz`, behind a Cloudflare Access login |
| Admin access | `ssh root@192.168.1.11` with a key (the SSH app) |
| History | Recorder defaults: SQLite, about 10 days, 2.6 GB |

`casa.knowles.xyz` takes two paths. The router's DNS points it at Nginx Proxy
Manager. Public DNS points it at Cloudflare, which uses a tunnel that ends in
the Cloudflared app on haos. That is not the CT 106 tunnel, so remote access to
Home Assistant does not depend on CT 106.

## Apps

Home Assistant now calls add-ons "apps".

| App | Purpose |
| --- | --- |
| Mosquitto broker | MQTT broker, port 1883 |
| MQTT Discovery Publisher | Creates the entities for the 433 MHz sensors (see [433 MHz sensors](#433-mhz-sensors)) |
| ESPHome Device Builder | Compiles and installs ESPHome firmware |
| Music Assistant | Music library and playback |
| Matter Server | Matter devices |
| openWakeWord | Wake word detection |
| Cloudflared | Remote access tunnel |
| Tailscale | VPN access |
| CrowdSec and its firewall bouncer | Blocks abusive addresses |
| Advanced SSH & Web Terminal | Admin shell |
| Studio Code Server | Editor in the browser. An automation restarts it every night |
| Samba share, MQTT Explorer, DbStats | Maintenance tools |

## Devices and radios

### Zigbee

ZHA runs the Zigbee network: 60 devices on channel 25. The coordinator is
an SMLIGHT SLZB-06U, reached over the network at `socket://192.168.3.2:6638`.
Nothing is plugged in to wernstrom for Zigbee. The old Sonoff USB dongle is
retired, and its USB passthrough to VM 105 was removed on 2026-12-18.

- 20 of the devices are Smartwings shades. Smart plugs, wall switches, Hue
  bulbs and three repeaters extend the mesh.
- ZHA also shows two old entries that are not loaded: `SLZB-06U` and
  `Sonoff Zigbee 3.0 USB Dongle Plus`. The active one is `Zigbee Coordinator`.
- `zha_quirks/aqara_fp300.py` in hasscfg is a custom quirk for the Aqara FP300
  presence sensor.
- The `zigbee2mqtt` folder in hasscfg is left over. Zigbee2MQTT is not
  installed.

### 433 MHz sensors

An RTL-SDR on the Raspberry Pi 3B+ **flamo** receives the DSC door, window and
motion sensors and the Govee leak sensors. It runs `rtl_433` in Docker and
publishes to Mosquitto.

- **On flamo:** `/opt/rtl_433/docker-compose.yml`. It holds the MQTT password,
  so treat it as a secret. Use `sudo` for `docker` and for the file.
- **On haos:** `mqtt_discovery/conf.yaml` in hasscfg lists each sensor's serial
  number, name and room. MQTT Discovery Publisher turns the list into
  entities.
- **Way back:** the receiver ran in CT 106 until 2026-12-29. That container is
  still there, stopped. There is only one RTL-SDR, so move it back first.

The receiver settings are deliberate:

| Setting | Why |
| --- | --- |
| `-s250k` | Lost fewer messages than the 1024k sample rate |
| `-b16384` | Smaller blocks, so each message is decoded sooner (about 33 ms) |
| `-g42` | Fixed gain. Automatic gain and a gain of 30 both missed events |

- To compare settings, count openings and closings that arrive at all. Sensors
  send each event several times, and counting the copies gave the wrong answer.
- A missed "closed" message leaves the sensor showing open. The next opening
  then triggers nothing.
- These sensors sleep. `unavailable` does not always mean a fault. The Govee
  sensors go unavailable together 24 hours after a Home Assistant restart.

### Bluetooth

ESP32 boards running ESPHome relay Bluetooth from around the house. Proxies are
active in the foyer, kitchen, mud room, office, primary bedroom and
upstairs. The bathroom kiosk is one too. The living room board is online, but
its Bluetooth entry is disabled in Home Assistant.

### ESPHome

- Device configs are in `esphome/` in hasscfg. Keys and passwords go in
  `esphome/secrets.yaml`, which git ignores.
- Compile and install from the ESPHome Device Builder page. The SSH app
  has no Docker access, so it cannot do this.
- Six Halloween props (Air Cannon, Cryptkeeper, Gourdo, Medusa, Sparky and
  Spidey) are disabled in Home Assistant when not in use.
- The door and window chime re-sends its volume before each sound, because
  its player seemed to reset on its own. That change was made in the config on
  2026-12-23. The device runs firmware built that evening, but nobody has
  confirmed that the build includes the change.

### Network devices

| Integration | What it covers |
| --- | --- |
| TP-Link | Most wall switches, dimmers and smart plugs |
| ecobee | Thermostats |
| Frigate | Cameras and person or car detection |
| Nest | Doorbell |
| Schlage, Tailwind | Lock, garage doors |
| Sonos, Cast, Music Assistant | Speakers |
| Hydrawise, Bond, LG ThinQ, Bambu Lab | Irrigation, ceiling fans, laundry, 3D printer |
| UniFi, OPNsense, NUT | Network, router and UPS status |
| NJ Transit, Skylight | Trains, family calendar and chores |

Custom integrations and dashboard cards come from Home Assistant's
built-in Marketplace.

## Design notes

### Lights

- **Schedules are helpers.** Change times in Settings > Devices & services >
  Helpers, not in YAML.
- **Days off have their own schedules.** The downstairs and indoor holiday
  lights use a "Days Off" schedule when `binary_sensor.day_off` is on. That
  covers weekends, US federal holidays, December 24 and December 31.
- **Automations must use the combined sensors,**
  `binary_sensor.downstairs_lights_scheduled` and
  `binary_sensor.indoor_holiday_lights_scheduled`. They pick the right
  schedule. The raw `schedule.*` entities do not.
- **Two automations share the downstairs lamps.** `Lights - Downstairs` follows
  the schedule. `Lights - Downstairs Brightness` turns lamps on during dark
  afternoons. It records which ones in
  `input_text.downstairs_dark_afternoon_lights`, and turns off only those.
- **Night lights set a brightness.** Adaptive Lighting's minimum is too bright
  in the middle of the night.
- **The porch lights resync after a power cut,** because the bulbs turn
  themselves on when power returns.
- **The mud room automation only turns lights off.** Turning them on by
  presence was tried and was annoying.

### Shades

Labels decide what each shade does:

| Label | Effect |
| --- | --- |
| `privacy` | Opens on the privacy schedule in the morning |
| `privacy_auto_close` | Closes 30 minutes before sunset |
| `blackout_auto_close` | Closes at sunset, or when the blackout schedule ends |

No automation opens the blackout shades. The `blackout` label exists, but the
shade automations do not use it.

Both automations start each group through `script.move_shades_in_background`,
so one dead shade does not hold up the rest.

Some shades drop off the Zigbee network. The cause is not known. For the
living room, sitting room, office and one bedroom, an automation turns their
smart plug off and on again. It runs when a shade becomes `unavailable`, or when
a shade ignores a command and the script sends a `shade_unresponsive` event.

- The shades rejoin in about 35 to 70 seconds.
- ZHA takes 6 hours to mark a silent shade `unavailable`, because it treats
  the shades as battery powered. Until then the shade looks fine but ignores
  commands. Check when it was last heard from.
- A negative position (seen as -155) means the position is not known after a
  power-up. Home Assistant then shows the shade as closed even if it is
  open. Moving the shade clears it.
- Commands sent by hand or from HomeKit do not send the event.

### Commute days

`binary_sensor.commuting_today` decides whether train alerts, train Live
Activities and the mud room kiosk's morning train view are used. New commute
automations should use it too. It reads the work location calendar first, and
falls back to workdays without a trip.

### Notifications

- **Water leaks** send a critical alert to both adults' phones.
- **Batteries** alert below 20%. To leave a device out, give it the
  `excluded_from_battery_health` label. The 20% is set in two places: the
  automation and the card on the Device Health dashboard.
- **Offline devices** appear on the same dashboard. The
  `excluded_from_spook` label hides one. "Last seen" comes from the SQL helper
  `sensor.offline_devices_last_seen`, because `last_changed` resets at every
  restart.
- **Meat probes** use Probe-ability. A separate automation sends the critical
  "pull" and "done" alerts, because Probe-ability only makes a normal sound.

### Voice

The default assistant uses Google Generative AI for speech and conversation. A
second one uses Home Assistant's own conversation agent with Home Assistant
Cloud speech.

### Generator

Generator alerts are on hold until genmon works again. As of 2026-12-29 its
integration is disabled and its MQTT sensors are commented out. The Generac
cloud integration works, but it only polls, by default every 15 minutes, so do
not use it for urgent alerts. The automation that turns off a lamp during an
outage is switched off, because it depends on genmon.

## Change the configuration

`/config` on haos is both the live configuration and the working copy of
hasscfg. Changes made in the UI appear there as uncommitted edits.

- **Never run `git pull`, `checkout`, `stash` or `restore` in `/config`,** and
  never copy a file over a live one. That can destroy UI edits.
- Run `git status` before a commit, and add only your own changes. Before a push,
  check `git log origin/main..` for commits that are not ready.
- **Not everything is in git.** Most of `.storage` is ignored. Git has the
  dashboards, schedules, areas, labels, and the `input_boolean` and
  `input_number` helpers. Template helpers, other helpers, integrations and
  the entity registry are only in backups.
- Check YAML changes before you reload them: `ha core check`.

There is no access token to manage. In the SSH app, `$SUPERVISOR_TOKEN` works
as the bearer token for `http://supervisor/core/api/`, and for the
websocket at `http://supervisor/core/websocket`.

### Check a new automation

Each of these has caused a real problem here:

- **Restart:** what does it do when Home Assistant starts? Template helpers have
  no value yet at that moment, so wait for one.
- **Dropout:** a sensor that goes `unavailable` and returns can trigger a
  `numeric_state` trigger again.
- **Power cut:** smart bulbs turn on when power returns, and Home Assistant may
  not have restarted.
- **Handover:** a trigger on crossing a threshold does nothing if the value is
  already past it. Look for other automations that use the same device.
- **Middle of the night:** set the brightness.
- **Manual control:** if someone uses the switch, they win.
- **Alerts:** report what is new, then remind at most once a day.
- **One dead device** must not block the rest of a sequence.

## Backups

| Copy | When | Kept |
| --- | --- | --- |
| Home Assistant backup to haos, Home Assistant Cloud and Google Drive | Daily | 3 |
| Snapshots and weekly archive of the whole VM | See [Backups](backups.md) | See [Backups](backups.md) |

The daily backup includes all apps and the history database. The BorgBase
off-site copy leaves VM 105 out because of these backups.

## Troubleshooting

| Problem | Look at |
| --- | --- |
| Music Assistant plays silence or gives a media error | Speakers fetch the audio from haos on TCP 8097. Speakers on the IOT VLAN need the router to allow that. Controls can work while audio does not |
| "Spotify is already playing" | Music Assistant allows one stream per account. Stop the other player |
| All 433 MHz sensors go quiet | `binary_sensor.rtl_433_connected`, then `sudo docker logs rtl-433` on flamo |
| All Zigbee devices go offline | Whether 192.168.3.2 answers |
| A shade ignores commands | [Shades](#shades) |
| A kiosk is stale or unavailable | [Kiosks](kiosks.md) |
| Need the log | `ssh root@192.168.1.11 'ha core logs -n 3000'` |
