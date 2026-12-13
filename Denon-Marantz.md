> Tell us how it goes with your receiver: its model helps.

Astrion can **control a Denon or Marantz AV receiver directly**, over your network, like their own phone app: no Home Assistant, no pairing. You get power, volume, mute, the inputs (with the names you gave them) and the sound modes.

Works with network Denon receivers (AVR-X, AVR-S, AVR, DRA…) and Marantz ones (SR, NR, Cinema, AV…), the ones Home Assistant's Denon AVR integration supports. The receiver and the remote must be on the **same network**.

## Add a receiver

On the remote's [web page](Web-Page) › **Direct devices** › **Audio** › **+ Add Denon / Marantz receiver**:

1. Type its **IP address** (receiver Setup › Network › Information, or your router's list of devices). Give it a name (e.g. *Living room*), or leave it empty to use the model's name.
2. Click **Add**: the remote finds its model and the port its web API answers on.

The list then shows the receiver, its entity (`media_player.denon_living_room`), what it plays and its volume, and its state: **● on** or **○ off or standby**.

**Zones**: Astrion drives the **main zone** (zone 1). Turning it on or off leaves zone 2 and zone 3 as they are; `PWON` / `PWSTANDBY` (in a hotkey or a button) switch every zone at once.

**To turn it on from Astrion**, the receiver must answer while in standby: set **Network Control** to **Always On** (Setup › Network; on a Marantz, *Auto-Standby* / *Network Standby*).

## What you get

Each receiver becomes **two entities** that Astrion answers itself, shaped like Home Assistant's:

| Entity | |
| :--- | :--- |
| `media_player.denon_<name>` | On / standby, volume (`volume_level`, up / down, set) and mute, `source` and a `source_list` of its **inputs**, `sound_mode` and a `sound_mode_list` |
| `remote.denon_<name>` | `remote.send_command` with the receiver's own commands or Android names |

They're added to the device catalogue, so the builder offers them everywhere:

| Card / feature | With a receiver |
| :--- | :--- |
| **[Media player card](Card-MediaPlayer)** | The suggested card: power, volume slider, mute, input and sound mode |
| **[Source select card](Card-SourceSelect)** | Switch input |
| **Hotkeys** | *Device: a key or an app* › the receiver: a command (`MVUP`, `MSMOVIE`…), or an input by name. The suggestions include its commands with what they do (*Denon · sound mode: movie*, *Denon · Dynamic EQ on*…). The volume keys repeat while held |
| **Activities** | The wizard's **Denon / Marantz receiver (network)** section: on when the Activity starts, standby when it ends, and an input chosen on the next screen |

### Inputs

The inputs are the receiver's own list, **with the names you gave them** on the receiver (*PS5*, *Freebox*…); the ones you hid on it are left out (if the receiver says every input is hidden, they're all shown, as Home Assistant's *show all sources*). An input is chosen by its name or its code (`GAME`, `SAT/CBL`, `BD`, `TV`, `BT`, `MPLAY`, `NET`, `AUX1`…).

**Renaming or hiding them in Astrion:** **⇄** on the receiver's card (Devices › Direct devices › Audio) lists its inputs: type a name (blank keeps the receiver's), untick *Show* to hide one, **Save inputs**. Needed on receivers that don't say the names given on them — the **AVC-X4800H** and other recent models, whose AppCommand interface answers empty — and handy to hide the inputs nobody uses. The cards, the Sources popup and the builder's *Apps of this device* follow.

### Sound modes

Movie, Music, Game, Direct, Pure Direct, Stereo, Auto, Dolby Digital, DTS Surround, Multi Ch Stereo, Virtual. What the receiver reports is matched to one of them (e.g. *Dolby Atmos* shows as Dolby Digital, *PLII Cinema* as Movie), as in Home Assistant.

### HEOS

On a receiver with **HEOS** built in (recent Denon and Marantz models), Astrion also talks to HEOS, the receiver's streaming (Spotify, TuneIn, Deezer, Amazon Music, a music server…), as the HEOS app and Home Assistant's HEOS integration do:

- While the receiver is on a **HEOS input** (*HEOS Music*, *Bluetooth*, *USB*…), the media player shows **what plays**: title (or the radio's name), artist, album, cover and progress, and its state is *playing* / *paused*.
- **Play, pause, stop, next and previous** go to HEOS, and so do **shuffle** and **repeat**.
- Your **HEOS favorites** are added after the inputs in the Sources: a tap plays one (the receiver switches to HEOS by itself). They need a HEOS account signed in on the receiver.

Nothing to set up: Astrion finds the receiver's HEOS player by its address. It's the same entity, one card for the whole receiver. HEOS groups (several speakers together) aren't handled yet.

### HEOS-only devices (amplifiers, streamers)

**New in 1.6.6 (beta).** Some Denon / Marantz devices have **HEOS only**, without the AV receivers' web control: hi-fi amplifiers such as the **Denon PMA-900HNE**, and some streamers. Add them the same way, by IP: when the web control doesn't answer, Astrion asks HEOS and adds the device in **HEOS-only** mode, as Music Assistant and Home Assistant's HEOS integration drive it.

You then get, over HEOS: volume and mute, the device's **own inputs** (optical, coax, analog, phono… with HEOS's names) and your **HEOS favorites** as sources, what plays (title, cover, progress) with play / pause, next / previous, shuffle and repeat.

