> **Beta** (1.5.3-beta). Tell us how it goes with your box: its model (Sky Q 1 TB / 2 TB, Sky Q Mini, Sky+ HD) and country help.

Astrion can **control a Sky box directly**, over your network, like Sky's own phone app: no Home Assistant, no pairing.

| Box | What you get |
| :--- | :--- |
| **Sky Q** (UK, Ireland, Germany, Austria, Italy) | The remote keys, on / standby, the **channel** and the **programme on now** with its picture, play / pause, the favourite channels as sources |
| **Sky+ HD** | The remote keys only: the box says nothing over the network |

The box and the remote must be on the **same network**.

## Add a box

On the remote's [web page](Web-Page) › **Direct devices** › **TV & box** › **+ Add Sky box**:

1. Turn the box on.
2. Type its **IP address** (Sky Q: Settings › Setup › Network; or your router's list of devices). Give it a name (e.g. *Living room*).
3. Click **Add**: the remote finds out whether a Sky Q or a Sky+ HD answers there.

The list then shows the box, its entity (`media_player.sky_living_room`) and its state (**▶ playing**, **● on**, **○ off or standby**; *keys only* for a Sky+ HD).

## What you get

Each box becomes **two entities** that Astrion answers itself, shaped like Home Assistant's:

| Entity | |
| :--- | :--- |
| `media_player.sky_<name>` | Sky Q: on / off (standby), playing / paused, the channel (`source`, `media_channel`), the programme (`media_title`, season and episode, its picture), a `source_list` of its **favourite channels** (or its first 60 without favourites). Sky+ HD: always on (`assumed_state`) |
| `remote.sky_<name>` | `remote.send_command` with Sky's key names or Android names |

They're added to the device catalogue, so the builder offers them everywhere:

| Card / feature | With a Sky box |
| :--- | :--- |
| **[TV remote card](Card-Remote)** (`tv_remote`) | Pick `remote.sky_…`: D-pad, OK, back, home, channels, play / pause, record, the colour keys and the 0–9 keypad work as is (Astrion translates the card's Android key names). There's **no volume**: Sky's network remote has none (use your TV's or amplifier's) |
| **[Media player card](Card-MediaPlayer)** | Sky Q: what's on with its picture, play / pause, previous / next channel, power |
| **[Source select card](Card-SourceSelect)** | Sky Q: change to a favourite channel |
| **Hotkeys** | *Device: a key or an app* › the box: a key name, or a **channel** by its number (`101`) or name. The suggestions include Sky's own keys with what they do (*Sky · TV guide*, *Sky · search*…) |
| **Activities** | The wizard's **Sky box (network)** section: on when the Activity starts, standby when it ends, and a channel (its number) chosen on the next screen |

### Keys

`remote.send_command` takes Sky's own key names, and the Android names cards use:

| Sky key | Android name that also works |
| :--- | :--- |
| `up` `down` `left` `right` `select` | `DPAD_UP`… `DPAD_CENTER`, `OK`, `ENTER` |
| `backup` (back) `dismiss` | `BACK`, `ESCAPE` |
| `home` / `tvguide` `i` `sky` | `HOME`, `MENU`, `GUIDE`, `INFO` |
| `channelup` `channeldown` | `CHANNEL_UP`, `CHANNEL_DOWN`, `PAGE_UP`, `PAGE_DOWN` |
| `play` `pause` `stop` `rewind` `fastforward` `record` | `MEDIA_PLAY`… `MEDIA_RECORD`, `MEDIA_PLAY_PAUSE` |
| `red` `green` `yellow` `blue` | `PROG_RED`… |
| `0`–`9` | `0`–`9` |
| `text` `search` `sidebar` `help` `boxoffice` `power` | `CAPTIONS`, `POWER` |

`num_repeats` repeats them. A name the box doesn't know (a volume key) is skipped.

### Channels

- A channel is chosen by its **label** (`101 BBC One`), its **name** or its **number**: Astrion types its number.
- **Previous / next** change the channel.
- The Sources pop-up shows each channel's **logo**; **Import my direct devices' icons** (web page › Icons) saves them into a folder of the box's name.

## Power

Sky's remote has one power key that toggles. For a **Sky Q**, Astrion knows whether it's in standby, so *turn on* only presses it when it's in standby, and *turn off* only when it's on. A **Sky+ HD** doesn't say: its power key is pressed every time (an Activity started with it already on turns it off).

A Sky Q fully off (unplugged, or in deep standby, its *eco* mode) doesn't answer the network: it can't be turned on from the remote. Turn its power-saving (eco) standby off in the box's settings so it stays in active standby, and Astrion can turn it on.

## How it works

- **Keys**: a TCP connection to the box (port **49160** on a Sky Q, **5900** on a Sky+ HD). The box greets with *SKY*, is answered back, then takes the key pressed and released. One connection per key, so a held key repeats a little slower than an Android TV's.
- **Sky Q's state**: its local services, polled every **5 s** when on and **30 s** in standby, not at all while the remote's screen is off (Home Assistant's quiet mode): standby and channel list on port 9006, what plays (live channel, recording, paused) on its UPnP service (49153).
- **The programme on now** and its picture come from Sky's public guide and image service: the remote needs the internet for them. The guide is read once a day per channel; when it doesn't answer (no internet), it's asked again 10 minutes later (1.6.0).

Protocol details from the pyskyqremote and skyboxremote libraries (both MIT), the ones Home Assistant's Sky integrations use.

## Troubleshooting

| Problem | Fix |
| :--- | :--- |
| *No Sky box answers* | The box must be on (or in active standby) and on the same network. Check the address. Some routers isolate Wi-Fi devices from wired ones: turn that off. |
| *The remote can't find "…": this name doesn't resolve on the remote* | The box was added by its name (`skyq.home.lan`), which the remote's DNS doesn't know (a computer on the same network may). Add it by its **IP address**, and give it a fixed one in your router (1.6.0). |
| A Sky Q shows **○ off** but it's on | Its local services didn't answer: restart the box. Added by its name? Add it again by its IP address. |
| No programme or picture | The remote can't reach Sky's guide (internet: `atlantis.epgsky.com` on port 80, and Sky's image service on 443; on a network closed by default, let the remote out to them), or the channel isn't in it (some regional channels). The channel's name and logo still show. |
| Keys work, but nothing else | It's a Sky+ HD (or a Sky Q answering only on 5900): keys only. Remove it and add it again with the box on. |
| Won't turn on | A Sky Q in eco standby is off the network: turn power saving off. |

## See also

- [TV remote card](Card-Remote)
- [LG TV (direct)](LG-TV) · [Android TV (direct)](Android-TV) · [Zidoo & Eversolo (direct)](Zidoo-and-Eversolo)
