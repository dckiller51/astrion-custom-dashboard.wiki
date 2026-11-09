> **Beta** (1.5.3-beta). Tell us how it goes with your TV: its model (e.g. QE55Q80T) and year help.

Astrion can **control a Samsung TV directly**, the way Samsung's SmartThings phone app does on the home network: no Home Assistant, no Harmony hub. You get the remote keys, the apps, the volume, power, and whether the TV is on.

Works with Samsung TVs running **Tizen** (2016 onwards: QLED, Neo QLED, OLED, The Frame, Crystal UHD). Older ones (2015 and before) aren't supported. Your TV and the remote must be on the **same network**.

## Add a TV

On the remote's [web page](Web-Page) › **Direct devices** › **TV & box** › **+ Add Samsung TV**:

1. Turn the TV on.
2. Type its **IP address** (TV settings › General › Network › Network Status, or your router's list of devices). Give it a name (e.g. *Living room*), or leave it empty to use the model's name.
3. Click **Connect**: the TV shows a message asking to **allow** *Astrion*. Choose **Allow** with the TV's own remote (within about 30 seconds).

The list then shows the TV, its entity (`media_player.samsung_living_room`) and its state: **● on**, **○ off or standby**, or **⚠ not allowed**. To allow it again (after a TV reset), add it again with the same address: it keeps its entity, so your cards keep working.

If you refused by mistake, the TV remembers it: on the TV, open Settings › General › External Device Manager › **Device Connection Manager** › Device List, set *Astrion* to **Allow** (or delete it), then add it again.

## What you get

Each TV becomes **two entities** that Astrion answers itself, shaped like Home Assistant's:

| Entity | |
| :--- | :--- |
| `media_player.samsung_<name>` | On / off (standby), volume and mute, a `source_list` with **TV**, **HDMI** and its **apps** (Netflix, YouTube, Prime Video…) |
| `remote.samsung_<name>` | `remote.send_command` with Samsung's key codes or Android names |

They're added to the device catalogue, so the builder offers them everywhere:

| Card / feature | With a Samsung TV |
| :--- | :--- |
| **[TV remote card](Card-Remote)** (`tv_remote`) | Pick `remote.samsung_…`: D-pad, OK, back, home, menu, volume, channels, power, the colour keys and the 0–9 keypad work as is (Astrion translates the card's Android key names). The **For a device** tab of the card gallery fills its app buttons with the TV's apps. The **Sources** pop-up lists TV, HDMI and the apps |
| **[Media player card](Card-MediaPlayer)** | On / off, volume slider and mute, play / pause, the app opened from Astrion |
| **[Source select card](Card-SourceSelect)** | Open an app, or TV / HDMI |
| **Hotkeys** | *Device: a key or an app* › the TV: a key code, or an app by name. The hotkeys, the remote commands and the TV remote card's commands suggest Samsung's own keys with what they do (*Samsung · sources menu*, *Samsung · HDMI 1*, *Samsung · Ambient / Art Mode*…) |
| **Activities** | The wizard's **Samsung TV (network)** section: turned on when the Activity starts, off when it ends, and an app chosen on the next screen — or a key: `HOME` shows the TV's home screen once it's on (*1.5.5*) |

### Keys

`remote.send_command` takes Samsung's own key codes as they are (any `KEY_…`), and the Android names cards use:

| Samsung key | Android name that also works |
| :--- | :--- |
| `KEY_UP` `KEY_DOWN` `KEY_LEFT` `KEY_RIGHT` `KEY_ENTER` | `DPAD_UP`… `DPAD_CENTER`, `OK` |
| `KEY_RETURN` `KEY_EXIT` `KEY_HOME` | `BACK`, `ESCAPE`, `HOME` |
| `KEY_MENU` `KEY_INFO` `KEY_GUIDE` `KEY_TOOLS` | `MENU`, `SETTINGS`, `INFO`, `GUIDE` |
| `KEY_VOLUP` `KEY_VOLDOWN` `KEY_MUTE` | `VOLUME_UP`, `VOLUME_DOWN`, `VOLUME_MUTE` |
| `KEY_CHUP` `KEY_CHDOWN` `KEY_PRECH` `KEY_CH_LIST` | `CHANNEL_UP`, `CHANNEL_DOWN` |
| `KEY_PLAY` `KEY_PAUSE` `KEY_STOP` `KEY_REWIND` `KEY_FF` `KEY_REC` | `MEDIA_PLAY`… `MEDIA_RECORD`, `MEDIA_PLAY_PAUSE` |
| `KEY_RED` `KEY_GREEN` `KEY_YELLOW` `KEY_CYAN` (blue) | `PROG_RED`… `PROG_BLUE` |
| `KEY_0`–`KEY_9` | `0`–`9` |
| `KEY_SOURCE` `KEY_HDMI` `KEY_HDMI1`–`KEY_HDMI4` `KEY_TV` | `TV_INPUT` |
| `KEY_CAPTION` `KEY_AD` `KEY_PICTURE_SIZE` `KEY_AMBIENT` `KEY_E_MANUAL` | `CAPTIONS`, `MEDIA_AUDIO_TRACK` |

`KEY_HDMI1`–`KEY_HDMI4` switch straight to an input on most recent models; `KEY_HDMI` goes to the next one, `KEY_SOURCE` opens the sources menu.

### Sources and apps

- **TV** goes to live TV, **HDMI** to the next HDMI input (as in Home Assistant's integration).
- An **app** opens by its name or id (`Netflix` / `3201907018807`). The TV's own list is used: its names are the ones its home shows.
- A TV **in standby** doesn't give that list: it's asked again once the TV is on (*1.5.5*), so every installed app shows up (Canal+, Hue Sync…).
- **Recent TVs** (2022 onwards) may not give that list at all: Astrion then looks for the known apps one by one (Netflix, YouTube, Prime Video, Disney+, Apple TV, Max, Paramount+, Plex, Spotify, Deezer, Apple Music, Twitch, DAZN, Crunchyroll, Xbox, GeForce NOW, Internet…) and lists the ones the TV has, without their icons (upload an icon named like the app on the web page's Icons tab). Any other app opens by its **Samsung id** (e.g. in the card's apps, or a hotkey): ids are listed by the community, e.g. on [rs.ltd](https://rs.ltd/apps/remote-control-tv/custom-apps/samsung/).
- Their **icons** are the TV's own: in the **Sources** pop-up, on the TV remote card's app buttons (the *For a device* tab fills them in), and as the media player's picture for the app opened from Astrion.
- The TV doesn't say which app is in front: the media player shows the **app opened from Astrion** while it's still on screen, and nothing otherwise (an app opened with the TV's own remote doesn't show).

### Play, previous, next

Play, pause and stop are the TV's keys (play-pause alternates between them). **Previous / next** change the channel, or rewind / fast-forward in an app opened from Astrion.

## Power

- **Off**: the power key. On a **Frame** TV it's held 3 seconds: a short press only switches it to Art Mode.
- **On**: a TV in standby whose network stays on (most models since 2018) gets its power key. One fully off doesn't answer the network: Astrion sends a **Wake-on-LAN** packet to its MAC address. On the TV, turn on **Power On with Mobile** (Settings › General › Network › Expert Settings; the name and place change with the year). A wired connection is the most reliable.

## How it works

- **Keys and apps**: the TV's remote WebSocket (port 8002 over TLS, 8001 on TVs without tokens). The first connection asks the TV to allow the remote; the TV answers with a **token**, sent back on every later connection.
- **State**: the TV pushes nothing, so the remote asks it every **5 s** when on and **15 s** off, not at all while the remote's screen is off (Home Assistant's quiet mode): power and model on its REST API (port 8001), the volume on its UPnP service (port 9197).
- The token and the TV's certificate fingerprint stay on the remote: the web page only knows the TV is allowed, and a later connection to another certificate is refused. They're part of the remote's full backup.

Messages from the samsungtvws library (MIT) and Home Assistant's Samsung TV integration (Apache-2.0).

## Troubleshooting

| Problem | Fix |
| :--- | :--- |
| *No Samsung TV answers* | The TV must be on and on the same network. Check the address. |
| *Not allowed on the TV in time* | Click **Connect** again and choose Allow on the TV within about 30 seconds. |
| *Refused on the TV* / **⚠ not allowed** | Device Connection Manager › Device List on the TV: allow (or delete) *Astrion*, then add it again. |
| Keys don't work, but the state does | The TV closed the remote's connection: it reconnects at the next look (5 s). If it lasts, add it again. |
| Won't turn on | Turn on *Power On with Mobile* on the TV, and add it again with the TV on so its MAC address is known. |
| Few or no apps in the list | Turn the TV on and wait a minute: the full list is asked once it's on. A TV that still gives none: only the known apps are found; add the others by their Samsung id in the card's apps. |
| An Activity's `HOME` does nothing | The key waits for the TV to be on and connected (up to 30 s after it was sent): check *Power On with Mobile* is on, so the TV turns on at all. |
| No volume level shown | The TV's UPnP service is off or missing on that model: volume up / down and mute still work with the keys. |

## See also

- [TV remote card](Card-Remote)
- [LG TV (direct)](LG-TV) · [Android TV (direct)](Android-TV) · [Sky (direct)](Sky)
