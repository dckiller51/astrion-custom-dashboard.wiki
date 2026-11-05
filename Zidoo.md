> **Beta** *(1.4.6+)*. Not tested on a real Zidoo by the project yet. Tell us how it goes with your player.

Astrion can **drive a Zidoo media player directly** over your network, the way Zidoo's own phone app does: no Home Assistant, no pairing, no ADB. You get the remote keys, the apps, power, and what the player is playing (title, cover, progress).

Works with Zidoo players that have Zidoo's **control center** (port 9529): Z9X / Z9X Pro, Z10 Pro, Z20 Pro, Z1000 Pro, UHD3000, UHD5000, UHD8000, NEO… Older ones (Z9S, X9S) answer too, but can't be turned on over the network.

**Eversolo** players (DMP-A6…) use the same control API: add one the same way, by its IP. What its built-in player or a streaming app (Apple Music, Qobuz…) plays shows with its cover *(1.4.8+)*, the official Apple Music app too, with its progress *(1.4.9+)*.

The Zidoo and the remote must be on the **same network**.

## Add it

On the remote's [web page](Web-Page) › **Zidoo** › **+ Add Zidoo**:

1. Turn the Zidoo **on**.
2. Type its **IP address** (Zidoo settings › Network, or your router's list of devices). Give it a name (e.g. *Living room*), or leave it empty to use the model's name.
3. Click **Add**. Astrion asks the player for its model and MAC address (for Wake-on-LAN): if it answers, it's added.

> Give the Zidoo a **fixed IP address** in your router: Astrion finds it by that address.

The list then shows the player, its entity (`media_player.zidoo_living_room`) and its state: **● on**, **▶ playing**, **❚❚ paused** or **○ off**.

## What you get

Each Zidoo becomes **two entities** that Astrion answers itself, shaped like the ones of the HACS *Zidoo* integration:

| Entity | |
| :--- | :--- |
| `media_player.zidoo_<name>` | **Off** (it doesn't answer: off or standby), **on**, **playing** or **paused**. While its own video or music player plays: title (the film or episode name when it's on the poster wall), artist and album, series / season / episode, progress, and the backdrop or album cover as `entity_picture` (an episode gets its series' backdrop, else its season's, else their posters *(1.4.9+)*). Its installed apps as `source_list` |
| `remote.zidoo_<name>` | `remote.send_command` with the Zidoo's key names (`Key.PopMenu`, `Key.Subtitle`…) or Android key names (`DPAD_UP`, `BACK`…) |

They're added to the device catalogue automatically, so the builder offers them everywhere:

| Where | |
| :--- | :--- |
| **[TV remote card](Card-Remote)** (`tv_remote`) | Pick `remote.zidoo_…`: D-pad, back, home, menu, volume, power, play / pause and ±10 s work as is (Astrion translates the card's Android key names). App buttons: **This device's apps** in the builder fills them with the Zidoo's apps (Home Theater, Music Player, ZDMC…), and a new card gets them instead of Netflix & co. *(1.4.8+)* |
| **[Media player card](Card-MediaPlayer)** | State, title, cover, progress bar you can drag, play / pause, previous / next |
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
| No title / cover | Only the Zidoo's **own** video and music players say what they play. A film opened in Kodi, Plex or Netflix only shows the player as **on** |

## See also

- [Android TV (direct)](Android-TV): the same idea for Android TVs and Google TVs.
- [TV remote card](Card-Remote).
- Credits: ideas taken from the HACS [Zidoo integration](https://github.com/wizmo2/zidoo-player) by wizmo2; the control API is Zidoo's own.