Not there: **power** (HEOS has no on / standby command: the device wakes when an input or a stream starts, and goes to standby by itself; *Turn on* plays its current input, *Turn off* stops what plays), sound modes, zones and the receiver's other commands. On `remote.denon_…`, only the usual hotkey ones still work, through HEOS: `MVUP` / `VOLUME_UP`, `MVDOWN` / `VOLUME_DOWN`, `MUON`, `MUOFF`, `MUTE`, `PLAY_PAUSE`, `PLAY`, `PAUSE`, `STOP`, `NEXT`, `PREVIOUS`. For a hotkey, prefer the media player's own services (`media_player.volume_up` on `media_player.denon_…`).

### Commands

`remote.send_command` takes the receiver's own commands as they are, and the Android names cards use:

| Command | What it does | Android name that also works |
| :--- | :--- | :--- |
| `ZMON` / `ZMOFF` | Main zone on / standby | `POWER` (toggles) |
| `PWON` / `PWSTANDBY` | **Every** zone on / standby | |
| `MVUP` / `MVDOWN` / `MV45` | Volume up / down / to 45 | `VOLUME_UP`, `VOLUME_DOWN` |
| `MUON` / `MUOFF` | Mute | `MUTE` (toggles) |
| `SI<input>` | Input (`SIGAME`, `SISAT/CBL`, `SIBD`…) | |
| `MS<mode>` | Sound mode (`MSMOVIE`, `MSPURE DIRECT`…) | |
| `MNCUP` `MNCDN` `MNCLT` `MNCRT` `MNENT` `MNRTN` | The on-screen menu: arrows, enter, return | `DPAD_UP`… `DPAD_CENTER`, `BACK` |
| `MNMEN ON` / `MNOPT` / `MNINF` | Setup menu / option / info | `MENU`, `INFO` |
| `PSDYNEQ ON`, `PSDIL ON`… | Audyssey Dynamic EQ, dialogue enhancer… | |
| `NS9A` `NS9B` `NS9C` `NS9D` `NS9E` | Play / pause / stop / next / previous (network sources) | `MEDIA_PLAY`… |

Any other command of the receiver's protocol works too (`PS…`, `CV…`, `Z2…`).

## How it works

The remote uses the receiver's **web API** (port 8080 on AVR-X models from 2016, else 80): its state every **3 s** when on and **15 s** in standby (not at all while the remote's screen is off, Home Assistant's quiet mode), and its command page. Recent models (e.g. AVC-X4800H) close the old status page: their state is then read through their **AppCommand** interface, and their inputs from their device information, as Home Assistant does.

**HEOS** goes over its own connection, the HEOS CLI (port 1255): kept open, the receiver pushes what changes (track, play / pause, progress); opened again after a drop, closed while the remote's screen is off. Not telnet: a receiver takes a single telnet connection, often Home Assistant's, so Astrion works next to it.

URLs and sound modes from the denonavr library (MIT), the one Home Assistant's Denon AVR integration uses; HEOS commands from Denon's HEOS CLI specification. Main zone only for now.

## Troubleshooting

| Problem | Fix |
| :--- | :--- |
| *No Denon / Marantz receiver answers* | The receiver must be on (or in standby with Network Control *Always On*) and on the same network. Check the address. |
| Won't turn on | Network Control *Always On* (Marantz: *Auto-Standby* / *Network Standby*). |
| An input is missing | It's hidden on the receiver (Setup › Inputs › Source Rename / Hide Sources), or in Astrion (**⇄** on its card). |
| Inputs show their default names (*Media Player* instead of *Zidoo*) | The receiver doesn't say its renames (AVC-X4800H…): name them in Astrion, **⇄** on its card. |
| HEOS shows nothing | The receiver must be on a HEOS input (HEOS Music…). Favorites need a HEOS account signed in on the receiver (HEOS app › Settings). |
| No current sound mode, and *on* while only zone 2 or 3 is (AVC-X4800H…) | These receivers only give a light status (power, input, volume, mute) to other apps than their own: choosing a sound mode and turning the main zone on / off still work. |
| A sound mode shows its raw name | It isn't in the list above: tell us its name, it can be added. |

## See also

- [Media player card](Card-MediaPlayer) · [Activities](Activities)
- [Samsung TV (direct)](Samsung-TV) · [LG TV (direct)](LG-TV) · [Sky (direct)](Sky)

## 🔀 Zones 2 and 3

A receiver with more zones can publish them too: on the Devices page, open its inputs editor (⇄), choose **Zones** (*Main zone and zone 2*, or *Main zone, zones 2 and 3*), then save.

Each zone becomes its own media player, next to the main one:

| Zone | Entity |
|---|---|
| Zone 2 | `media_player.denon_<name>_zone2` |
| Zone 3 | `media_player.denon_<name>_zone3` |

It has its own power (`Z2ON` / `Z2OFF`: the main zone is left as it is), volume (+ / − and a level), mute and input (the receiver's inputs, as renamed in Astrion). Use it in a media player, source select or TV remote card, on a button or in an Activity, as any media player.

