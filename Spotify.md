> **Beta**. Tell us how it goes with your account and devices.

Astrion can **control Spotify directly**, without Home Assistant: what plays, the controls, the device it plays on, search and your playlists, from the [media player](Card-MediaPlayer) and [media remote](Card-MediaRemote) cards.

The remote **controls** Spotify: the sound comes out of your Spotify Connect devices (TV, Apple TV, receiver, speaker…), not out of the remote.

**Spotify Premium** is needed: Spotify asks for it to make the small app below, and to control playback.

## Add an account

It takes two steps, done once.

### 1. Make your Spotify app

Spotify gives no shared key: each user makes their own app (free, two minutes).

1. Go to [Spotify's developer dashboard](https://developer.spotify.com/dashboard) and sign in with your Spotify account.
2. **Create app**:
   - **App name** and **description**: anything (*Astrion*);
   - **Redirect URI**: exactly `http://127.0.0.1:8888/callback`, then **Add**;
   - tick **Web API**;
   - accept the terms, **Save**.
3. Open the app's **Settings** and copy its **Client ID** (32 letters and digits).

### 2. Sign in from the remote's web page

On the remote's [web page](Web-Page) › **Direct devices** › **Audio** › **+ Add Spotify account**:

1. Paste the **Client ID**, give the account a name (*Spotify*, *Xavier*…), click **Sign in to Spotify**.
2. Spotify opens in a new tab: **Agree**.
3. It then lands on a page that **doesn't load** (`127.0.0.1`): that's expected. Copy that page's **whole address** (it holds the sign-in code), paste it on the web page, **Finish**.

The account then shows with its Spotify name and its entity, `media_player.spotify_<name>`. The token Spotify gives stays on the remote.

## What you get

| | |
| :--- | :--- |
| **What plays** | Title, artist, album, cover, progress; nothing plays anywhere: *idle* |
| **Controls** | Play/pause, next, previous, seek, volume (when the device allows it), shuffle, repeat |
| **Source** | Your Spotify Connect devices: picking one moves the music there. Then your players that have the Spotify app (Apple TV, Android / Google TV, Samsung, LG… added in Astrion or from Home Assistant) even when Spotify doesn't list them: see below |
| **Search music** | Artists, albums, tracks and playlists (10 of each); a result plays at once, or joins the queue |
| **Browse** | Your playlists, and what played lately |

With no device playing, a play goes to the last one used.

### A TV or an Apple TV asleep

Spotify only lists the devices awake, with their Spotify app open: a TV in standby, or an Apple TV whose Spotify is closed, isn't among them. The remote offers them anyway, after Spotify's devices, under their name in Astrion. Picking one:

1. turns it on, if it's off;
2. opens its Spotify app;
3. waits for Spotify to list it (up to 25 seconds);
4. moves the music there.

No extra sign-in: the remote uses the connection it already has with the player. The player's Spotify app must be signed in to the same account. Once woken, the player is known under Spotify's name for it, and isn't offered twice.

## Use it

- **Media player card**: pick `media_player.spotify_…` as its entity; tick *Search music*.
- **Media remote card**: the same entity as its player, or as `now_playing_entity` to show what Spotify plays on a TV's card.
- **A button or a hotkey** that plays a playlist: *Call a service* `media_player.play_media` on the entity, with `media_content_id` the playlist's link (`https://open.spotify.com/playlist/…`) or URI (`spotify:playlist:…`).

## How it stays up to date

The remote asks Spotify every **3 seconds** while music plays, every **10 seconds** otherwise, and not at all while its screen is off a while. A change made from your phone shows within those seconds.

## Troubleshooting

| Symptom | What to do |
|---|---|
| *INVALID_CLIENT: Invalid redirect URI* | The app's Redirect URI must be exactly `http://127.0.0.1:8888/callback` |
| *this sign-in has expired* | Click **Sign in to Spotify** again, then paste the new address within 15 minutes |
| *PREMIUM_REQUIRED* | Spotify only lets Premium accounts control playback |
| Play does nothing | No device is awake: pick a player in *Source*, or open Spotify on the speaker once |
| A player picked in *Source* opens Spotify, but the music doesn't move | Its Spotify app is signed in to another account, or not at all: sign it in to yours |
| A speaker isn't offered | Only players that have the Spotify app are; a speaker asleep (Sonos, Bose…) shows once Spotify is opened on it |
| *not signed in* | Spotify withdrew the access (app deleted, password changed): add the account again |

The remote's log (*Settings › Save the log*) says what Spotify refused, if anything.
