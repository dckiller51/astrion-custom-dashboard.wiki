> **Beta** (1.6.5). Tell us how it goes with your devices.

Astrion can **control your Google Cast devices directly** on your network, without Home Assistant: a Chromecast, a Google TV, an Android TV box or TV with **Chromecast built-in** (Xiaomi, Shield, Sony, Philips…), a Nest speaker. It talks to them the way a phone does when it casts: locally, on port 8009.

## Add your devices

On the remote's [web page](Web-Page) › **Direct devices** › **Players** › **+ Add Google Cast devices**:

1. Turn the devices on. The remote looks for them on its Wi-Fi network and lists them, with their model.
2. If none shows up (some routers block the search), type the device's **IP address** (Google Home app › the device › *Settings › Device information*), then **Find devices**.
3. Untick the ones you don't want, **Add the devices ticked**.

Each one becomes `media_player.cast_<name>` (`media_player.cast_salon`, `media_player.cast_boitier_tv_xiaomi`…). A device that changes address (DHCP) is found again by itself. A Cast speaker group isn't listed: add its speakers.

## What you get

| | |
| :--- | :--- |
| **What runs** | The app (Netflix, YouTube, Plex, Spotify…) as `app_name` |
| **What plays** | Title, artist or series, season and episode, picture, progress, when the app tells it (YouTube, Plex, Spotify, most music apps) |
| **Controls** | Play/pause, stop, seek, previous/next when the app has a queue |
| **Volume** | The device's volume and mute |
| **Browse, Search** | Radios (below) |
| **Turn on / off** | *Turn on* starts the device's own player (as Home Assistant does); *Turn off* quits the app: the device goes back to its idle screen |
| **Play media** | `media_player.play_media` with an address (`http://…/film.mp4`, a radio stream…) plays it with the device's own player |

States: **off** (its idle screen, nothing running), **on** (an app that says nothing of what it plays), **playing**, **paused**, **buffering**, **unavailable** (not answering: unplugged, asleep).

## Radios

On a media player card with a Cast device (a Nest speaker, a Nest Hub…):

- **Browse** lists the most listened-to radios of your country (the remote's language decides which one).
- **Search music** (tick it in the card) finds a station by name ("FIP", "France Inter") or by genre ("jazz", "rock").

The stations come from [radio-browser.info](https://www.radio-browser.info), a free, open directory of more than 50 000 radios, no account needed. A station plays on the device with its name and logo.

## Plex on a Cast device

On the [Plex card](Card-Plex) or the [media remote card](Card-MediaRemote): **Play with › A Plex player**, then **Find**: your Cast devices are listed with the Plex players (*Google Cast*). **Play** casts the film to the device through Plex's own receiver, as the Plex app on a phone does, straight from your Plex server.

The device reads the film itself: if it can't play its format, your Plex server converts it on the fly (*transcoding*), which an older NAS may not keep up with. A box whose Plex app plays it directly is then better driven through its [Android TV](Android-TV) pairing (the film's page opens in the Plex app).

## Good to know

- **Updates at once**: the device tells every change itself, no polling. While the remote's screen is off, it disconnects, and reconnects when you pick it up.
- **Some apps say nothing** of what they play (Netflix, most TV apps): the device shows **on** with the app's name, and its controls may not apply.
- **The TV itself** (input, power) isn't driven by Google Cast: use its [Android TV](Android-TV) pairing for that, next to this one.

## In cards

- **[Media player](Card-MediaPlayer)** and **[Media remote](Card-MediaRemote)**: pick `media_player.cast_…` as the entity, or as `now_playing_entity` to show what an Android TV box plays on its remote card.
- Buttons, [hotkeys](Hotkeys) and [Activities](Activities) can call `media_player.media_play_pause`, `media_player.volume_set`, `media_player.turn_off`, `media_player.play_media`…

## Troubleshooting

- **No device found**: check the device is on, and on the same network as the remote (not a guest Wi-Fi). Some routers block the search between Wi-Fi and wired devices: type its IP address instead. The remote's log says what the search saw (lines `CastDiscovery`).
- **Unavailable**: unplugged or asleep (a TV in standby): it comes back by itself, within a minute.
- **Logs**: the remote's log (*Settings › Save the log*), lines `Cast`.
