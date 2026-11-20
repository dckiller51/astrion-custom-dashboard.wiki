# 📺 TV guide (EPG)

The remote downloads a TV guide in **XMLTV** format once a day and keeps the channels you choose over the next two days. Then:

- **Each channel becomes an entity**, `sensor.epg_<channel>`: its state is what's on now, its attributes the times, the synopsis and what's next. Every card can show it.
- **Live TV gets its synopsis**: when a player plays a programme that's on air on a channel of the guide (an Apple TV on a live channel: "Journal 13h00"), its synopsis and picture come from the guide. The order is Plex, then the guide, then [TMDB](TMDB).

No Home Assistant, no token: just a source address.

## Set it up

On the [web page](Web-Page): **Devices › TV guide**.

1. **Source**: a preset or **Another XMLTV address**, then **Save**. The remote downloads the guide at once (a few seconds for the TNT, longer for a big guide).
2. **Channels**: once downloaded, the guide's channels are listed. Tick the ones to keep (the filter helps), then **Save** again.
   - Nothing ticked: every channel of a small guide (up to 60, the French TNT), none of a bigger one.
   - **150 channels at most**, and the page warns past 60: each channel is an entity updated every minute, with its programmes in the remote's memory. Keep the ones you watch.
3. **Download now** downloads it again at once; otherwise it's every day (when the last one is over 20 hours old).

The status line says when it was downloaded, its size, how many channels are kept and how many programmes.

**Export my channels** saves the source and the channels ticked as a file (`astrion-tv-guide.json`); **Import channels…** puts them back at once: after a mistake, after a reset, or on another remote.

## Sources

| Source | Address | Size |
|---|---|---|
| 🇫🇷 France, TNT | `https://xmltvfr.fr/xmltv/xmltv_tnt.xml.gz` (preset) | under 1 MB |
| 🇫🇷 France, all French channels | `https://xmltvfr.fr/xmltv/xmltv_fr.xml.gz` (preset) | 8 MB |
| 🇫🇷 France and abroad | `https://xmltvfr.fr/xmltv/xmltv.xml.gz` (preset) | 17 MB |

[XML TV Fr](https://github.com/racacax/XML-TV-Fr) is an open source project, its files are made again every night.

**Other countries**: any XMLTV guide works, `.xml` or `.xml.gz`, with **Another XMLTV address**. Some free guides, made by their own sites from what channels publish (Astrion has nothing to do with them; check that a file is up to date before relying on it):

| Country | Address |
|---|---|
| 🇬🇧 United Kingdom | `https://epgshare01.online/epgshare01/epg_ripper_UK1.xml.gz` |
| 🇩🇪 Germany | `https://epgshare01.online/epgshare01/epg_ripper_DE1.xml.gz` |
| 🇮🇹 Italy | `https://epgshare01.online/epgshare01/epg_ripper_IT1.xml.gz` |
| 🇪🇸 Spain | `https://epgshare01.online/epgshare01/epg_ripper_ES1.xml.gz` |
| Others | `epg_ripper_<CODE>1.xml.gz`: `US2`, `CA2`, `NL1`, `PT1`, `IE1`, `BE1`… |

Your IPTV provider's guide, Pluto TV's or Samsung TV Plus's (`https://i.mjh.nz/PlutoTV/gb.xml.gz`, `…/SamsungTVPlus/de.xml.gz`), or one you make yourself, work just as well.

> ⚠️ A big guide takes longer to download over 2.4 GHz Wi-Fi, but the remote reads it as it comes: its size doesn't matter for memory. Keep only the channels you watch.

## The entities

`sensor.epg_<channel id>`, the id in lower case: `France2.fr` → `sensor.epg_france2_fr`. The web page lists them under the channels.

| | |
|---|---|
| **State** | The title of what's on now (`unknown` between programmes) |
| `friendly_name`, `channel_name` | The channel's name |
| `channel_id` | Its XMLTV id |
| `entity_picture` | The channel's logo, when the guide has one |
| `title`, `sub_title`, `description`, `category`, `picture` | What's on now |
| `start`, `end` | Its times (ISO, the remote's time zone) |
| `progress` | How far it is, in % |
| `next_title`, `next_start`, `next_end`, `next_description` | What's next |

They're updated every minute. The [TV guide card](Card-TvGuide) lists them with logos, progress and what's next; an [Info card](Card-Info) or a [Monitor card](Card-Monitor) takes them too.

## What's playing live

A player playing a programme that's **on air now** on a kept channel, under the same title (case, accents and punctuation aside, give or take 10 minutes), gets the programme's synopsis and picture as `astrion_overview` / `astrion_poster`, with `astrion_meta_source: epg`, like [TMDB](TMDB) gives a film's. The [media remote card](Card-MediaRemote)'s player view and the player's details show it.

Plex comes first when the player plays Plex; TMDB only when the guide has nothing on air under that title.

## Troubleshooting

| | |
|---|---|
| *not downloaded: HTTP 404* | The address is wrong, or the file moved |
| *not an XMLTV guide* | The address gives something else (a web page, a `.zip`: use the `.xml.gz`) |
| No channels listed | It's downloading: wait a few seconds; or the guide has none |
| A channel shows `unknown` | Nothing on air in the guide right now, or its programmes stop before |
| Live TV still says *nothing found* | The player's title isn't the guide's (look at both), or that channel isn't kept |
