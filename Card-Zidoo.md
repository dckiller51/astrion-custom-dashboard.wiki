## 🎬 Zidoo / Eversolo Card (`zidoo`)

> 🧪 Beta: in Astrion 1.5.1-beta.

One card for a [Zidoo or an Eversolo added in Astrion](Zidoo-and-Eversolo), whose buttons follow what plays: a film gets its subtitles, audio tracks and chapters, music its queue and repeat, an Eversolo its input and output. Everything comes from the player itself (its control API, port 9529): no Home Assistant.

## 📸 Preview

Zidoo Z9X:

<table>
  <tr>
    <td align="center"><img src="images/cards/zidoo/zidoo_card_film.png" width="240" alt="A film playing"><br><sub>A film</sub></td>
    <td align="center"><img src="images/cards/zidoo/zidoo_card_episode.png" width="240" alt="An episode playing"><br><sub>An episode: series, season, episode</sub></td>
    <td align="center"><img src="images/cards/zidoo/zidoo_card_tracks_subtitles.png" width="240" alt="Subtitles pop-up"><br><sub>Subtitles</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/cards/zidoo/zidoo_card_tracks_audio.png" width="240" alt="Audio tracks pop-up"><br><sub>Audio tracks</sub></td>
    <td align="center"><img src="images/cards/zidoo/zidoo_card_tracks_chapters.png" width="240" alt="Chapters pop-up"><br><sub>Chapters</sub></td>
    <td align="center"><img src="images/cards/zidoo/zidoo_library_all.png" width="240" alt="Browse: the library"><br><sub>Browse: its library</sub></td>
  </tr>
</table>

Eversolo DMP-A6:

<table>
  <tr>
    <td align="center"><img src="images/cards/zidoo/eversolo_card_music.png" width="240" alt="Apple Music playing"><br><sub>Music: Apple Music in the header</sub></td>
    <td align="center"><img src="images/cards/zidoo/eversolo_card_buttons.png" width="240" alt="Queue, input, output and apps"><br><sub>Queue, Input, Output, its apps</sub></td>
    <td align="center"><img src="images/cards/zidoo/eversolo_card_queue.png" width="240" alt="The queue"><br><sub>The queue (Apple's Apple Music: read-only)</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/cards/zidoo/eversolo_card_io.png" width="240" alt="Input and output"><br><sub>Input and output, as the Eversolo lists them</sub></td>
  </tr>
</table>

## ✨ What it shows

| What plays | The card |
| :--- | :--- |
| **A film or an episode** (Zidoo) | Backdrop, title, *Series · Season · Episode*, a bar you can tap or drag, −10 s / previous / play-pause / next / +10 s, and **Subtitles**, **Audio**, **Chapters** (the current subtitle and audio track written under them) |
| **Music** | Cover, *artist · album*, what plays as an audiophile reads it (*FLAC · 44.1 kHz · 16 bit*), **Repeat** / previous / play-pause / next, and **Queue** |
| **An Eversolo** | **Input** (the active one written under it) and **Output**, even when nothing plays. The header says which app or stream plays: *Apple Music*, *AirPlay*… |
| **Nothing** | *Nothing playing*, then the apps |
| **Off** | The name and the power button |

The header has the player's name and state, **Browse** (its [library](Zidoo-and-Eversolo#library)), **every app and input** in a pop-up, the **0–9 keypad** (a Zidoo: its number keys, to type a chapter or a skip speed) and power. Below everything: the player's apps (its utilities left out), or the card's own `apps`.

## 🪟 The pop-ups

- **Subtitles / Audio / Chapters**: one pop-up, a tab each. A tap on a subtitle or audio track changes it on the Zidoo, and the list stays open to try another. **Chapters** has *Previous chapter* and *Next chapter* (the Zidoo doesn't list its chapters).
- **Queue**: the tracks of the play queue, with their cover and length when the player gives them; the one playing is outlined. A tap plays that track:
  - ✅ the Eversolo's own player (local files);
  - ✅ Eversolo's own Apple Music (the one in its app list);
  - 👁️ Apple's Apple Music only shows its queue: it doesn't take a track chosen from elsewhere, so the list is read-only there (and Apple gives neither lengths nor most covers).
- **Input and output** (Eversolo): its inputs (internal player, Bluetooth, USB-C, coaxial, optical), the active one ticked; then its outputs, as the Eversolo lists them (an output it can't use now is greyed), or its output keys (XLR, RCA, XLR + RCA, HDMI, SPDIF, USB DAC) when it doesn't list them. **Changing the output asks a second tap**: a wrong output cuts the sound.

The remote's own buttons keep working while a pop-up is open; BACK closes it.

## 🛠️ In the builder

**Add card** › **Media** › **Zidoo / Eversolo**, or the **For a device** tab › your Zidoo or Eversolo › **Zidoo / Eversolo** (recommended). Pick the player, then untick the buttons you don't want: the card still only shows those that suit what plays.

## ⚙️ Options

```json
{
  "type": "zidoo",
  "options": {
    "entity": "media_player.zidoo_z9x",
    "name": "Living room"
  }
}
```

| Option | Default | What it does |
| :--- | :--- | :--- |
| `entity` | — | The player added in Astrion (`media_player.zidoo_…`) |
| `name` | the player's name | The name in the header |
| `show_sources` | `true` | Header: every app and input in a pop-up |
| `show_keypad` | Zidoo `true`, Eversolo `false` | Header: the 0–9 keypad (the player's number keys) |
| `show_tracks` | `true` | A film: Subtitles, Audio, Chapters |
| `show_queue` | `true` | Music: Queue |
| `show_io` | `true` | An Eversolo: Input, Output |
| `show_skip` | `true` | A film: −10 s / +10 s |
| `show_repeat` | `true` | Music: Repeat (the player's own repeat key) |
| `show_volume` | `false` | − / mute / + (leave it off when an amplifier sets the volume) |
| `show_quality` | `true` | *FLAC · 44.1 kHz · 16 bit* under the title |
| `show_apps` | `true` | The apps at the bottom |
| `apps` | the player's apps | `[{ "name": "Plex", "app": "com.plexapp.android" }]`, as on the [TV remote card](Card-Remote). In the builder *(1.5.6)*: **Apps & sources › This device's apps** fills the list with the player's apps, to reorder, rename, remove or give an icon |
| `apps_style` | text buttons | `"icons"`: labelled icons |

## ℹ️ Good to know

- The card is for a player **added in Astrion** (Devices › Players). For Home Assistant's Zidoo integration (HACS), use the [media player card](Card-MediaPlayer).
- **Repeat** sends the player's repeat key. On an **Eversolo** (its own player) the key shows the mode it's in and steps to the next: repeat the list, repeat the track, shuffle, then play the list once (plain key). A Zidoo doesn't say its mode: the key stays plain.
- **Shuffle** isn't there: the player has no call for it.
- The queue's track playing is found by its title and artist (the player doesn't mark it).
