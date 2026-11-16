Astrion can **drive a Zidoo media player or an Eversolo streamer directly** over your network, the way their own phone apps do: no Home Assistant, no pairing, no ADB. You get the remote keys, the apps, power, what the player is playing (title, cover, progress), and its library. Tested on a Zidoo Z9X and an Eversolo DMP-A6.

Works with Zidoo players that have Zidoo's **control center** (port 9529): Z9X / Z9X Pro, Z10 Pro, Z20 Pro, Z1000 Pro, UHD3000, UHD5000, UHD8000, NEO… Older ones (Z9S, X9S) answer too, but can't be turned on over the network.

**Eversolo** players (DMP-A6…) use the same control API: add one the same way, by its IP. What its built-in player or a streaming app (Apple Music, Qobuz…) plays shows with its cover, the official Apple Music app too, with its progress.

The player and the remote must be on the **same network**.

## Add it

On the remote's [web page](Web-Page) › **Direct devices** › **Players** › **+ Add Zidoo / Eversolo**:

1. Turn the player **on**.
2. Type its **IP address** (the Zidoo's or Eversolo's settings › Network, or your router's list of devices). Give it a name (e.g. *Living room*), or leave it empty to use the model's name.
3. Click **Add**. Astrion asks the player for its model and MAC address (for Wake-on-LAN): if it answers, it's added.

> Give the player a **fixed IP address** in your router: Astrion finds it by that address.

The list then shows the player, its entity (`media_player.zidoo_living_room`) and its state: **● on**, **▶ playing**, **❚❚ paused** or **○ off**.

## What you get

Each player becomes **two entities** that Astrion answers itself, shaped like the ones of the HACS *Zidoo* integration:

| Entity | |
| :--- | :--- |
| `media_player.zidoo_<name>` | **Off** (it doesn't answer: off or standby), **on**, **playing** or **paused**. While its own video or music player plays: title (the film or episode name when it's on the poster wall), artist and album, series / season / episode, progress, and the backdrop or album cover as `entity_picture` (an episode gets its series' backdrop, else its season's, else their posters). Its installed apps as `source_list` (an Eversolo's inputs first) |
| `remote.zidoo_<name>` | `remote.send_command` with the Zidoo's key names (`Key.PopMenu`, `Key.Subtitle`…) or Android key names (`DPAD_UP`, `BACK`…) |

They're added to the device catalogue automatically, so the builder offers them everywhere:

| Where | |
| :--- | :--- |
| **[TV remote card](Card-Remote)** (`tv_remote`) | Pick `remote.zidoo_…`: D-pad, back, home, menu, volume, power, play / pause and ±10 s work as is (Astrion translates the card's Android key names). App buttons: **This device's apps** in the builder fills them with the Zidoo's apps (Home Theater, Music Player, ZDMC…), and a new card gets them instead of Netflix & co. |
| **[Zidoo / Eversolo card](Card-Zidoo)** (`zidoo`, 1.5.1-beta) | Its own card: buttons that follow what plays — a film's subtitles, audio and chapters, music's queue, an Eversolo's input and output |
| **[Media player card](Card-MediaPlayer)** | State, title, cover, progress bar you can drag, play / pause, previous / next. **Browse** opens the Zidoo's [library](#library) |
| **[Source select card](Card-SourceSelect)** | Open one of its apps |
| **Buttons, [hotkeys](Hotkeys)** | Action *Call a service*: `remote.send_command` on `remote.zidoo_…` with a key (repeated while held, like IR) |
| **[Activities](Activities)** | Pick `media_player.zidoo_…` in the Home Assistant section: turned on when the Activity starts, off when it ends. The dock's *Now playing* follows it |

### Keys

Any of the Zidoo's own keys can be sent as is (`remote.send_command`, `command: Key.PopMenu`). The main ones:

| Zidoo key | Android name that also works |
| :--- | :--- |
| `Key.Up` / `Key.Down` / `Key.Left` / `Key.Right` / `Key.Ok` | `DPAD_UP` / `DPAD_DOWN` / `DPAD_LEFT` / `DPAD_RIGHT` / `DPAD_CENTER` |
| `Key.Back`, `Key.Home` | `BACK`, `HOME` |
| `Key.Menu`: the menu (answers during playback) | `MENU` |
| `Key.Info`: what's playing, the Info key of the Zidoo's remote | `INFO` |
| `Key.VolumeUp`, `Key.VolumeDown`, `Key.Mute` | `VOLUME_UP`, `VOLUME_DOWN`, `MUTE` |
| `Key.MediaPlay`, `Key.MediaPause`, `Key.MediaStop` | `MEDIA_PLAY`, `MEDIA_PAUSE`, `MEDIA_STOP` (`MEDIA_PLAY_PAUSE` follows what plays) |
| `Key.MediaPrev`, `Key.MediaNext`, `Key.MediaBackward`, `Key.MediaForward` | `MEDIA_PREVIOUS`, `MEDIA_NEXT`, `MEDIA_REWIND`, `MEDIA_FAST_FORWARD` |
| `Key.Subtitle`, `Key.Audio`, `Key.PopMenu`, `Key.Repeat`, `Key.Resolution` | `CAPTIONS`, `MEDIA_AUDIO_TRACK`, `MEDIA_TOP_MENU` |
| `Key.Number_0` … `Key.Number_9` | `0` … `9` |
| `Key.UserDefine_A` … `Key.UserDefine_D` | `PROG_RED`, `PROG_GREEN`, `PROG_YELLOW`, `PROG_BLUE` |
| `Key.PowerOn.Poweroff`, `Key.PowerOn.Standby`, `Key.PowerOn.Reboot` | `POWER` toggles (see below) |

### Eversolo: inputs, outputs, screen

 An Eversolo takes its own commands too (Eversolo's command list for the DMP-A6). The builder suggests them, with what they do, in the TV remote card's commands and in the hotkeys:

| Eversolo key | What it does |
| :--- | :--- |
| `Key.DAC.XMOS` / `Key.DAC.BT` / `Key.DAC.USB` / `Key.DAC.SPDIF` / `Key.DAC.COA` | Input: internal player / Bluetooth / USB-C / optical / coaxial |
| `Key.DAC.Switch` | Next input |
| `Key.OUT.XLR` / `Key.OUT.RCA` / `Key.OUT.XLRRCA` / `Key.OUT.HDMI` / `Key.OUT.SPDIF` / `Key.OUT.USB` | Output: XLR / RCA / both / HDMI / SPDIF / USB DAC |
| `Key.Screen.ON` / `Key.Screen.OFF` / `Key.Screen.Display` | Its screen on / off / next display |
| `Key.Repeat`, `Key.Info`, `Key.Reboot` | Playback mode, track information, restart |

**An Eversolo's repeat and shuffle** (1.5.8): while its own player plays, `media_player.zidoo_…` has `repeat` (`all` / `one` / `off`) and `shuffle`, and takes `media_player.repeat_set` / `shuffle_set` (the media player card's repeat and shuffle buttons): Astrion presses `Key.Repeat` as many times as it takes, the Eversolo going round *repeat the list → repeat the track → shuffle → play once*. An app it hosts (the official Apple Music) doesn't say its mode: no buttons then.

Its **inputs** are also in the **Sources** pop-up, before its apps: the active one is marked, and choosing one switches the Eversolo to it. The outputs stay in the commands only: a wrong one cuts the sound.

### Audio quality, Live

 Under the title (media player card, its pop-up): what plays as an audiophile reads it, such as **FLAC · 44.1 kHz · 16 bit · 913 kbps** (an app such as Apple Music gives less: the sample rate). A web radio has no length: **● Live** instead of an empty bar.

## Library

 **Browse** opens the Zidoo's own library: its poster wall, the one Zidoo's phone app shows, read straight from the player. No Home Assistant, nothing to set up.

- **Where**: the **Browse** button (☰) in the header of the [TV remote card](Card-Remote) (option `show_browse`), and the **Browse** button of the [media player card](Card-MediaPlayer): in the full variant, and in the details of the compact one (long-press). The [TV remote card](Card-Remote)'s now-playing banner opens those details too. A card using Home Assistant's Zidoo entity (HACS integration) opens it as well, when one Zidoo is added in Astrion.
- **Lists**: **All** (films and sagas), **In progress** (started, not finished, latest watched first: the order settles a few seconds after it shows), **Series**, **Recent**, **Favourites**, and **Search** (a film or a series by name).
- **Posters**: with a **4K** / **HDR** badge, a tick once watched, and a bar showing where playback stopped.
- **Open** a saga to see its films, a series to see its seasons, a season to see its episodes (in order, with their length). A film opens its page: backdrop, year, rating, length, where it stopped, and **Play**.
- **Play** starts it on the Zidoo, on the TV. The pop-up closes.
- **The remote's buttons**: the arrows move between posters, **OK** opens one, **Back** goes up a level, then closes.

Only what the Zidoo has scanned on its poster wall is there. The posters are loaded as you scroll and kept in memory only, nothing is written to the remote's storage.

<table>
  <tr>
    <td align="center"><img src="images/cards/zidoo/zidoo_library_all.png" width="240" alt="All: posters with 4K / HDR badges"><br><sub>All, with 4K / HDR badges and ticks</sub></td>
    <td align="center"><img src="images/cards/zidoo/zidoo_library_series.png" width="240" alt="A series and its seasons"><br><sub>A series: its seasons</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/cards/zidoo/zidoo_library_film.png" width="240" alt="A film page"><br><sub>A film: where it stopped, Play</sub></td>
    <td align="center"><img src="images/cards/zidoo/zidoo_library_search.png" width="240" alt="Search"><br><sub>Search</sub></td>
  </tr>
</table>

### Eversolo: music library

 On an **Eversolo**, **Browse** opens its music library instead:

- **Albums** (each with its first track's cover: the player has no album cover of its own), **Artists**, **Playlists**, and **Search** (albums and artists by name).
- **Open** one to see its tracks: an album's in disc and track order, with their length, and the first track's cover.
- **Play**, or a tap on a track, plays the album, the artist or the playlist from there on the Eversolo. The pop-up closes.

<table>
  <tr>
    <td align="center"><img src="images/cards/zidoo/eversolo_library_artists.png" width="240" alt="Artists"><br><sub>Artists</sub></td>
    <td align="center"><img src="images/cards/zidoo/eversolo_library_search.png" width="240" alt="Search"><br><sub>Search</sub></td>
  </tr>
</table>

## Power

- **Off**: Astrion sends `Key.PowerOn.Poweroff`. Only when the player answers, so pressing *off* twice does nothing more.
- **On**: a Zidoo that is fully off doesn't answer the network. Astrion sends a **Wake-on-LAN** packet to its MAC address, then its power key. Wake-on-LAN needs:
  - a **wired** connection (not Wi-Fi);
  - Wake-on-LAN allowed in the Zidoo's settings, if your model has the option;
  - the remote and the Zidoo on the same network (same subnet).

Some models can't be woken over the network (the Z9S, and a Z9X 8K for one user): put the Zidoo's IR power code on an [IR device](IR-Devices) and use that in the Activity for *on*.

## How often it's read

Every 3 s while the remote's screen is on and the player answers, every 15 s while it's off, every minute when the remote goes quiet (screen off a while), and at once when it wakes. A command is followed by a read a moment later, so the card shows the result straight away.

## Troubleshooting

| Problem | What to do |
| :--- | :--- |
| *Zidoo not added: no Zidoo answers at …:9529* | Check the IP, that the player is on and on the same network as the remote. In a browser, `http://<zidoo-ip>:9529/ZidooControlCenter/getModel` should show the model |
| Shows **off** while it's on | The remote can't reach it any more: its IP changed (give it a fixed one, then remove and add it again) |
| Doesn't turn on | See [Power](#power): wired network and Wake-on-LAN, or an IR code |
| **Browse** shows *The player doesn't answer* | The Zidoo is off or in standby, or its IP changed. Turn it on, then open **Browse** again |
| A film is missing from the library | It isn't on the Zidoo's poster wall: rescan the source in the Zidoo's own movie app |
| No title / cover | Only the Zidoo's **own** video and music players say what they play. A film opened in Kodi, Plex or Netflix only shows the player as **on** |

## See also

- [Android TV (direct)](Android-TV): the same idea for Android TVs and Google TVs.
- [TV remote card](Card-Remote).
- Credits: ideas taken from the HACS [Zidoo integration](https://github.com/wizmo2/zidoo-player) by wizmo2; the control API is Zidoo's own.
