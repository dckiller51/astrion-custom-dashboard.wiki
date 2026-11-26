Can't find your answer? Ask on [GitHub issues](https://github.com/dckiller51/astrion-custom-dashboard/issues) or on [Discord](https://discord.gg/jqsSAAXSxB). Please include the version (Settings › About) and the logs (`http://<remote-ip>:8080/logs`, or Settings › About › **Save the log on the remote** when the web page doesn't answer).

## Getting started

**How do I open the Settings?**
**Hold the Menu key.** The remote does it by itself when no hotkey of yours opens Settings. You can pick another key in builder › *1. Hotkeys* › action **Open overlay › Settings**. Swiping down from the top opens *Active Activities* instead. See [Settings](Settings).

**What's the remote's address?**
Remote: on a new remote (starter page) or when Home Assistant can't be reached, the **banner at the top** shows it; otherwise **Settings › Connections** (IP address) or **Settings › Web configuration**. Otherwise look in your router's device list. Then open `http://<ip>:8080`. Give the remote a fixed IP in your router.

**Do I need Home Assistant?**
No. Harmony, the built-in IR blaster, IR extenders and Apple TV all work without it. Home Assistant adds every other kind of device.

**Can I go back to the original remote software?**
Yes: `adb uninstall com.custom.astrion` or the Windows `uninstall.bat`. See [Installation](Installation#going-back-to-the-stock-remote).

**Does it run on the Astrion HA100 Pro?**
It's being prepared (1.6.4): the same app for both remotes, as the Pro has the same screen, keys and IR blaster. On the Pro (Android 12), the remote keeps its files in its own folder, `/sdcard/Android/data/com.custom.astrion/files/astrion`, instead of `/sdcard/astrion`: use the web page for the dashboard, icons and backups (`adb push` reaches that folder too). It also asks once to be left out of battery optimisation, so it stays connected while the screen is off. Not tested on a Pro yet: tell us how it goes.

## Home Assistant

**"Auth failed — check token"**
The token was revoked or mistyped. Create a new long-lived token and paste it on the web page. See [Home Assistant](Home-Assistant).

**Stuck on "Connecting…"**
Check the URL (http vs https, port `8123`) and that the remote can reach it. Try the IP instead of a hostname.

**My "Home Assistant event" hotkeys do nothing**
The token must belong to an **administrator**. With the [integration](HA-Integration), you can use `astrion_event` (via the webhook) instead.

**Values are a second behind when the screen comes on**
That's the battery-saving quiet mode catching up. See [Standby & battery](Standby-and-Battery).

## Battery & screen

**The battery drains fast at night**
Turn on the integration's **push webhook**, leave **Keep Wi-Fi awake** off, keep quiet mode on. See [Standby & battery](Standby-and-Battery#recommended-setup).

**The screen turns on by itself**
That's *wake on motion* (picking it up wakes it), during the first minutes after it goes off. Shorten it or set it to *Off* in builder › *5. Standby & battery*. It never wakes this way on the dock.

**The first key press with the screen off does nothing**
Android uses it to wake the screen and doesn't pass it on. Pick the remote up first: motion wake lights it in about half a second. See [Standby & battery](Standby-and-Battery#the-key-that-wakes-the-screen-does-nothing).

**The screen never turns off**
Set a **Screen timeout** (Settings › Display, or builder › *5. Standby & battery*). It needs the "Modify system settings" permission: allow it when asked.

**What does the remote show on its charger?**
Your choice: battery, a night clock, or the dashboard. See [Dock screen](Dock-Screen).

## Dashboard & builder

**I deleted a card / broke my dashboard**
Restore your last backup: web page › **Backup & restore**. Download a full backup before big changes, and always before updating the firmware.

**The builder shows example data, not my entities**
Open the builder **from the remote** (`http://<remote-ip>:8080/builder/`), not a saved copy, and check that Home Assistant is connected.

**I renamed an entity in Home Assistant and the builder still shows the old name**
The builder re-reads every entity from Home Assistant when it opens; if it's already open, click **🔄** above the preview. Cards still pointing at the old entity ID must be edited to the new one.

**My changes to a grid weren't saved**
In a scene or button grid, click **+ Add … to this card** for each scene or button, then **Save changes**, then **Save to device**. **Save changes** offers to add a forgotten one.

**A page doesn't appear when I swipe**
It's probably set to *Hide unless this Activity is running* (page settings ⚙). See [Builder](Builder#page-settings-).

**My language isn't available**
Help translate! See [Translating Astrion](Translations).

## Activities & devices

**A device turns off when I switch Activities**
Uncheck *Power off when another Activity takes the room* for that device, or add it to both Activities: shared devices are left alone. See [Activities](Activities#switching-between-activities).

**Things got out of sync (TV off but Astrion thinks it's on)**
*Active Activities* (swipe down) › **Help** on the Activity › correct the devices › **Fix**.

**IR commands don't work**
Point the remote at the device (line of sight), or use an [IR extender](IR-Extenders). For hand-pasted codes, only *learned* Pronto codes (type `0000`) work.

**The Apple TV shows "not reachable"**
Make sure it's awake and on the same network. Re-pair if you reset it. See [Apple TV](Apple-TV).

## Updates

**How do I update?**
Two taps from Settings or the builder, no cable. See [Updates & beta](Updates-and-Beta).

**What is the beta?**
A separate app with the newest changes, installed next to the official one. See [Updates & beta](Updates-and-Beta#the-beta).
