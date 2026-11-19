> **Beta.** Tested on an NVIDIA SHIELD so far. Tell us how it goes with your TV.

Astrion can **pair with an Android TV or Google TV directly**, like the Google TV app on a phone: no Home Assistant, no ADB, no Harmony hub. You get the remote keys, app launching, power, and the TV's state (on/off, current app, volume).

Works with devices running **Android TV Remote Service** (nearly every Android TV / Google TV): NVIDIA SHIELD, Chromecast with Google TV, Google TV Streamer, Sony, Philips, TCL, Hisense and Xiaomi TVs and boxes… Not with **Fire TV** (Amazon left that service out).

Your TV and the remote must be on the **same network**.

## Pair

On the remote's [web page](Web-Page) › **Android TV** › **+ Add Android TV**:

1. Astrion **searches your network**. Pick your TV, or type its **IP address** if it isn't listed (some routers block the search).
2. A **6-character code** (digits and letters A–F) appears on the TV: type it and click **Pair**. Give it a name (e.g. *Living room*).

The first pairing takes a few extra seconds: the remote creates its own key, then reuses it for every TV.

The list then shows the TV, its entity (`media_player.androidtv_living_room`) and its state: **● on**, **● off**, **○ not reachable**, or **⚠ pair it again**.

## What you get

Each paired TV becomes **two entities** that Astrion answers itself, named like Home Assistant's *Android TV Remote* integration:

| Entity | |
| :--- | :--- |
| `media_player.androidtv_<name>` | On / off, **current app** (`app_id`, `app_name`, also as `source`), volume level and mute, a `source_list` of common apps |
| `remote.androidtv_<name>` | `remote.send_command` with Android key names |

They're added to the device catalogue automatically, so the builder offers them everywhere:

| Where | |
| :--- | :--- |
| **[TV remote card](Card-Remote)** (`tv_remote`) | Pick `remote.androidtv_…`: D-pad, back, home, menu, volume, power and app buttons work as is. The now-playing strip shows the app in front with its icon |
| **Media player card** | State, volume, mute |
| **Source select card** | Launch an app |
| **[Hotkeys](Hotkeys)** | Action *Device: a key or an app*: pick the TV, then a key (e.g. `CHANNEL_UP` on the CH+ key, repeated while held) or an app to open |
| **[Activities](Activities)** | Section **Android TV (network)** in the wizard: turned on when the Activity starts, off when it ends, can open an app |

