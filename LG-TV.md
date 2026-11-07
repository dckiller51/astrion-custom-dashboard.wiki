> **Beta** (1.5.2-beta). Tell us how it goes with your TV: its model and webOS version help.

Astrion can **pair with an LG TV directly**, the way LG's own phone app does: no Home Assistant, no Harmony hub. You get the remote keys, the inputs and apps, the volume, power, and the TV's state (on / off, what's in front, volume).

Works with LG TVs running **webOS** (2014 onwards: OLED, QNED, NanoCell, UHD). Your TV and the remote must be on the **same network**.

## Pair

On the remote's [web page](Web-Page) › **Direct devices** › **TV & box** › **+ Add LG TV**:

1. Turn the TV on.
2. Type its **IP address** (TV settings › Network, or your router's list of devices). Give it a name (e.g. *Living room*), or leave it empty to use the model's name.
3. Click **Pair**: the TV shows a message asking to **accept** the remote. Accept it with the TV's own remote (within a minute).

The list then shows the TV, its entity (`media_player.lgtv_living_room`) and its state: **● on**, **○ off**, or **⚠ not paired**. To pair it again (after a TV reset), add it again with the same address: it keeps its entity, so your cards keep working.

## What you get

Each TV becomes **two entities** that Astrion answers itself, shaped like Home Assistant's:

| Entity | |
| :--- | :--- |
| `media_player.lgtv_<name>` | On / off, the input or app in front (`source`, `app_id`), volume and mute, a `source_list` with its **inputs first** (HDMI 1, PS5…), then its **apps** |
| `remote.lgtv_<name>` | `remote.send_command` with LG's button names or Android names |

They're added to the device catalogue, so the builder offers them everywhere:

| Card / feature | With an LG TV |
| :--- | :--- |
| **[TV remote card](Card-Remote)** (`tv_remote`) | Pick `remote.lgtv_…`: D-pad, OK, back, home, menu, volume, channels, power and the colour keys work as is (Astrion translates the card's Android key names). The **For a device** tab of the card gallery fills its app buttons with the TV's apps. The **Sources** pop-up lists its inputs and apps |
| **[Media player card](Card-MediaPlayer)** | On / off, what's in front, volume slider and mute, play / pause |
| **[Source select card](Card-SourceSelect)** | Switch input or open an app |
| **Hotkeys** | *Device: a key or an app* › the TV: a button name, or an app / input by name. The hotkeys, the remote commands and the TV remote card's commands suggest LG's own buttons with what they do (*LG · inputs*, *LG · quick settings*, *LG · guide*…) |
| **Activities** | The wizard's **LG TV (network)** section: turned on when the Activity starts (Wake-on-LAN), off when it ends, and switched to the input (HDMI 1…) or app chosen on the next screen |

### Buttons

`remote.send_command` takes LG's own button names as they are, and the Android names cards use:

| LG button | Android name that also works |
| :--- | :--- |
| `UP` `DOWN` `LEFT` `RIGHT` `ENTER` | `DPAD_UP`… `DPAD_CENTER`, `OK` |
| `BACK` `EXIT` `HOME` | `BACK`, `ESCAPE`, `HOME` |
| `MENU` (quick settings) `QMENU` `INFO` | `SETTINGS`, `MENU`, `INFO` |
| `VOLUMEUP` `VOLUMEDOWN` `MUTE` | `VOLUME_UP`, `VOLUME_DOWN`, `VOLUME_MUTE` |
| `CHANNELUP` `CHANNELDOWN` | `CHANNEL_UP`, `CHANNEL_DOWN` |
| `PLAY` `PAUSE` `STOP` `REWIND` `FASTFORWARD` `RECORD` | `MEDIA_PLAY`… `MEDIA_RECORD` |
| `RED` `GREEN` `YELLOW` `BLUE` | `PROG_RED`… |
| `0`–`9` | `0`–`9` (the 0–9 keypad pop-up) |
| `GUIDE` `LIST` `INPUT_HUB` `RECENT` `CC` `SAP` | `GUIDE`, `TV_INPUT`, `APP_SWITCH`, `CAPTIONS`, `MEDIA_AUDIO_TRACK` |

Others: `ASTERISK`, `DASH`, `PROGRAM`, `MYAPPS`, `SCREEN_REMOTE`, `ASPECT_RATIO`, `TELETEXT`, `NETFLIX`, `AMAZON`…

### Sources and apps

- An **input** is switched by its name or id (`HDMI 1`, `HDMI_1`).
- Their **icons** are the TV's own (Canal+, Plex, Netflix… and the HDMI inputs): in the **Sources** pop-up, on the TV remote card's app buttons (the *For a device* tab fills them in), and as the media player's picture for the app in front. webOS gives **no cover** of what an app plays: a film in Plex shows Plex's icon.
- An **app** opens by its name or id (`Netflix` / `netflix`, `YouTube` / `youtube.leanback.v4`, `Prime Video` / `amazon`). The TV's own list is used: its names are the ones its home shows.

### Play, previous, next

Play, pause and stop go to what plays. **Previous / next** change the channel on Live TV, and rewind / fast-forward in an app.

## Power

- **Off**: over the network.
- **On**: a TV that is off doesn't answer the network; Astrion sends a **Wake-on-LAN** packet to its MAC address. On the TV, turn on **Turn on via Wi-Fi** (or **Mobile TV On**, **Quick Start+**) in Settings › General › Devices / External devices (the name changes with the webOS version). A wired connection is the most reliable.
- A TV with only its **screen off** (power saving) gets its screen back.

## How it works

The remote connects to the TV's control service (WebSocket on port 3000, or 3001 over TLS on recent firmwares) and the TV pushes what changes: power, what's in front, volume, its inputs and apps. Nothing is polled. With the remote's screen off a while (Home Assistant's quiet mode), the connection closes and opens again the moment the screen comes on.

The key the TV gives at pairing, and its certificate's fingerprint, stay on the remote: the web page only knows the TV is paired, and a later connection to another certificate is refused. They're part of the remote's full backup.

## Troubleshooting

| Problem | Fix |
| :--- | :--- |
| *No LG TV answers* | The TV must be on and on the same network. Check the address; some TVs need **LG Connect Apps** / **Mobile TV On** turned on (Settings › General / Network). |
| *Not accepted on the TV in time* | Click **Pair** again and accept the message on the TV within a minute. |
| *Refused on the TV* | The message was declined: pair again and accept. |
| **⚠ not paired** in the list | The TV forgot the remote (reset, or the remote removed from its list): add it again with the same address. |
| Won't turn on | Turn on *Turn on via Wi-Fi* / *Mobile TV On* on the TV, and pair again with the TV on so its MAC address is known. |

## See also

- [TV remote card](Card-Remote)
- [Android TV (direct)](Android-TV) · [Zidoo & Eversolo (direct)](Zidoo-and-Eversolo) · [Samsung TV (direct)](Samsung-TV) · [Sky (direct)](Sky)
