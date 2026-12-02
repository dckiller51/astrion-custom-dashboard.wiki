## 🎞️ Plex Card (`plex`)

Browse your Plex server on the remote: **On Deck**, **Recently added movies** and **Recently added TV shows**, as rows of posters. Pick something and play it on your TV.

The card talks **directly** to your Plex server, not through Home Assistant. Playing on the TV goes through Home Assistant.

## 📸 Preview

<!-- Add screenshots: poster rows, detail window, library browser, builder form -->

## ✨ Features & Possibilities

- **Poster rows** that scroll sideways. Movies and TV shows are found by themselves in your libraries; no library name to type.
- **Tap a poster**: the details window with the synopsis, genres and, for an episode, the rest of its season. Its **Play** button starts it on the TV.
- **Hold a poster**: browse the **whole library** it belongs to.
- **Search**: the **Search** button next to "Plex" opens a search field. Type a title: films, shows, seasons and episodes from every library appear as you type, grouped by kind. Tap one for its details and **Play**. A **show** lists its **seasons**; a season opens on its next episode to watch, with the rest of the season. Closing the details comes back to your results.
- Light on the remote: the server sends small posters, and only the visible ones are loaded.

### How "Play" works

| You set | Play does |
| :--- | :--- |
| Only `media_entity` | Opens the **Plex app** on the TV (`media_player.select_source` with `source`). You then pick the item there. |
| `play_entity` too | Starts **that exact item** (`media_player.play_media`). |

For `play_entity`, two options:

- **Home Assistant's Plex integration**: use the `media_player` of the TV's Plex app (*Plex client*). `play_content_type`: `video` (default). The Plex app must already be open on the TV: Home Assistant can't wake it.
- **Home Assistant's Apple TV integration**: use the Apple TV's `media_player` with `play_content_type`: `url`.

**On an Apple TV, Play only opens Plex.** Plex for Apple TV ignores the item in its links (`plex://preplay/…` and `plex://play/…` alike: the app opens on its home screen) and no longer shows up as a player that the server or Home Assistant's Plex integration could drive. Pick the film in the app. For an [Apple TV added in Astrion](Apple-TV), put it in `media_entity` and leave `play_entity` empty.

### Play with Rivulet on an Apple TV

[Rivulet](https://gurleystudios.pages.dev/rivulet) is a free Plex app for Apple TV that opens its own links: with `play_with: "rivulet"`, **Play** opens Rivulet on the Apple TV (`media_entity`, added in Astrion or Home Assistant's) right on the film or episode, **where you left off**. A series or a season opens its page in Rivulet.

1. Install Rivulet on the Apple TV and sign in to the same Plex server (it plays from the server it has selected).
2. In the card: **Play with › Rivulet on the Apple TV**. Nothing else to set.

### Play with MrMC on an Apple TV

[MrMC](https://mrmc.tv) (Kodi for Apple TV) can play the film itself, straight from your Plex server: with `play_with: "mrmc"`, **Play** opens MrMC on the Apple TV (`media_entity`) when it isn't on screen, waits for it (up to 20 s), then asks it to play the film's file.

1. In MrMC: *Settings › Services › Control*, turn on **Allow remote control via HTTP** (port 8080 by default, no user name or password).
2. In the card: **Play with › MrMC on the Apple TV**, the Apple TV's address (`mrmc_host`), and `media_entity` the Apple TV (added in Astrion or Home Assistant's), with `source` still `Plex`.

- MrMC gets a **temporary token** from your Plex server (`/security/token?type=delegation`), not your account's.
- A film or an episode plays; a series or a season has nothing to play: pick an episode.
- The film starts from the beginning: MrMC doesn't know where Plex stopped.
- If MrMC doesn't answer, the remote says so: check the HTTP control, and that MrMC is in the Apple TV's apps under that name (`mrmc_app`).

### Play on a box with Chromecast built-in

On an Android TV box with **Chromecast built-in** (a Xiaomi box, a Shield, a Google TV…), Home Assistant can cast the item itself, as the Plex app on a phone does: set `play_entity` to the box's **Google Cast** entity (Home Assistant's Google Cast integration finds it by itself) and `play_content_type` to `video`. Home Assistant's Plex integration must be set up too. The Plex app doesn't have to be open.

With the box's **Android TV** entity and `url` instead, **Play** opens the item's page in the Plex app (press Watch there): Plex for Android TV doesn't start playing from a link.

### Play on a Plex player, without Home Assistant

With `play_with: "player"` (1.6.4), **Play** goes straight from the remote to a **Plex player**: the Plex app on a TV (Samsung, LG, Android TV, a Xiaomi box…), as when you cast from the Plex app on a phone. No Home Assistant, no `play_entity`.

