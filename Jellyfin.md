> New in 1.6.7 (beta). Tell us how it goes with your Jellyfin apps: which TV or box, which app.

Astrion can **follow and control your Jellyfin apps directly**, through your Jellyfin server, like Jellyfin's own phone app does: no Home Assistant needed. Every Jellyfin app that can be remote-controlled (Jellyfin for Android TV, Fire TV, webOS, Tizen, a computer…) becomes a media player on the remote, and the media player card can browse your library and start a film or an episode on it.

## Set up the server

On the remote's [web page](Web-Page) › **Jellyfin server**:

1. **Server address**: e.g. `http://192.168.1.10:8096`.
2. **API key**: in Jellyfin, *Dashboard › API Keys › +*, any name (e.g. *Astrion*). Paste it here. It stays on the remote: it's never sent back to the web page nor written in your dashboard.
3. Click **Test**: the server's name shows, and **Library of** lists its users. Pick the one whose library you want to browse.
4. Click **Save**.

Then **open Jellyfin on your TV**: within a few seconds, it shows up under **Jellyfin apps** with its entity, e.g. `media_player.jellyfin_living_room_tv`. Its entity stays when the app is closed (it's then *off*), so your cards keep working.

## What you get

Each Jellyfin app is a `media_player`:

| | |
| :--- | :--- |
| **State** | *playing*, *paused*, *idle* (open, nothing playing), *off* (closed) |
| **What plays** | Title, series, season and episode, artist and album for music, poster, duration and progress |
| **Controls** | Play / pause, seek, next / previous, stop |

In a **[Media player card](Card-MediaPlayer)** on that entity:

- **Browse** opens your library: *Continue watching* first, then your libraries (films, series, music…), a series' seasons and episodes. A tap on a film, an episode or a song plays it on that app.
- **Search** finds films, series, episodes, albums, songs and artists.
- A **series** plays from its **next episode** (Jellyfin's *Next up*), else from its first.

With a [TMDB key](TMDB) set, the card can also show the synopsis and rating of what plays.

## Good to know

- The remote reads the server every 3 seconds while something plays, every 10 seconds otherwise, and not at all while its screen is off.
- An app shows up once it has been **open** while the remote follows the server. A TV whose Jellyfin app is closed can't be told to play: open the app first (an [Activity](Activities) can launch it).
- Volume stays on your TV or amplifier: Jellyfin apps on TVs don't take volume commands.

## Troubleshooting

| What you see | Try |
| :--- | :--- |
| *No Jellyfin server answers at … with this key* | Check the address (with `http://` and the port, `8096` by default) and the API key |
| My TV isn't listed | Open Jellyfin on it and wait a few seconds; in Jellyfin's *Dashboard*, check it's listed under *Active devices* |
| Browse is empty | Pick the right user under **Library of**, then **Save** |
| A tap does nothing | The app must be open; the log tells when it isn't |
