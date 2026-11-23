> **Beta** (1.6.3). Tell us how it goes with your speakers.

Astrion can **control your Sonos speakers directly** on your network, without Home Assistant and without a Sonos account: what plays, the controls, the volume, the sources and the groups, from the [media player](Card-MediaPlayer), [media remote](Card-MediaRemote) and [speaker group](Card-SpeakerGroup) cards.

Everything stays local: the remote talks to the speakers on your network (port 1400), as the Sonos app does.

## Add your speakers

On the remote's [web page](Web-Page) › **Direct devices** › **Audio** › **+ Add Sonos speakers**:

1. The remote looks for your speakers on the network and lists them all, with their model.
2. If none shows up (some routers block the search), type **one** speaker's IP address and **Find speakers**: the others are found through it. The address is in the Sonos app › *Settings › System › About my system*.
3. Untick the ones you don't want, **Add the speakers ticked**.

Each speaker becomes `media_player.sonos_<room>` (`media_player.sonos_salon`, `media_player.sonos_cuisine`…). A stereo pair, a Sub or surrounds show as their room, once.

A speaker that changes address (DHCP) is followed: nothing to do.

## What you get

| | |
| :--- | :--- |
| **What plays** | Title, artist, album, cover, progress; a radio's station and its current song |
| **Controls** | Play/pause, stop, next, previous, seek, shuffle, repeat |
| **Volume** | Each speaker's own volume and mute, as in the Sonos app |
| **Sources** | **TV** (on a soundbar), **Line-in** (on speakers that have one), and your **Sonos favourites** (radios, playlists, albums) |
| **Browse** | The media player's *Browse* lists your Sonos favourites, with their covers |
| **Groups** | `group_members` like Home Assistant's: the [speaker group](Card-SpeakerGroup) card ticks a speaker to group it with the master, unticks it to take it out |

A grouped speaker shows what its group plays; play/pause, next and the source act on the whole group, the volume on the speaker alone.

## Good to know

- **Updates every 2 seconds while music plays**, every 5 seconds otherwise, nothing while the remote sleeps. A change made in the Sonos app shows within those few seconds, not instantly.
- **A portable speaker asleep** (Roam, Move) shows as **unavailable**, and comes back by itself within half a minute once it's awake.
- **Favourites** are the ones in the Sonos app (*My Sonos*): add a radio or a playlist there to have it on the remote. A favourite from a streaming service plays as long as that service is set up in the Sonos app.
- **Search music** isn't available for Sonos: play from your favourites.

## In cards

- **[Media player](Card-MediaPlayer)**: pick `media_player.sonos_…` as the entity.
- **[Media remote](Card-MediaRemote)**: the same; its **Sources** button lists the TV, the line-in and the favourites.
- **[Speaker group](Card-SpeakerGroup)**: the master and the speakers to group with it, as with Home Assistant's Sonos.
- Buttons, [hotkeys](Hotkeys) and [Activities](Activities) can call `media_player.select_source` with a favourite's name (`FIP`, `Chill`…), `media_player.volume_set`, `media_player.join`, and so on.

## Troubleshooting

- **No speaker found**: type one speaker's IP address. If it still fails, check the remote is on the same network as the speakers (not a guest Wi-Fi).
- **A favourite doesn't play**: open it once in the Sonos app; some services need to be signed in there again.
- **Logs**: the remote's log (*Settings › Save the log*), lines `Sonos`.