> **Title and cover need the [Astrion TV Helper](#astrion-tv-helper-title-cover-any-app).** The protocol only says which app is in front, not what it plays (the Google TV app doesn't show it either). Without the helper, give each app an icon in the TV remote card: the now-playing strip shows it.

### Keys (`remote.send_command`)

Android key names, with or without `KEYCODE_`: `DPAD_UP`, `DPAD_DOWN`, `DPAD_LEFT`, `DPAD_RIGHT`, `DPAD_CENTER`, `BACK`, `HOME`, `MENU`, `POWER`, `VOLUME_UP`, `VOLUME_DOWN`, `VOLUME_MUTE`, `MEDIA_PLAY_PAUSE`, `MEDIA_NEXT`, `MEDIA_PREVIOUS`, `MEDIA_REWIND`, `MEDIA_FAST_FORWARD`, `CHANNEL_UP`, `CHANNEL_DOWN`, `SEARCH`, `SETTINGS`, `TV_INPUT`, `0`–`9`… Shortcuts: `UP`, `DOWN`, `LEFT`, `RIGHT`, `OK`/`SELECT`, `PLAY_PAUSE`, `PLAY`, `PAUSE`, `NEXT`, `PREVIOUS`. A number sends that key code.

- `MUTE` mutes the **sound** (like `VOLUME_MUTE`). For the microphone key, send `91`.
- `num_repeats` (up to 20) repeats the command.
- `hold_secs` greater than 0 makes a **long press** (what it does depends on the TV and the key).

```json
{ "service": "remote.send_command", "entity_id": "remote.androidtv_living_room", "data": { "command": "CHANNEL_UP" } }
```

### Apps

`media_player.select_source` or `media_player.play_media` (`media_content_type: app`) with an **app name** from the list or an **Android package name**:

```json
{ "service": "media_player.select_source", "entity_id": "media_player.androidtv_living_room", "data": { "source": "Netflix" } }
```

Known names: Netflix, YouTube, Prime Video, Disney+, Max, Apple TV, Paramount+, Plex, Kodi, Spotify, YouTube Music, Twitch, myCANAL, Molotov, france.tv, Stan, DAZN, Crunchyroll, GeForce NOW, YouTube Kids. Any other app: use its package name (e.g. `org.videolan.vlc`), as shown in its Play Store link (`?id=…`). A link (`https://…`) opens in the app that handles it.

> **Since August 2026**, a Google Play Store update makes many TVs refuse to open an app by its package name. YouTube, Netflix, Prime Video, Disney+, Plex, Twitch and myCANAL are opened through their deep link, which still works. For other apps, use the app's deep link: see [Finding an app's deep link](#finding-an-apps-deep-link).

The protocol can't list installed apps, so `source_list` is this fixed list.

### Power

- **turn_on** sends Power only if the TV is off (when its state is unknown, it sends Wake-up, which never switches it off).
- **turn_off** sends Power only if the TV is on.
- The TV remote card's power button sends `POWER`: a toggle.

## Astrion TV Helper: title, cover, any app

A small free app to install **on the TV itself**. With it, the TV's `media_player` gets:

- **what's playing**: title, artist or episode, cover, duration and position, *playing* / *paused*, for every app that shares it with Android (Plex, Netflix, YouTube, Spotify… myCANAL only shares playing / paused);
- **any app opens**, even the ones without a deep link: the helper starts them on the TV itself;
- **seeking** (`media_player.media_seek`), e.g. from the media player card's progress bar.

Cards, the dock clock and Activities use it with no other setting.

### Install

1. Download **`astrion-tv-helper.apk`** from the [tv-helper release](https://github.com/dckiller51/astrion-custom-dashboard/releases/tag/tv-helper).
2. On the TV: *Settings › Device Preferences › Developer options*, turn on **Network debugging** (on a SHIELD; elsewhere *USB debugging* + *ADB over network*). The TV shows its address, e.g. `192.168.2.18:5555`.
3. On a computer with [ADB](https://developer.android.com/tools/releases/platform-tools), using that address:

   ```bash
   adb connect 192.168.2.18:5555
   adb install astrion-tv-helper.apk
   adb shell cmd notification allow_listener com.custom.astrion.tvhelper/com.custom.astrion.tvhelper.MediaListener
   adb shell appops set com.custom.astrion.tvhelper SYSTEM_ALERT_WINDOW allow
   ```

   Accept the *Allow debugging?* prompt on the TV the first time. The third line lets the helper read what's playing (Android calls it *notification access*; the helper never reads notifications), the fourth lets it open apps.
4. Open **Astrion TV Helper** from the TV's apps: it shows a **6-character code** and two ✓.
5. On the remote's [web page](Web-Page) › **Android TV**, click **+ Helper** next to the TV and type the code. The list then shows *● helper*.

You can turn *Network debugging* off again afterwards. The helper starts by itself with the TV; it only runs a small local web server (port 6470), which answers only a remote that has its code.

### Troubleshooting the helper

| Symptom | Check |
| :--- | :--- |
| *Helper not linked: no Astrion TV Helper at …* | Is the helper installed, and opened once? Same network as the remote? |
| *⚠ helper code refused* | The helper was reinstalled (new code): click **Helper…** and type the new code. |
| *○ helper not reachable* | The TV is off or asleep; the remote retries by itself. |
| No title for an app | That app doesn't share it with Android. With ADB: `adb shell dumpsys media_session` while it plays: `metadata: null` means it shares nothing. |
| ✗ on the helper's screen | Run the matching ADB line from step 3 again (after a TV reset, for example). |

### A Xiaomi TV or box that won't wake: Bluetooth wake (1.6.0)

Xiaomi TVs and boxes with a MediaTek Bluetooth chip turn their Wi-Fi off in deep standby: nothing on the network reaches them, but their Bluetooth still listens for **their own remote**. An **ESP32** can send that remote's wake signal: [esphome-xiaomi-ble-wake](https://github.com/dckiller51/esphome-xiaomi-ble-wake).

1. Flash an ESP32 (ESP32, ESP32-C3, ESP32-S3, M5Stack Atom Lite…) from the browser: **[the installer](https://dckiller51.github.io/esphome-xiaomi-ble-wake/)**, no ESPHome needed. Give it your Wi-Fi, then on its page the **TV address** and the **Remote address** ([how to find them](https://github.com/dckiller51/esphome-xiaomi-ble-wake#find-the-two-addresses)). Place it near the TV.
2. On the remote's web page › **Android TV**, next to the TV: **Bluetooth wake** › the ESP32's address (its IP, or `xiaomi-ble-wake-xxxxxx.local`).
3. Turn the TV off with its remote, wait 5 minutes, press Power on the Astrion: the ESP32 wakes the TV, Astrion waits for it on the network (up to 20 s), then sends the rest (an app to open, keys).

The log (`AndroidTv`) says *Bluetooth wake sent by the ESP32 …* then *on after … ms*. A TV already on is left alone: Power turns it off as usual. No Home Assistant, no TV Helper needed.

Once awake, the TV may show *bring the remote closer* for a few seconds: it took the ESP32 for its remote. Harmless.

Will it work with yours? In the TV's bug report (`adb bugreport`), the kernel log shows `woble` and `rc list is <address>`: same mechanism. Tested on a Xiaomi Mi TV (MiTV-MSSP2, Android 9).

### A box the remote can't wake (Xiaomi Mi Box S…)

Some boxes fall into a deep sleep in standby: the network goes down, Bluetooth only answers their own remote, and there's no HDMI-CEC to fall back on. With **helper 1.1.2**, open the helper on the TV and choose **Stay reachable in standby**:

- the screen still turns off, but the box keeps its processor and Wi-Fi up, so the helper and the Android TV protocol still answer;
- **On** (Home Assistant's `turn_on`, an Activity, the TV remote card's power key) then goes through the helper: if the box doesn't answer, the remote sends it **Wake-on-LAN** packets, every 250 ms until the helper answers (to the box's MAC address: read when pairing, or typed with **Wake-on-LAN** next to the TV on the web page: its **Wi-Fi** MAC for a box on Wi-Fi, under *Settings › System › About › Status*), waits for the helper to come up (up to 10 s), and the helper turns the screen on as its own remote would. The power key only does this while the screen is off: pressed with the screen on, it turns the TV off as usual;
- it starts again by itself when the box restarts.

**Google TV (Android 12 and later): set the box's energy mode first.** *Settings › System › Energy › Energy modes* (or *Power & energy*): choose the mode that keeps the connection (*High* / *Standard*, *Connexion permanente* in French), not *Low* or *Optimized*. The saving modes cut the network in standby, so neither the protocol nor the helper can reach the box. Some firmwares (the Mi Box S) still force a deep sleep in that mode: then Wake-on-LAN and the helper do the waking. With ADB: `adb shell cmd power set-low-power-standby-enabled false`. On Android 14, also allow the helper to turn the screen on: `adb shell appops set com.custom.astrion.tvhelper TURN_SCREEN_ON allow`. The helper's *open apps* permission (`adb shell appops set com.custom.astrion.tvhelper SYSTEM_ALERT_WINDOW allow`, step 3 above) is **required** for waking: on the Mi Box S, only the helper's invisible wake screen turns the display on, and Android only lets it open with that permission.

**Helper 1.1.2: the wake channel.** A Mi Box S woken by Wake-on-LAN is only up for about a second: too short to accept a new connection. So while the box is awake, the remote opens a second connection to the helper (port 6471) and keeps it through the box's sleep; Power sends one line on it, read as soon as the box wakes. The badge must have shown *● helper* at least once after the box was on, for the channel to open.

Some boxes (the Mi Box S) ignore the option and sleep deeply anyway (their logs say *force Ignore Wakelock, and enter suspend*): Wake-on-LAN still brings them up for a few seconds, which is all the helper needs. The protocol's own POWER key only lights their LED: their remote is a real Bluetooth key, the remote's isn't taken as one.

If the helper's screen shows an `adb … deviceidle whitelist` line, run it once: Android's battery savings would otherwise cut the Wi-Fi anyway. The box uses a little more power in standby (about 1–2 W). A box that is unplugged or fully shut down can't be woken.

## Rename or remove

- **✎** renames it. The entity id is kept, so your cards keep working.
- **✕** removes it. Cards using it stop working until you pair again.

Pairing the same TV again (after a reset, for instance) keeps its entity id.

## Troubleshooting

| Symptom | Check |
| :--- | :--- |
| "No Android TV found" | Is the TV on and on the same network (same VLAN, no client isolation)? Search again, or **type its IP** (TV › Settings › Network). |
| No code on the TV | The TV must be awake. On a SHIELD, wake it first. Try again from the list. |
| "Wrong code" | Check the letters: only 0–9 and A–F. Codes expire when the pairing screen closes: start over and type the new one right away. |
| *⚠ pair it again* | The TV forgot the remote (reset, or *Settings › Remotes & Accessories* cleared). Pair it again: the entity id stays. |
| *○ not reachable* | The TV is off the network, or its IP changed. Astrion looks for it again on the network by itself every few failed tries. A fixed IP (DHCP reservation) on your router avoids it. |
| An app doesn't open, and the remote reconnects (keys work) | Since a Google Play Store update (August 2026), many Android TVs refuse the generic way of opening an app (`market://launch?id=…`), for every remote, Home Assistant's included. Astrion uses the app's **deep link** instead for YouTube, Netflix, Prime Video, Disney+, Plex, Twitch and myCANAL. For another app, put its deep link (`https://…` or `app://…`) in the card's or hotkey's app field instead of the package name: see below. |
| Opening an app does nothing and the log says *doesn't offer app launches* | The TV doesn't offer app launches to remotes; the log (`AndroidTv`) says *doesn't offer app launches*. On the TV: *Settings › Apps › See all apps › Show system apps › Android TV Remote Service › Clear data*, then pair it again on the remote's web page (the entity id stays). |
| A key does nothing | Some keys depend on the TV and the app in front. Try the `KEYCODE_` number instead. |

## Finding an app's deep link

With ADB (TV › Developer options › Network debugging):

```bash
adb connect <TV IP>:5555
adb shell dumpsys package <package> | findstr /i "scheme"
```

(`grep -i scheme` instead of `findstr` on macOS/Linux.) Each `Scheme: "xxx"` is a candidate: try it with `adb shell am start -a android.intent.action.VIEW -d "xxx://"`. If the app opens, `xxx://` is the link to use. If it says *unable to resolve Intent*, the scheme needs an address: show its block with `adb shell dumpsys package <package> | Select-String -Context 10,6 <scheme>` (PowerShell) and build the link from its `Authority` and `Path` lines, e.g. myCANAL's `mycanaltvlauncher://com.canal.android.canal/startapp`.

## How it works

Astrion speaks the **Android TV Remote v2** protocol (the one the Google TV app uses) over your network, on ports 6466 and 6467, encrypted (TLS). Pairing exchanges certificates: after that, only this remote's key can control the TV, and Astrion only accepts that TV's certificate. Nothing goes through the internet.
