# adb over Wi-Fi & Wi-Fi latency (advanced)

Two optional system tweaks for the HA100, installed once with adb:

- **adb over Wi-Fi at every boot**, so you no longer need the USB cable to install an update or take a log. Only **your computer** can use it.
- **Wi-Fi power save off**: the remote answers much faster on the network. On a test remote, ping went from **40–50 ms to 11 ms**. Home Assistant, Apple TV, Android TV and the web page all feel quicker.

They are **not** part of the app: they are small system files. Everything here can be undone, see [Remove](#remove).

> ⚠️ **Advanced.** You need adb and a few commands. If something looks different from what is described here, stop and ask on Discord.

## Why the app can't do it itself

- The Wi-Fi **power save** is a setting of the Wi-Fi chip's driver. Only root can change it, and the app isn't root. The **Keep Wi-Fi awake** switch in [Settings](Settings) only asks Android not to sleep the Wi-Fi: it **doesn't** turn this power save off. The driver also turns it back on at every reboot.
- **adb over Wi-Fi** (`adb tcpip 5555`) is lost at every reboot on this firmware.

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

**Step 2.** Copy the files to the remote:

```sh
adb push device /data/local/tmp/astrion-device
```

**Step 3.** Install, with your computer's IP (here `192.168.1.20`):

```sh
adb shell sh /data/local/tmp/astrion-device/install.sh --adb-allow 192.168.1.20
```

It ends with `Installed:` and what it set up. Several computers: repeat `--adb-allow`, e.g. `--adb-allow 192.168.1.20 --adb-allow 192.168.1.35`.

Only one of the two tweaks:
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

## Bonus: two app commands (no system change)

With adb connected:

```sh
adb shell cmd package compile -m speed -f com.custom.astrion
adb shell dumpsys deviceidle whitelist +com.custom.astrion
```

- The first **compiles the app ahead of time**: it can start and scroll more smoothly. Run it again after each app update.
- The second keeps Android's battery saver (**Doze**) from pausing the app's connections during long sleeps. It may use a little more battery. Undo with `adb shell dumpsys deviceidle whitelist -com.custom.astrion`.

## Credits

The boot service follows the layout of [baes-cloud/astrion-dashboard](https://github.com/baes-cloud/astrion-dashboard)'s device hooks (MIT), rewritten for Astrion custom.
