## 🎵 Media Player Card (`media_player`)

Control any media player: what's playing, play/pause, skip, volume. Two looks: a **compact** tile for a list of players, or a **full** "now playing" screen with big artwork for a dedicated media page.

Works with any Home Assistant `media_player`, and with an [Apple TV paired directly](Apple-TV) (`media_player.appletv_…`).

## 📸 Preview

<!-- Add screenshots: compact tile, full variant, detail dialog, builder form -->

## ✨ Features & Possibilities

- **Compact** *(default)*: a Mushroom-style tile with a round artwork/icon, name and state, and a control row. A small swap button switches the row between **transport** (previous / play-pause / next / shuffle / repeat / power) and **volume** (mute, − / +, or a slider).
  - **Tap** the tile: play/pause.
  - **Long press**: a detail window with all controls, the volume slider and power.
- **Full**: big artwork, title and artist, a **live progress bar** (tap or drag it to jump, when the player can seek) — in the compact one's details too, then the transport and volume rows. Optional **top buttons** fire any service, e.g. group / ungroup speakers.
- **What's playing** instead of just the player's name: title, artist, app (`use_media_info`).
- **Volume level** at the end of the state line: `Playing ⸱ 35%`.
- **Only what the player supports** is shown: every button is checked live against the entity's `supported_features`, so a button the player can't do never appears, even if you asked for it.
- **Artwork**: crop to fill, or show the whole image (`contain`). Use a **portrait** (2:3) tile for movie posters, or **wide** (16:9) for TV stills, YouTube and most streaming art (*1.5.5*, about 110 px shorter on a 480 px screen).
- States are shown in the remote's language (Playing, Paused, Idle…).
- **Browse**: the player's library, in the full variant and in the compact one's details, when the player can be browsed. A [Zidoo added in Astrion](Zidoo-and-Eversolo#library) opens its own library instead: poster grid, In progress, Series, Recent, Favourites, Search, then **Play** on the Zidoo.
- **Music search**: a **Search music** button next to **Browse**, in the full variant and in the compact one's details. Type a title, an artist, an album: the player answers as you type, and filters narrow it to artists, albums, tracks or playlists. **Tap** a result to play it now, **+** to add it to the queue, **›** to open it (an artist's albums, an album's tracks…). It uses Home Assistant's own media search, so it works with every player that offers it: **Lyrion Music Server** (Squeezebox), **Music Assistant**… Nothing to set up.
- **Queue**: a **Queue** button next to **Browse**, shown only when the player shares its queue or can clear it (see below). The list follows the player: it reloads when the track changes.

### Queue: what each player shares

| Player | What you see | What you can do |
| :--- | :--- | :--- |
| **Lyrion Music Server** (Squeezebox) | The current track and the next ones (up to 100), "Track 5 of 32" | Tap a track to play it, **✕** to remove it, **Clear the queue** |
| **Music Assistant** | The current and the next track, and how many follow | Tap the next track to skip to it, **Clear the queue** |
| Other players that can clear their queue (Sonos…) | A note: the player doesn't share its queue | **Clear the queue** |

**Clear the queue** asks for a second tap, so it can't happen by mistake. Music Assistant only shows two tracks because that's all Home Assistant gives (`music_assistant.get_queue`). Don't want the button? Set `show_queue` to `false` (builder: untick **Queue**).

### Music search with a speaker that can't search

Some speakers can't search by themselves, e.g. a Sonos taken over by Music Assistant: Music Assistant creates its own player next to it (`media_player.living_room` for the Sonos, `media_player.living_room_2` for Music Assistant). Set `search_player` to the one that can search (in the builder: **Player that searches, plays and holds the queue**, which lists only those). The card keeps showing the Sonos, and the search, what you pick and the queue go through its Music Assistant twin.

## ⚙️ Options Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | — | `media_player` |
| `entity_id` | string | — | The `media_player` entity. **Required.** |
| `variant` | string | compact | `full` for the big now-playing layout. Omit for compact. |
| `name` | string | friendly name | Name shown on the card. |
| `use_media_info` | bool | `false` | Show title / artist / app instead of the name / state. |
| `show_volume_level` | bool | `false` | Append `⸱ N%` to the state line. |
| `media_controls` | string | `previous,play_pause,next` | Comma list from: `on_off`, `shuffle`, `previous`, `play_pause`, `next`, `repeat`. |
| `volume_controls` | string | `mute,buttons` | Comma list from: `mute`, `buttons` (− / +), `set` (slider). |
| `artwork_fit` | string | crop | `contain` shows the whole artwork without cropping. |
| `artwork_ratio` | string | square-ish | `portrait` (2:3) for movie and TV posters, `wide` (16:9) for TV stills and streaming art (1.5.5). |
| `top_buttons` | list | — | *Full variant only.* Buttons above the artwork: `{ "name", "service", "entity_id", "data" }`. |
| `music_search` | bool | `false` | The **Search music** button. |
| `search_player` | string | the card's `entity_id` | The player that searches, plays the results and holds the queue. |
| `show_queue` | bool | `true` | The **Queue** button, when the player shares its queue or can clear it. |
| `show_sources` | bool | `false` | Full view: a **Sources** button opening every source / app of the player in a pop-up; a tap selects it. |
| `keypad_entity` / `keypad_ir_device` / `keypad_harmony_device` | string | — | Full view: a **123** button opening a 0–9 keypad, sent to that `remote` entity (e.g. `remote.zidoo_zidoo`), [IR device](IR-Devices) or Harmony device. Same `keypad_*` options as the [TV remote card](Card-Remote) (`keypad_commands`, `keypad_remote_device`, `keypad_hub`); OK only when `keypad_commands` has `ok`. |
| `apps` | list | — | Full view: app shortcuts under the controls, same entries as the [TV remote card](Card-Remote)'s `apps` (`{ "name", "app", "icon" }` opened on this player, or `{ "name", "service", "entity_id", "data" }`). They also order the Sources pop-up and give it their icons. |
| `apps_style` | string | `"buttons"` | `"buttons"`: text buttons, two a row; `"icons"`: labelled icons, five a row. |

## 📄 JSON Configuration Example

A page with a full-screen player for the living room, and compact tiles for the other rooms:

```json
{
  "name": "Music",
  "cards": [
    {
      "type": "media_player",
      "options": {
        "entity_id": "media_player.sonos_living_room",
        "variant": "full",
        "use_media_info": true,
        "media_controls": "shuffle,previous,play_pause,next,repeat",
        "volume_controls": "mute,set",
        "top_buttons": [
          { "name": "Group all", "service": "script.sonos_group_all" },
          { "name": "Ungroup", "service": "media_player.unjoin", "entity_id": "media_player.sonos_living_room" }
        ],
        "music_search": true,
        "search_player": "media_player.sonos_living_room_2"
      }
    },
    {
      "type": "media_player",
      "options": { "entity_id": "media_player.sonos_kitchen", "name": "Kitchen", "show_volume_level": true }
    },
    {
      "type": "media_player",
      "options": { "entity_id": "media_player.appletv_bedroom", "name": "Bedroom TV",
                   "use_media_info": true, "artwork_ratio": "portrait", "artwork_fit": "contain" }
    }
  ]
}
```

💡 Bind the **Volume** keys to the player (`media_player.volume_up` / `volume_down` in [Hotkeys](Hotkeys)) to get the on-screen volume popup.