1. On the TV, open Plex and allow it to be controlled (Plex's settings, the option that lets a phone cast to it).
2. In the card: **Play with › A Plex player**, then **Find**: the players your Plex server and your Plex account know. Pick yours (`player`, its name as Plex shows it).

- The remote makes a play queue on your server, then asks the player to play it: at the player's own address, else through the server.
- Plex must be open on the TV: a TV in standby or with Plex closed isn't among the players.
- If it doesn't play, the remote says why (*not among your Plex players*, or the player's answer).
- A [Google Cast device](Google-Cast) added in Astrion is listed too (1.6.5): the film is cast to it through Plex's own receiver, as from a phone, without Home Assistant.
- **What it plays shows on the card (1.6.5, media remote card)**: while the card shows, the remote reads your Plex server's sessions every few seconds, as Home Assistant's Plex integration does, and the card turns to its player view: cover, title, synopsis, progress, play/pause, seek, next/previous. A film started or changed on the TV itself shows too. The player is `media_player.astrion_plex_<name>` (`media_player.astrion_plex_tv_2025` for *TV 2025*): usable as any card's *What plays, from* (`now_playing_entity`). Nothing is read while no such card shows, nor with the screen off.

## ⚙️ Options Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | — | `plex` |
| `host` | string | the remote's | Plex server address, e.g. `http://192.168.1.20:32400`. Leave it out to use the remote's Plex server (below). |
| `token` | string | the remote's | Your **X-Plex-Token**. Leave it out with `host`. |
| `media_entity` | string | — | The TV's `media_player`, to open the Plex app. **Required.** |
| `source` | string | `Plex` | Name of the Plex app in that player's source list. |
| `play_entity` | string | — | A `media_player` that can play a Plex item, see above. |
| `play_content_type` | string | `video` | `url` for Home Assistant's Apple TV integration. |
| `play_with` | string | — | `rivulet` or `mrmc`: Rivulet or MrMC on the Apple TV plays the item; `player` (1.6.4): a Plex player, straight from the remote (above). |
| `player` | string | — | With `play_with: "player"`: the Plex player's name (or id), as **Find** lists them. |
| `mrmc_host` | string | — | The Apple TV's address, for MrMC. **Required** with `play_with: "mrmc"`. |
| `mrmc_port` | int | `8080` | MrMC's HTTP control port. |
| `mrmc_app` | string | `MrMC` | MrMC's name in the player's source list. |
| `show_on_deck` | bool | `true` | The *On Deck* row. |
| `show_recently_added_movies` | bool | `true` | The *Recently added movies* row. |
| `show_recently_added_shows` | bool | `true` | The *Recently added TV shows* row. |
| `items_per_row` | int | `12` | Posters per row, 1 to 30. |
| `show_search` | bool | `true` | The **Search** button. |

### Finding your token

The easiest way, from a computer:

1. Go to **[app.plex.tv](https://app.plex.tv)** and sign in.
2. Press **F12** (developer tools) and open the **Console** tab.
3. Type this and press Enter:

   ```text
   localStorage.getItem('myPlexAccessToken')
   ```

4. Your token appears between quotes. Copy it without the quotes.

   If Chrome refuses to paste into the console, type `allow pasting` first, or type the line by hand.

Other way: open any item › **⋯** › **Get Info** › **View XML**. The token isn't in the XML itself but at the **end of the new tab's address**: `…&X-Plex-Token=…`.

> ⚠️ A token starting with **`claim-`** is not the right one: it's a short-lived code for linking a server to an account, and it stops working after a few minutes.
>
> 🔒 **Keep the token off `dashboard.json`.** On the remote's [web page](Web-Page), **Devices › Plex server**: the address, the token, **Test**, **Save**. The token stays on the remote, never shown again. Then leave **Server address** and **Token** empty in the card: it uses the remote's server. A card that still has its own `host` / `token` keeps them: its token is then in `dashboard.json` and in anything you export or share, so edit the card and empty both fields.

> 🎬 **What's playing.** With the server set there, a film or series this server plays shows its own synopsis, year, rating and poster in the [media remote card](Card-MediaRemote)'s player view and the player's details, whatever player it plays on (Plex first, else [TMDB](TMDB); or one of them only: see [TMDB](TMDB#plex-first-or-tmdb-only)).

## 📄 JSON Configuration Example

```json
{
  "type": "plex",
  "options": {
    "host": "http://192.168.1.20:32400",
    "token": "YOUR_PLEX_TOKEN",
    "media_entity": "media_player.living_room_tv",
    "play_entity": "media_player.plex_living_room_tv",
    "show_recently_added_shows": false,
    "items_per_row": 15
  }
}
```

See also: [Card Media player](Card-MediaPlayer) · [Apple TV](Apple-TV)
