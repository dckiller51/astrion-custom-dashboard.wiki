**Films & series (TMDB)**: with your own free [TMDB](https://www.themoviedb.org) token, the remote finds what your media players play and gives every card its **poster, year, rating and synopsis**. Nothing to set up in Home Assistant.

*Zavie's idea: he first built it with Home Assistant ([the recipe](Recipe-Media-Sheet-TMDB)).*

## Set it up

1. A free account on themoviedb.org, then *Settings › API*: ask for access (developer, personal use), then copy the **API Read Access Token** (a long string starting with `eyJ`; an older 32-character v3 key works too).
2. On the remote's [web page](Web-Page): **Devices › Films & series (TMDB)**, paste the token, choose the language of titles and synopses (by default the remote's), **Save**. The remote uses it right away.
3. **Try a title** searches TMDB from there: the poster, year, rating and synopsis it finds.

The token stays on the remote: the web page never shows it again (*Saved ✓*), and only TMDB sees it. **Remove the token** turns TMDB off.

## Plex first, or TMDB only

With a [Plex server set on the web page](Web-Page) (**Devices › Plex server**), what plays can come from Plex instead: when the server plays that title (on any player: an Apple TV with the Plex app, a TV, Home Assistant's Plex player), its own synopsis, year, rating and poster are used. Nothing to guess, no wrong film, and in your library's language. Choose it under **What's playing: synopsis and poster**:

| Choice | |
|---|---|
| **Plex first, else TMDB** (default) | Plex when the server plays it, otherwise a TMDB search |
| **Plex only** | Only what the Plex server plays; no TMDB token needed |
| **TMDB only** | Always a TMDB search, as before |

The poster comes through the remote's own web server (`/plex-art`), which adds the Plex token: it never shows in the attributes. `astrion_meta_source` says where the details came from (`plex` or `tmdb`).

## Live TV: the TV guide

For live TV, TMDB rarely knows the programme ("Journal 13h00"). With a [TV guide](TV-Guide) set on the web page, a player playing what's on air on one of its channels gets that programme's synopsis instead (`astrion_meta_source: epg`). The order is Plex, then the guide, then TMDB.

## What you get

While a media player plays a film or a series (`playing` / `paused`), it gets:

| Attribute | |
|---|---|
| `astrion_overview` | The synopsis |
| `astrion_year` | The year (release, or first episode) |
| `astrion_rating` | TMDB's rating, out of 10 |
| `astrion_poster` | The poster's address |
| `astrion_tmdb_title` | The title found (TMDB's, or Plex's) |
| `astrion_meta_source` | Where they came from: `plex` or `tmdb` |

- **[Media remote card](Card-MediaRemote)**: the player view shows the year, rating and synopsis under the title (`show_synopsis`, three lines, a tap shows it all), and the poster when the player sends no picture.
- **The player's details pop-up** (the ⋯ of the media remote's player view, a media player card's details): the same, under the title.
- **The poster** also fills in for a player without a picture on the [media player card](Card-MediaPlayer), the [TV / Apple TV remote cards](Card-Remote) and the dock clock.
- A player that already gives them (a [Zidoo added in Astrion](Zidoo-and-Eversolo)) keeps its own.

These attributes live on the remote: Home Assistant doesn't see them, so an [info card](Card-Info)'s Home Assistant templates can't use them (for a full-page sheet through Home Assistant, see [the recipe](Recipe-Media-Sheet-TMDB)).

## How the title is found

- A series by its series title (`media_series_title`); a season said after the name is taken off (*Ticaret - Saison 1* → *Ticaret*, a series); **HBO Max** sends the episode as the title and the series as the artist: the artist is used.
- Cleaned like Zavie's recipe: a studio's name in front (*Marvel Studios' Avengers* → *Avengers*); a file's name (*Gemini.Man.2019.2160p.mkv* → *Gemini Man*, 2019) with its year and quality tags.
- With a year, the film of that year first; a series is searched among series.
- Music (a music app, `media_content_type: music`) is left alone.
- **Streaming apps only**: a local library's player (Plex, Jellyfin, Emby, Kodi, CoreELEC, Movie Theater, Zidoo, Eversolo, by its app or its entity id) is not looked up on TMDB, its server knows what it plays. Plex set on the web page still answers for Plex.
- **An Apple TV or CANAL+ episode** gives *Saison 2, ép. 5* as its artist: it is looked up as a series, and `media_season` / `media_episode` are added, so the cards show **S2 · E5**.
- One search per title, kept in memory while the remote runs.

## Limits

- A player that sends no title can't be looked up: Netflix on an Apple TV (the [media remote card](Card-MediaRemote) shows your Netflix shortcut instead), a Samsung TV without Plex, an Android TV box.
- TMDB takes its best match: an ambiguous or very short title can find the wrong film.
- Live TV and sport don't always find anything.

## Troubleshooting

| Symptom | What to do |
|---|---|
| *token refused* when testing, or *TMDB refused the token* in the log | Copy the token again (the read access token, not the API key's page link) |
| *no answer* in the log | The remote can't reach `api.themoviedb.org` (no internet, a firewall), or the Plex server |
| A Plex film shows TMDB's details | The server didn't list it as playing when asked (a few seconds after the start): check **Test** under Plex server, and that the film plays from that server |
| A film on Plex, Kodi, a Zidoo… gets no synopsis with *TMDB only* | Expected: TMDB is for streaming apps; set the Plex server for Plex |
| Nothing shows for a film | Check what the player sends: *Developer tools › States* in Home Assistant (`media_title`, `media_series_title`, `app_name`), and try that title on the web page |

*This product uses the TMDB API but is not endorsed or certified by TMDB.*
