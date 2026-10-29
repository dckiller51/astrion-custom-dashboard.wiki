# adb over Wi-Fi & Wi-Fi latency (advanced)

Optional system tweaks for the HA100, installed once with adb:

- **adb over Wi-Fi at every boot**, so you no longer need the USB cable to install an update or take a log. Only **your computer** can use it.
- **Wi-Fi power save off**: the remote answers much faster on the network. On a test remote, ping went from **40–50 ms to 11 ms**. Home Assistant, Apple TV, Android TV and the web page all feel quicker.
- **Wake keys** *(optional)*: with the screen off, the **first key press works** instead of only waking the screen. See [below](#wake-keys-the-first-press-works).

They are **not** part of the app: they are small system files. Everything here can be undone, see [Remove](#remove).

> ⚠️ **Advanced.** You need adb and a few commands. If something looks different from what is described here, stop and ask on Discord.

## Why the app can't do it itself

- The Wi-Fi **power save** is a setting of the Wi-Fi chip's driver. Only root can change it, and the app isn't root. The **Keep Wi-Fi awake** switch in [Settings](Settings) only asks Android not to sleep the Wi-Fi: it **doesn't** turn this power save off. The driver also turns it back on at every reboot.
- **adb over Wi-Fi** (`adb tcpip 5555`) is lost at every reboot on this firmware.
- With the screen off, **Android drops the key that wakes the screen** before any app sees it. Only a root service can read the keys before Android does.

The tweak adds a small service that runs at every boot (as root) and does both.

## Before you start

1. adb installed on your computer, and the remote connected **by USB** with USB debugging on. See [Installation, option B](Installation#option-b-adb-windows-macos-linux).
2. The `device` folder from the repository: download the source code of the release (**Source code (zip)** at the bottom of the [release page](https://github.com/dckiller51/astrion-custom-dashboard/releases)) and unzip it. Open a terminal **in the unzipped folder** (the one that contains `device`).
3. Your **computer's IP address** (the one adb will connect from):
   - Windows: `ipconfig` → "IPv4 Address" of your Wi-Fi or Ethernet adapter;
   - macOS: System Settings › Network, or `ipconfig getifaddr en0`;
   - Linux: `ip -4 addr`.

   Tip: give your computer a **fixed address** (DHCP reservation) in your router.
4. The **remote's IP address**: the address you use for its web page.

## Install

**Step 1.** Get root adb:

```sh
adb root
```

It should say `restarting adbd as root`. If it says `adbd cannot run as root in production builds`, your firmware doesn't allow it and this page can't be used.

**Step 2.** Copy the files to the remote (the first line removes an older copy):

```sh
adb shell rm -rf /data/local/tmp/astrion-device
adb push device /data/local/tmp/astrion-device
```

Always both lines: when the folder is already on the remote, `adb push` puts the new files in a `device` subfolder and the **old** scripts stay where `install.sh` is run from (then `unknown option` for a new option).

**Step 3.** Install, with your computer's IP (here `192.168.1.20`):

```sh
adb shell sh /data/local/tmp/astrion-device/install.sh --adb-allow 192.168.1.20
```

It ends with `Installed:` and what it set up. Several computers: repeat `--adb-allow`, e.g. `--adb-allow 192.168.1.20 --adb-allow 192.168.1.35`.

Add the wake keys: put `--wake-keys` at the end, e.g. `install.sh --adb-allow 192.168.1.20 --wake-keys`.

Only one of the tweaks:
- only the Wi-Fi power save: `install.sh --no-adb`
- only adb over Wi-Fi: `install.sh --no-wifi --adb-allow 192.168.1.20`

**Step 4.** Restart the remote:

```sh
adb reboot
```

**Step 5.** Wait until the dashboard is back (about a minute), **unplug the USB cable**, then:

```sh
adb connect 192.168.1.50:5555
adb devices
```

(with the remote's IP). It should show `192.168.1.50:5555  device`. 🎉

From now on, after each reboot: just `adb connect <remote IP>:5555`. Every adb command works as with the cable, e.g. `adb install -r astrion.apk`.

## Check it works

```sh
adb root
adb shell sh /data/local/tmp/astrion-device/status.sh
```

You should see:
- `Files`: three lines `ok`;
- `adb over Wi-Fi`: `service.adb.tcp.port 5555`, and the firewall with your computer's address then `DROP`;
- `Wi-Fi`: `power save  Power save: off`;
- `Log`: what the service did at boot. `power save was on, turned off` is normal after each boot or Wi-Fi reconnection: the service checks every 30 seconds.

To measure the difference, ping the remote from your computer for a minute (`ping -n 60 <remote IP>` on Windows, `ping -c 60 <remote IP>` elsewhere) with the screen on, then compare with the same test after `install.sh --no-wifi` and a reboot.

## Wake keys: the first press works

Without this tweak, a key pressed with the screen off **only wakes the screen**: Android uses it for that and never passes it on to Astrion, so you press twice. (Picking the remote up first also works: motion wake lights the screen before you press.)

With `--wake-keys`, the service watches the keys **before Android**. When a key is pressed while the screen is off, it waits for the screen to come on (a fraction of a second) and **sends the same key again**: Astrion gets it like a normal press. With the screen on, it does nothing, so a key is **never doubled**. The power key is left alone.

- Turn it on: run step 2 to 4 again with `--wake-keys` added.
- Turn it off: run them again without it.
- `status.sh` shows `Wake keys: replay on`, and the log a line `key … replayed after wake` each time it helps.

A held key is replayed as one short press.

**A key that only wakes the screen** *(since 1.4.2)*: add `--wake-only ok` to the install command (step 3), e.g. `install.sh --adb-allow 192.168.1.20 --wake-keys --wake-only ok`. With the screen off, **OK** then just turns the screen on, nothing is sent: handy to look at the dashboard (your lights…) while the TV page is shown. Every other key still acts on the first press: volume, channels… Any key can be chosen, by its name below; repeat `--wake-only` for several keys (e.g. `--wake-only ok --wake-only menu`). `status.sh` shows the wake-only keys.

| Key | Name | Linux code |
|---|---|---|
| Back | `back` | 158 |
| Home | `home` | 59 |
| Power | `power` | 60 |
| Volume + / − | `volume_up` / `volume_down` | 115 / 114 |
| Mute | `mute` | 113 |
| Page + / − | `page_up` / `page_down` | 104 / 109 |
| Up / Down | `up` / `down` | 103 / 108 |
| Left / Right | `left` / `right` | 105 / 106 |
| OK | `ok` | 353 |
| Microphone | `voice` | 61 |
| Menu | `menu` | 139 |
| The 4 shortcut keys (light, curtain, scene, AC) | `rewind` / `play` / `stop` / `fastforward` | 62 / 63 / 64 / 65 |
| Red / Green | `red` / `green` | 66 / 67 |
| Blue / Yellow | `blue` / `yellow` | 68 / 87 |

A key can also be given by its Linux code, as a number (`--wake-only 353`) or as shown by `adb shell getevent -q -c 2` when you press it (3rd column, e.g. `0161` → `--wake-only 0x161`).

## `adb connect` fails (timeout, error 10060)

The firewall doesn't know this computer. Most often: the **remote's** IP was given to `--adb-allow` instead of the **computer's** (`install.sh` refuses it). Plug the USB cable back in and run step 3 and 4 again with the computer's IP (Windows: `ipconfig`, "IPv4 Address"). USB adb always works.

## Change the allowed computers

Run step 2 to 4 again with the new list: `install.sh` replaces the previous settings.

## Safety

- **Why a firewall**: this firmware is a "userdebug" build. adb runs as root and asks no confirmation. Without a firewall, **anyone on your network could control the remote**. Only the computers you allowed can reach adb over Wi-Fi.
- When you allow an IP the remote has already seen, its **MAC address** is allowed too, so a new address from the router doesn't lock your computer out.
- **USB adb always works**, whatever happens: the firewall doesn't apply to it.
- Nothing existing is changed: the tweak only **adds** files. If Android can't read them, it ignores them and the remote boots normally.
- A **firmware reflash** removes the tweak: install it again afterwards.
- `--adb-open` turns adb over Wi-Fi on **without** firewall. Don't, unless your network is yours alone.

## Remove

With the USB cable (or over Wi-Fi):

```sh
adb root
adb shell sh /data/local/tmp/astrion-device/uninstall.sh
adb reboot
```

After the reboot, adb is USB-only again and the Wi-Fi power save is back to its default.

If `/data/local/tmp/astrion-device` is gone, run step 2 of the install first.

## Bonus: two optional adb commands

These two **don't install anything** on the remote: they only change two Android settings for the Astrion app. Type them on your computer, with adb connected (cable or Wi-Fi). Each one is independent: use one, both, or none.

**1. Make the app smoother**

```sh
adb shell cmd package compile -m speed -f com.custom.astrion
```

Android normally translates the app's code into processor code **bit by bit, while you use it**. This command translates **all of it now**, once. The app then starts faster and scrolls more smoothly on the HA100's small processor. It takes a minute and ends with `Success`.

An app update throws this translation away: **run it again after each update**.

**2. Keep the app connected during long sleeps**

```sh
adb shell dumpsys deviceidle whitelist +com.custom.astrion
```

After a long time with the screen off and not moving, Android goes into **Doze**: to save battery, it cuts the apps' network access and only lets them reconnect now and then. Astrion can then be slow to answer Home Assistant, or need a moment to reconnect when you pick the remote up. This command puts Astrion on Android's list of apps **Doze leaves alone**. It stays after a reboot.

It can use a little more battery at night. To undo it:

```sh
adb shell dumpsys deviceidle whitelist -com.custom.astrion
```

To check it: `adb shell dumpsys deviceidle whitelist` lists the apps on that list.

## Credits

The boot service follows the layout of [baes-cloud/astrion-dashboard](https://github.com/baes-cloud/astrion-dashboard)'s device hooks (MIT), rewritten for Astrion custom.
