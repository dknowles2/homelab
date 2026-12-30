# Kiosks

Four displays around the house show Home Assistant dashboards. All run
[Kiosk Satellite](https://kiosksatellite.com/docs/), which shows the dashboard
and adds the device to Home Assistant through the ESPHome integration.

Facts are as of 2026-12-29. Dashboards and automations live in
[Home Assistant](home-assistant.md), not here.

| Room | Device | Android | Address | Camera |
| --- | --- | --- | --- | --- |
| Primary bathroom | Lenovo StarView | 8.1 (LineageOS 15.1) | 192.168.1.71 | Off |
| Office | Lenovo StarView | 8.1 (LineageOS 15.1) | 192.168.1.19 | Off |
| Bedroom | Amazon Echo Show 5 (2nd gen) | 11 (LineageOS 18.1) | 192.168.3.164 (IOT VLAN) | None: the ROM has no driver for it |
| Mud room | Samsung SM-X230 | 16 | 192.168.1.110 | On: wakes the screen on faces, RTSP stream |

Each kiosk also has a remote admin page on port 2324, at its own address.

The two StarViews used to run Fully Kiosk Browser. Its Home Assistant devices
are still there, disabled.

## StarView setup

Both StarViews were set up on 2026-12-29 to run as little as possible besides
Kiosk Satellite. The [Echo Show 5](#echo-show-5-setup) got a similar setup the
same day. The mud room kiosk has not had this treatment.

### Home app

Kiosk Satellite is the home app, so it starts at boot and the Home button
returns to it. The switch is "Act as the home screen" under Home Launcher in
the app's settings. Turn it on, and check that Home works, before disabling the
old launcher.

If Kiosk Satellite repeatedly fails to start, it hands the home screen back to
the old launcher. That launcher is disabled here, so enable
`org.lineageos.trebuchet` over ADB to recover.

### Disabled apps

38 packages were disabled with `pm disable-user`, which uninstalls nothing. The
office kiosk also has `com.spotify.music` disabled. Available memory went from
about 827 MB to 1,019 MB in the bathroom and from 990 MB to 1,098 MB in the
office.

| Group | Packages |
| --- | --- |
| Old kiosk and launcher | `de.ozerov.fully` `org.lineageos.trebuchet` |
| Google | `com.google.android.gms` `com.google.android.gms.setup` `com.google.android.gsf` `com.android.vending` `com.google.android.verifier` `com.google.android.configupdater` `com.google.android.partnersetup` `com.google.android.feedback` `com.google.android.carriersetup` `com.google.android.backuptransport` `com.google.android.syncadapters.calendar` `com.google.android.syncadapters.contacts` |
| Mail, calendar, contacts, messaging | `com.android.email` `com.android.exchange` `com.android.calendar` `com.android.providers.calendar` `com.android.contacts` `com.android.messaging` `com.android.mms.service` `com.android.smspush` `com.android.cellbroadcastreceiver` `com.android.stk` |
| Printing | `com.android.printspooler` `com.android.bips` `com.android.printservice.recommendation` |
| Other apps | `com.android.deskclock` `com.android.gallery3d` `com.android.dreams.basic` `com.android.dreams.phototable` `com.android.egg` `org.lineageos.eleven` `org.lineageos.jelly` `org.lineageos.lockclock` `org.lineageos.recorder` `org.lineageos.snap` `org.lineageos.weather.provider` |

- **Never disable `com.android.chrome`.** It is the WebView that draws the
  dashboard.
- **Play Protect is off** along with the Google packages, so apps installed
  from now on are not scanned.
- **Kiosk Satellite updates itself.** Chrome does not update while the Play
  Store is disabled.

To bring one back:

```bash
adb shell pm enable org.lineageos.trebuchet
```

### Camera

The camera is off on both, which cut total CPU use on the bathroom kiosk from
about 20% to 8%. The screens now rely on the proximity sensor to wake. How
close someone has to be has not been tested. To go back to waking on motion,
turn on the kiosk's "Camera enabled" switch in Home Assistant.

### ADB over Wi-Fi

On both StarViews, ADB listens on port 5555 and stays on after a reboot. Only
computers whose key was approved on the tablet can connect.

```bash
adb connect 192.168.1.71:5555   # primary bathroom
adb connect 192.168.1.19:5555   # office
```

- If it says "No route to host" but the tablet answers pings, restart the
  Mac's ADB server with `adb kill-server` and connect again.
- The "ADB over network" switch in Developer options resets at every boot, so
  it shows off even while ADB is listening. The setting that lasts is the
  `persist.adb.tcp.port` property, which needs `adb root` to change.
- `adb root` works only while "Root access" in Developer options is set to "ADB
  only". It is on in the bathroom. In the office it was turned on just to save
  the setting, then turned off again.

To turn it off for good (not tested), connect over USB, allow root access as
above, then:

```bash
adb root
adb shell setprop persist.adb.tcp.port '""'
adb reboot
```

## Echo Show 5 setup

Same idea as the StarViews, with these differences:

- **No Google packages** and no Fully Kiosk, so there was less to remove.
- **No working camera or proximity sensor.** The installed ROM is the plain
  LineageOS port of 2026-06-24, which has no camera driver service, so the
  privacy shutter makes no difference. The
  [Kiosk Satellite build](https://github.com/jxlarrea/lineageos-echo-kiosk-satellite)
  for this model does support the camera.
- **ADB over Wi-Fi** stays on after a reboot from the Developer options switch
  alone. It needed no root or saved property.
- **The WebView is `com.android.webview`** here, not Chrome. Never disable it.

Kiosk Satellite is the home app here too, and the old launcher,
`com.android.launcher3`, is disabled. Enable it over ADB if the app will not
start:

```bash
adb connect 192.168.3.164:5555
adb -s 192.168.3.164:5555 shell pm enable com.android.launcher3
```

21 packages are disabled:

| Group | Packages |
| --- | --- |
| Launcher | `com.android.launcher3` |
| Calendar, contacts, messaging | `org.lineageos.etar` `com.android.providers.calendar` `com.android.contacts` `com.android.mms.service` `com.android.smspush` |
| Printing | `com.android.printspooler` `com.android.bips` `com.android.printservice.recommendation` |
| Backup (was not active) | `com.stevesoltys.seedvault` `org.calyxos.backup.contacts` |
| Other apps | `com.android.deskclock` `com.android.gallery3d` `com.android.camera2` `com.android.dreams.basic` `com.android.dreams.phototable` `com.android.egg` `com.android.traceur` `org.lineageos.eleven` `org.lineageos.jelly` `org.lineageos.recorder` |

## Dashboard is empty or shows 1969 after a reboot

Seen on the primary bathroom StarView, not on the Echo Show 5. It starts with
its clock at December 31, 1969 until its first successful time sync, which took
from a few seconds to about 2 minutes. If the dashboard loads before that, the
calendar and activity cards stay empty after the clock is right.

Wait for the correct time, then press the kiosk's "Reload page" button in Home
Assistant.

## Echo Show 5 is slow to start

One boot on 2026-12-29 took over a minute because the kernel crashed in a
display driver and the Echo restarted itself. It then ran normally. To see
whether the last start followed a crash (`kernel_panic`):

```bash
adb -s 192.168.3.164:5555 shell getprop sys.boot.reason
```

## Kiosk works but is unavailable in Home Assistant

Home Assistant identifies each kiosk by its MAC address, so it drops one whose
address changes. This happened to the Echo Show 5 on 2026-12-29, when it went
from a randomized address to its hardware one. The log says "Unexpected device
found", and Settings > Repairs shows an ESPHome device conflict. Choose the
option that migrates the existing entry, which keeps its entities.
