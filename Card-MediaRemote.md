# 🎛️ Media Remote Card (`media_remote`)

*By Xavier (xavi69).*

One remote for **any player**: Zidoo, Eversolo, Android / Google TV, Apple TV, Samsung, LG… It follows a `media_player` for what's playing and sends the keys to a `remote` entity, laid out like a physical remote. The card picks its buttons by what the player can do.

### ✨ Features

- **Header** with the card's name (its own, else the player's) and a **power** button: turns it on when it's off, off when it's on.
- **What's playing**: cover, title, quality line and progress. Tap it, or the progress bar, to open the player's details. The **library** stays reachable when nothing plays.
- **−10 s / +10 s**: seeks in the video when the player allows it, else the player's own rewind / fast forward keys. Never skips to the previous or next track.
- **Remote layout**: Back (top left), number pad (top right), D-pad with OK, volume (bottom left), channels (bottom right), mute below.
- **Apps · Home · Menu** row, lined up with the pad's side keys (on a Zidoo or Eversolo, Menu opens the player's settings), and **app shortcuts** as text buttons or icons (`apps_style`), edited as on the [TV remote](Card-Remote). Left empty, a [Zidoo or Eversolo](Card-Zidoo) shows its own apps.
- **Player view**: a tap on what plays shows a big cover with the title, the bar, the transport and volume; the remote key, or the remote's own **Back** key, brings the remote back. With `auto_player` it opens by itself when something starts; it closes when playback stops. ⋯ opens all the player's details.
- On a Zidoo or Eversolo: subtitles, audio tracks and chapters during a video, the queue during music, inputs and outputs on an Eversolo (`show_tracks`, `show_queue`, `show_io`).

### ⚙️ Options

| Option | Default | What it does |
|---|---|---|
| `player_entity` | — | The `media_player` to follow (required). |
| `remote_entity` | `remote.<same name>` | Where the keys go. |
| `volume_entity` | the remote | Another entity for the volume (a soundbar, an AV receiver). |
| `kind` | `auto` | Key names: `android` or `apple_tv`; `auto` picks Apple TV when the remote's id contains `appletv`. |
| `apps`, `apps_style`, `show_apps` | — | App shortcuts, as on the TV remote card. |
| `apps_rows` | all | At most 1, 2 or 3 rows of app shortcuts (5 icons a row, 2 buttons a row in text style); the others stay in the Apps pop-up. |
| `auto_player` | `false` | The player view opens by itself when something starts. |
| `cover_ratio` | `square` | The player view's cover, `square` (albums) or `wide` (16:9, films). |
| `details_page` | — | The name of a page the player view's ⋯ opens as a popup, instead of the player's details: for example a page with an [info card](Card-Info) showing the film's poster, cast and synopsis, or a TV guide. Its popup size and position are the page's own. Recipe: [a media sheet with TMDB and Plex](Recipe-Media-Sheet-TMDB); [TMDB](TMDB), built in, shows the synopsis in the player view without it. |
| `order` | `["playing", "device", "nav", "apps", "pad"]` | The blocks under the header, in this order (any left out follow). |
| `size` | `full` | The card takes the whole screen, `two_thirds` or `half` of it. On two thirds or half, at most one row of app shortcuts shows (the others stay in the Apps pop-up), or the card couldn't fit. The card always ends at the page dots (or at its share): room to spare goes around the D-pad or into the cover; when the page is too short, the cover shrinks, then app rows move to the Apps pop-up. |
| `key_shape` | `round` | `rect` for rectangular keys. |
| `music_search`, `search_player` | `false`, the player | A Search button (Home Assistant's media search: Music Assistant, Lyrion…), on another player if needed. |
| `search_in` | `music` | `plex`: the Search button searches the remote's [Plex server](Card-Plex) (films, shows, seasons, episodes) instead of the music; a result opens its details and **Play**. |
| `library` | `device` | `plex`: the Library button opens the remote's [Plex server](Card-Plex): its film and show libraries (straight into it when there's only one), then a title's details and **Play**. |
| `plex_play_with`, `plex_play_entity`, `plex_play_content_type`, `plex_source`, `plex_mrmc_host`, `plex_mrmc_port`, `plex_mrmc_app`, `plex_player` | the Plex app on the card's player | Where a Plex title plays, for this card: as the [Plex card](Card-Plex)'s `play_with`, `play_entity`… (the Plex app, a Plex client of Home Assistant, `rivulet` or `mrmc` on an Apple TV, or `player`: a Plex player straight from the remote, `plex_player` its name, 1.6.4). So each player's card plays Plex on its own player. With `player`, what that Plex player plays shows in the card's player view, without Home Assistant (1.6.5, see [Plex card](Card-Plex)). |
| `guide`, `guide_command`, `guide_page` | none | A **Guide** button: `key` sends the player's guide key (Apple TV, Android TV, Samsung, LG, Sky…), or `guide_command` if set; `page` opens `guide_page` as a popup (a [TV guide card](Card-TvGuide), say). |
| `show_name`, `show_power`, `show_skip`, `show_browse`, `show_sources`, `show_keypad`, `show_dpad`, `show_volume`, `show_channels`, `show_tracks`, `show_queue`, `show_io`, `show_quality` | `true` | Hide a block by setting it to `false`. Without the D-pad (`show_dpad: false`), its side keys stay: volume on the left, channels on the right, Back, keypad and mute in the middle (without channels: one row, volume − and + at the ends). An **Eversolo** has no D-pad by default (its screen ignores the arrows): `show_dpad: true` brings it back. |
| `show_previous`, `show_play_pause`, `show_next` | `true` | Each transport key: `false` hides it, on the remote and in the player view |
| `nav_one_row` | `false` | **Back · Apps · Home · 0–9 · Menu** in one row, a row saved; Back and the keypad then leave the D-pad's sides |
| *(no option)* | | Player view without a cover: when the player names its app (`app_name` / `app_id`, Netflix on an Apple TV), the frame shows your shortcut for that app (its icon and colour, from the card's apps), else the app's name on a coloured tile. |
| `show_synopsis` | `true` | Player view: a film's year, rating and synopsis, when the player gives them (a Zidoo's poster wall) or [TMDB](TMDB) finds them. Three lines; a tap shows it all. |
| `now_playing_entity` | entity | — | *What plays, from*: another `media_player` whose title, cover and progress show while it plays (Plex on the TV, say); play/pause and seek go to it, the keys, apps and power stay the card's player. |

```json
{
  "type": "media_remote",
  "options": {
    "name": "Zidoo",
    "player_entity": "media_player.zidoo_z9x",
    "remote_entity": "remote.zidoo_z9x",
    "volume_entity": "media_player.denon_avr",
    "show_channels": false
  }
}
```

### 🛠️ Builder

*Add card › Media remote*, or from the gallery, which suggests it for a player. Pick the player, the remote and, if needed, the volume entity. Then untick the blocks you don't want.


