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

## ⚙️ Options Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | — | `plex` |
| `host` | string | the remote's | Plex server address, e.g. `http://192.168.1.20:32400`. Leave it out to use the remote's Plex server (1.5.9, below). |
| `token` | string | the remote's | Your **X-Plex-Token**. Leave it out with `host`. |
| `media_entity` | string | — | The TV's `media_player`, to open the Plex app. **Required.** |
| `source` | string | `Plex` | Name of the Plex app in that player's source list. |
| `play_entity` | string | — | A `media_player` that can play a Plex item, see above. |
| `play_content_type` | string | `video` | `url` for Home Assistant's Apple TV integration. |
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
> 🔒 **Keep the token off `dashboard.json` (1.5.9).** On the remote's [web page](Web-Page), **Devices › Plex server**: the address, the token, **Test**, **Save**. The token stays on the remote, never shown again. Then leave **Server address** and **Token** empty in the card: it uses the remote's server. A card that still has its own `host` / `token` keeps them: its token is then in `dashboard.json` and in anything you export or share, so edit the card and empty both fields.

> 🎬 **What's playing (1.5.9).** With the server set there, a film or series this server plays shows its own synopsis, year, rating and poster in the [media remote card](Card-MediaRemote)'s player view and the player's details, whatever player it plays on (Plex first, else [TMDB](TMDB); or one of them only: see [TMDB](TMDB#plex-first-or-tmdb-only)).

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
