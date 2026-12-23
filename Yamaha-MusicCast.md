> New in 1.6.6 (beta). Tell us how it goes with your device: its model helps.

Astrion can **control a Yamaha MusicCast device directly**, over your network, like the MusicCast app: no Home Assistant, no pairing. AV receivers (RX-V, RX-A, TSR…), sound bars (YAS, SR…), speakers (MusicCast 20, 50…), streamers and amplifiers (WXAD, WXA, R-N…): any device the MusicCast app drives. The device and the remote must be on the **same network**.

## Add a device

On the remote's [web page](Web-Page) › **Direct devices** › **Audio** › **+ Add Yamaha MusicCast device**:

1. Type its **IP address** (MusicCast app › the device › *Settings* › *Network*, or your router's list of devices). Give it a name (e.g. *Living room*), or leave it empty to use the model's name.
2. Click **Add**: the remote finds its model and its zones.

The list then shows the device, its entity (`media_player.musiccast_living_room`), its other zones' entities, what it plays and its state.

**To turn it on from Astrion**, the device must answer while in standby: turn on its **Network Standby** (MusicCast app › the device › *Settings*, or the receiver's *Setup › Network*).

## What you get

Each **zone** becomes a `media_player` that Astrion answers itself, shaped like Home Assistant's MusicCast one:

| Entity | |
| :--- | :--- |
| `media_player.musiccast_<name>` | The main zone |
| `media_player.musiccast_<name>_zone2` (`_zone3`, `_zone4`) | A receiver's other zones, when it has them |

Each one has: on / standby, volume (`volume_level`, up / down, set) and mute, `source` and a `source_list` of its **inputs** (with the names given in the MusicCast app), `sound_mode` and a `sound_mode_list` of its **sound programs** (Straight, 7ch Stereo, Movie…), when the zone has them.

On a **network input** (net radio, Spotify, AirPlay, a music server, USB, Bluetooth…), what plays shows too: title, artist, album, cover, progress, with play / pause, stop, next / previous, shuffle and repeat. The entity is then *playing* or *paused*.

**Presets**: the device's presets (its favourite radios and playlists, saved in the MusicCast app) are in the media player card's **Browse** (1.6.7): a tap plays one. A button can play one too: service `media_player.play_media`, data `{"media_content_id": "presets:2"}` (the preset's number), or `media_player.select_source` with its name.

They're added to the device catalogue, so the builder offers them everywhere:

| Card / feature | With a MusicCast device |
| :--- | :--- |
| **[Media player card](Card-MediaPlayer)** | Power, volume slider, mute, input, sound program; on a network input, the cover and the play controls |
| **[Source select card](Card-SourceSelect)** | Switch input |
| **Hotkeys** | *Device* › the MusicCast zone: volume up / down, mute, power, play / pause, next… (1.6.7) |
| **Activities** | Section *Speakers, MusicCast & Cast*: on when the Activity starts, standby when it ends, an input or a preset (1.6.7) |

## Good to know

- The remote reads the device every 3 seconds while a zone is on, every 15 seconds in standby, and not at all while its screen is off.
- Renaming the device in Astrion keeps its entity ids, so your cards keep working.
- The tuner (FM / DAB) shows as an input; its station isn't shown yet.

## Troubleshooting

| What you see | Try |
| :--- | :--- |
| *No Yamaha MusicCast device answers at …* | Check the address; the device must be on, or in standby with *Network Standby* on |
| It can't be turned on | Turn on *Network Standby* (see above) |
| An input or a sound program is missing | The remote lists what the device says the zone has; renamed inputs take the MusicCast app's names |
