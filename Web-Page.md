Every remote runs a small web server. Open **`http://<remote-ip>:8080`** from any browser on the same network (computer, phone or tablet). It is where you connect the remote to your devices, manage its files and open the [builder](Builder).

> Don't know the IP? See [Installation › step 5](Installation#5-open-the-remotes-web-page). Give the remote a fixed IP in your router so the address never changes.

The page follows your browser's language (English, French, German, Italian, Spanish).

> 🔒 **Password**: without one, any device on your network can open this page, read the Home Assistant address and change the remote's settings. Set one on the remote in [Settings › Web configuration](Settings#web-configuration): the browser then asks for it (any user name). The remote never sends back the Home Assistant token or the Apple TV pairing keys once saved, password or not: the token field shows *Saved on the remote*, leave it empty to keep it.

## Home

The top shows **this remote's name**, with **Rename** next to it. The name is what Home Assistant and its events use to tell your remotes apart (see [Several remotes](Multiple-Remotes)).

Below, one tile per kind of device, each with a count (e.g. *3 devices*, *1 hub*):

| Tile | What you set up there |
| :--- | :--- |
| **Home Assistant** | The connection (URL, token, optional webhook), then a catalogue of named HA entities |
| **Harmony** | Your Harmony hub(s), and an alias for any Harmony command |
| **IR Devices** | Devices controlled with the remote's own IR blaster |
| **IR Extenders** | Network IR blasters, for devices the remote can't see |
| **Direct devices** | Devices the remote controls itself over the network, without Home Assistant, one tab per kind: **TV & box** (Apple TV, Android TV), **Players** (Zidoo, Eversolo, a PC with Playnite), **Audio** (Denon / Marantz, Spotify, Sonos) and **Lighting** (Philips Hue) |
| **Weather** | Your town, for the built-in weather without Home Assistant |
| **Plex server** | Your Plex server and its token, for every [Plex card](Card-Plex) without its own: the token stays off `dashboard.json`. Also where what's playing gets its synopsis and poster: Plex first, Plex only or [TMDB](TMDB) only |
| **Films & series (TMDB)** | Your TMDB token: poster, year, rating and synopsis of what your players play ([TMDB](TMDB)) |
| **TV guide** | An XMLTV guide downloaded every day: one entity per channel (now and next), and the synopsis of what's playing live ([TV guide](TV-Guide)) |

At the bottom: **Updates** · **Backup & restore** · **IR database** · **Icons** · **Find my remote** · **Screenshots** · **Dashboard builder**. A newer version is pointed out under the title (*⬆️ … available*).

## Home Assistant

1. **Connection settings**:
   - **URL**: e.g. `http://192.168.1.10:8123` (or your https address);
   - **Long-lived access token**: create it in Home Assistant › your profile › *Security*. Once saved, the page doesn't show it again: leave the field empty to keep it, type a new one to replace it;
   - **Webhook id** (optional): lets the remote **push** its battery, button events and state to Home Assistant instantly instead of being polled. Use the id given by the [Home Assistant integration](HA-Integration).
2. **+ Add device**: pick a type (light, switch, cover, climate, media player, camera, fan, vacuum, weather, select), choose the entity, give it a name.

   These named devices are what the builder offers in each card's entity picker, so you choose "Living room TV" instead of typing `media_player.lg_oled_65`.

> Saving the connection makes the remote reconnect. Paired Apple TVs and Android TVs, and Zidoo players, are added to this catalogue automatically as media players.

## Harmony

- **+ Add hub**: name, IP address, and **Auto-detect ID** to fill the hub id from the IP.
- Click a hub to browse its **devices and commands**. You can give any command an **alias**, e.g. when a device only has *Select* and you want it called *OK*. The alias is shown everywhere you pick a command (tiles, hotkeys, Activities). What's sent to the hub doesn't change.

See [Harmony Hub](Harmony).

## IR Devices

One entry per physical device (TV, amp, projector…), with its IR commands. Two ways to fill it:

