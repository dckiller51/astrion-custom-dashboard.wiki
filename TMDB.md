**Films & series (TMDB)** (1.5.9): with your own free [TMDB](https://www.themoviedb.org) token, the remote finds what your media players play and gives every card its **poster, year, rating and synopsis**. Nothing to set up in Home Assistant.

*Zavie's idea: he first built it with Home Assistant ([the recipe](Recipe-Media-Sheet-TMDB)).*

## Set it up

1. A free account on themoviedb.org, then *Settings › API*: ask for access (developer, personal use), then copy the **API Read Access Token** (a long string starting with `eyJ`; an older 32-character v3 key works too).
2. On the remote's [web page](Web-Page): **Devices › Films & series (TMDB)**, paste the token, choose the language of titles and synopses (by default the remote's), **Save**. The remote uses it right away.
3. **Try a title** searches TMDB from there: the poster, year, rating and synopsis it finds.

The token stays on the remote: the web page never shows it again (*Saved ✓*), and only TMDB sees it. **Remove the token** turns TMDB off.

## What you get

While a media player plays a film or a series (`playing` / `paused`), it gets:

| Attribute | |
|---|---|
| `astrion_overview` | The synopsis |
| `astrion_year` | The year (release, or first episode) |
| `astrion_rating` | TMDB's rating, out of 10 |
| `astrion_poster` | The poster's address |
| `astrion_tmdb_title` | The title TMDB found |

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
- One search per title, kept in memory while the remote runs.

## Limits

- A player that sends no title can't be looked up: Netflix on an Apple TV (the [media remote card](Card-MediaRemote) shows your Netflix shortcut instead), a Samsung TV without Plex, an Android TV box.
- TMDB takes its best match: an ambiguous or very short title can find the wrong film.
- Live TV and sport don't always find anything.

## Troubleshooting

| Symptom | What to do |
|---|---|
| *token refused* when testing, or *TMDB refused the token* in the log | Copy the token again (the read access token, not the API key's page link) |
| *TMDB didn't answer* | The remote can't reach `api.themoviedb.org` (no internet, a firewall) |
| Nothing shows for a film | Check what the player sends: *Developer tools › States* in Home Assistant (`media_title`, `media_series_title`, `app_name`), and try that title on the web page |

*This product uses the TMDB API but is not endorsed or certified by TMDB.*
