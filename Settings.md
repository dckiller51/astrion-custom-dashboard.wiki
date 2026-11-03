The remote's own **Settings** panel: brightness, screen timeout, Wi-Fi, language, version… everything you adjust **on the remote itself**. The dashboard is set up in the [builder](Builder).

---

## 📸 Preview

<table>
  <tr>
    <td align="center"><img src="images/settings_panel/settings_panel_default.png" width="250" alt="Settings panel" /><br><em>Settings panel</em></td>
    <td align="center"><img src="images/settings_panel/settings_panel_display_options.png" width="250" alt="Settings, Display options" /><br><em>Display</em></td>
  </tr>
  <tr>
    <td align="center"><img src="images/settings_panel/settings_panel_select_language.png" width="250" alt="Settings, choosing the language" /><br><em>Language</em></td>
    <td align="center"><img src="images/settings_panel/settings_panel_android_system.png" width="250" alt="Settings, Android system" /><br><em>Android system</em></td>
  </tr>
</table>

---

## Opening it

**Hold the Menu key** (long press on MAIN). This works out of the box: as long as no hotkey of your dashboard opens Settings and Menu's long press isn't used for something else, the remote binds it by itself.

You can also choose another key: builder › **1. Hotkeys** › Action **Open overlay** › **Settings** (see [Hotkeys](Hotkeys)). Once a hotkey opens Settings, the automatic Menu long press is no longer added.

> Swiping down from the top of the screen opens **Active Activities**, not Settings.

Close it with **✕**, the **Back** key, or by tapping outside a group.

## The groups

The panel shows a short summary next to each group. Tap one to open it.

### Display

- **Brightness**: the screen brightness slider.
- **Screen timeout**: *System*, 15 s, 30 s, 1 min, 2 min or 5 min. Anything but *System* is saved in the remote's `dashboard.json` and kept by the app, even if something else changes Android's setting.
- **Wake on motion**: picking the remote up turns the screen on. How long after the screen goes off this works is set in builder › [Standby & battery](Standby-and-Battery).
- **Dock screen**: what the remote shows on its charger (*Charging*, *Clock* or *Dashboard*), see [Dock screen](Dock-Screen).

> Brightness and screen timeout need Android's **"Modify system settings"** permission. The first time, the remote opens Android's page for it: allow **Astrion Custom** and come back. You can also grant it once over adb, see [Installation](Installation).

### Connections

- **Home Assistant** status, and **Reconnect now**.
- **Wi-Fi network**: opens Android's Wi-Fi settings.
- **IP address** of the remote.
- **Keep Wi-Fi awake**: *off by default*. Turn it on only if Home Assistant sometimes can't reach the remote while its screen is off. It costs battery, because Wi-Fi never goes into power save.

### Web configuration

- **Local config server**: turns the remote's [web page](Web-Page) on or off. Turning it off also disables the builder, icon uploads and backups. Turn it back on here to reconfigure.
- Shows the address, e.g. `http://192.168.1.50:8080`, and a **QR code** of it *(since 1.4.3)*: scan it with your phone's camera to open the web page without typing anything.
- **Password** *(since 1.4.6)*: type one (at least 4 characters) and **Save**. From then on, the browser asks for it on the web page, the builder and the backups (any user name, only the password counts), and the [Home Assistant integration](HA-Integration#password) needs it too. **Change** it by typing a new one, or **Remove the password**. Forgot it? Remove it here and set a new one: only someone holding the remote can.

### Sound & touch

- **Tap feedback**: a short tick on taps and key presses.
- **Test "Find my remote"**: rings it the way Home Assistant would. Touch the screen or press a key to stop.

### Language

*System*, English, Français, Deutsch, Italiano or Español. The app restarts to apply it.

### About

- **Name of this remote**: used by Home Assistant and its events to tell your remotes apart (see [Several remotes](Multiple-Remotes)).
- **Remote ID**, **Version**, **Channel** (official or beta) and **Update**.
- **Device**, **Battery**, **IP address**, **Package**, **Project** link.
- **Logs**: where to download them (`http://<remote-ip>:8080/logs`).
- **Save the log on the remote**: writes the log to `astrion/logs/` on the remote (the last 5 are kept), for when the web page doesn't answer. Get the file over USB or with a file manager. The log also starts with the network as the remote sees it: Wi-Fi signal, speed and band, IP, gateway, DNS, and whether Android sees internet.
- **Reload dashboard**: re-reads `dashboard.json`.
- **Restart the app**: it saves the log to `astrion/logs/` first, so a problem that made you restart can still be looked at.

### Android system

Opens Android's own settings.

## Update available

When a new version is out, a line at the top of Settings says so (*Update available: v1.x.y*). Tap it to install: the line shows the download's progress (*Downloading the update… 42%*), then Android's install screen opens. Tap **once**: more taps are ignored while it downloads *(since 1.4.1; before, several taps could give "App not installed")*. Beta users see *Beta available*. See [Updates & beta](Updates-and-Beta).