- **Paste Pronto codes by hand**: one command at a time (`power`, `hdmi1`, `volume_up`…).
- **Reference the IR database**: pick *category › brand › model* from the files on the remote (see [IR database](#ir-database) below).

**Where should commands be sent from?** Either the remote's own IR blaster, or an [IR extender](IR-Extenders). Only IR-database devices can use an extender for now.

See [IR devices & IR database](IR-Devices).

## IR Extenders

Network IR blasters ([astrion-ir-extender](https://github.com/dckiller51/astrion-ir-extender)) for a closed cabinet or another room. Enter a name, the IP or hostname, and the **MAC address** (shown on the extender's own web page). The MAC keeps its identity stable, so you can rename it or change its IP without breaking the devices that use it.

## Direct devices

 Apple TV, Android TV and Zidoo / Eversolo now share one view, one tab per kind of device; the tab chosen last opens again. Each device shows an icon for its kind; a Zidoo or Eversolo also shows its model and a **Video player** or **Audio streamer** badge (an Eversolo is recognised by its model, DMP-…).

### Apple TV

**+ Add Apple TV** searches your network:

1. Pick the Apple TV and enter the **4-digit code** shown on the TV.
2. Optionally pair a second time for **Now Playing info** (title, artwork, position). The TV shows a second code.

Each Apple TV becomes a `media_player.appletv_…` entity that cards, hotkeys and Activities can use, without Home Assistant. See [Apple TV (direct)](Apple-TV).

### Android TV

**+ Add Android TV** searches your network, or takes the TV's IP address:

1. Pick the TV (or type its IP) and enter the **6-character code** shown on the TV.
2. Give it a name.

Each TV becomes a `media_player.androidtv_…` and a `remote.androidtv_…` entity that the TV remote card, other cards, hotkeys and Activities can use, without Home Assistant. See [Android TV (direct)](Android-TV).

### Zidoo / Eversolo

 **+ Add Zidoo / Eversolo**: turn the player on, type its **IP address** and a name, then **Add**. No code to type: the remote asks the player for its model and MAC address.

Each player becomes a `media_player.zidoo_…` and a `remote.zidoo_…` entity that the TV remote card, other cards, hotkeys and Activities can use, without Home Assistant. See [Zidoo (direct)](Zidoo-and-Eversolo).

### PC with Playnite

**Players** › **+ Add a PC (Playnite)**: the PC's IP address and the code the Astrion Custom Dashboard extension shows in Playnite. The PC becomes `media_player.playnite_…`: the game running, your games as sources, Wake-on-LAN. See [PC with Playnite](Playnite).

### Spotify

 **Audio** › **+ Add Spotify account**: your own Spotify app's Client ID, **Sign in to Spotify**, then paste the address Spotify lands on. The account becomes `media_player.spotify_…`, for the media player and media remote cards, without Home Assistant. See [Spotify (direct)](Spotify).

### Sonos

 **Audio** › **+ Add Sonos speakers**: the remote finds your speakers on the network (or through one speaker's IP address); tick the ones to add. Each becomes `media_player.sonos_…`: what plays, volume, the TV, line-in and your Sonos favourites as sources, grouping for the speaker group card, without Home Assistant. See [Sonos (direct)](Sonos).

### Philips Hue

 **Lighting** › **+ Add Hue bridge**: **Find the bridge** (or type its IP address), press the round button on top of the bridge, then **Pair** within 30 seconds.

Its lights, plugs, rooms, zones and scenes become `light.hue_…` and `scene.hue_…` entities that the light card, buttons, scene tiles, hotkeys and Activities can use, without Home Assistant. See [Philips Hue (direct)](Philips-Hue).

## Weather

The remote can fetch the weather itself from [Open-Meteo](https://open-meteo.com), with no Home Assistant and no account. Type your town or postcode, **Search**, pick it in the list: it's saved right away. Choose the forecast (**Automatic**, 7 days, or **Météo-France**, 4 days) and °C or °F.

The remote then publishes `weather.astrion`: in the builder, pick **Built-in weather** in a [clock & weather card](Card-ClockWeather#-weather-without-home-assistant) or the [dock screen](Dock-Screen).

## Backup and restore

Open **Backup & restore**:

- **Full backup of the remote**: one `.zip` with **everything** on the remote: the Home Assistant connection (address, token, webhook), Harmony hubs, IR extenders, Apple TV and Android TV pairings (no need to pair again), the remote's name and every setting, the Activities' device states, `dashboard.json`, icons, IR database and floor plan. Logs are left out. **Keep one before updating the firmware**: a reflash wipes the remote, and restoring this file brings it back as it was. It holds your Home Assistant token and pairing keys: keep it private.
- **Dashboard only**: `dashboard.json`, the pages, cards, hotkeys, Activities, theme and device catalogue.
- **Restore a backup**: pick a `.zip` (full backup: everything is replaced, then the app restarts) or a `dashboard.json` (the dashboard only).

> 💡 Download a backup before any big change. The remote also keeps every saved version: **Version history** opens the list in the [builder](Builder#undo-and-version-history).

The Home Assistant token and hub settings are only in the **full** backup, not in `dashboard.json`.

## IR database

Category / brand / model files for the IR device picker. Choose your device in the online [ir-database picker](https://dckiller51.github.io/astrion-ir-sniffer/), then upload the file here. The list shows which files are on the remote. Deleting one warns you if an IR device still uses it.

## Icons

Upload PNG (or JPEG/WebP) icons for your tiles and buttons: pick **several at once**, e.g. every channel logo for a set-top box. In the builder, click **Choose…** next to an icon field to use them. Deleting an icon warns you if `dashboard.json` still uses it. To delete **several**, tick them (or **Select all**) and click **Delete selected**: one confirmation for all. To **replace** an icon, upload a file with the same name: it overwrites the old one, and every card using it shows the new one.

**Import my direct devices' app icons** saves each [direct device](Home)'s app icons into its **own folder** (📁 *LG OLED 65B8*, 📁 *Apple TV Salon*…), listed below the others and in the builder's icon picker. An [LG TV](LG-TV) gives its apps' and inputs' icons itself; an [Apple TV](Apple-TV)'s are looked up on the App Store by the app (needs the internet). Zidoo, Eversolo and Android TV don't give theirs. The files are named after the apps, so the **Sources** pop-up shows them by itself; importing again replaces them.

## Find my remote

Rings the remote (ringtone, alarm or notification sound) at the volume and for the duration you choose, so you can find it by ear. **Stop** ends it early. It can also be triggered from Home Assistant, see [Find my remote](Find-My-Remote).

## Screenshots

Show on the remote what you want, then **Take a screenshot**: the picture of its screen shows up below, with **Download** and **Delete**; **Delete all** empties the list. Handy for a bug report, a forum post or the wiki.

- The remote keeps the **last 50**, in its own storage — not in backups.
- Only the app's own screen: a pop-up opened over it (Sources, a confirmation), the system bars or another app aren't in the picture.
- With the screen off (standby), there's nothing to capture: wake the remote first.

## Updates

The version installed, the official release and, with **Also the beta** ticked, the beta: **Install** when newer, **Reinstall** for the one installed. **🔬 Test build…** installs a build you were asked to try. See [Updates & beta](Updates-and-Beta).

## Logs

`http://<remote-ip>:8080/logs` downloads the app's recent log as a `.txt` file. Attach it to a bug report, no adb needed.
