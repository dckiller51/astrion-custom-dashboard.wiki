Two on-screen remotes: one for an **Android / Google TV** (through Home Assistant, or [paired directly](Android-TV)), one for an **Apple TV**, paired directly or through Harmony.

- [📺 TV Remote Card (`tv_remote`)](#-tv-remote-card-tv_remote)
- [🍎 Apple TV Remote Card (`apple_tv_remote`)](#-apple-tv-remote-card-apple_tv_remote)

---

## 📺 TV Remote Card (`tv_remote`)

A D-pad remote for a TV exposed in Home Assistant as a `remote.*` entity, typically the **Android TV Remote** integration, an [Android TV](Android-TV), a [Zidoo](Zidoo-and-Eversolo) or an [Apple TV](Apple-TV) added in Astrion. Every key calls `remote.send_command` on that entity.

> This card works with a `remote.*` entity: from Home Assistant, or from an Android TV [paired directly with Astrion](Android-TV) *(no Home Assistant needed)*. For an IR or Harmony TV, use a [Button grid](Card-ButtonGrid) and the remote's physical keys ([Hotkeys](Hotkeys)).

### 📸 Preview

<table>
  <tr>
    <td align="center"><img src="images/cards/tv_remote/tv_remote_card_default.png" width="220" alt="Classic layout"><br><sub>Classic layout</sub></td>
    <td align="center"><img src="images/cards/tv_remote/tv_remote_card_default_max.png" width="220" alt="Classic, with what's playing"><br><sub>Classic, with what's playing</sub></td>
    <td align="center"><img src="images/cards/tv_remote/tv_remote_card_default_screen.png" width="220" alt="Classic, on the remote"><br><sub>Classic, on the remote</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/cards/tv_remote/tv_remote_card_full.png" width="220" alt="Full layout"><br><sub>Full layout</sub></td>
    <td align="center"><img src="images/cards/tv_remote/tv_remote_card_full_max.png" width="220" alt="Full, with −10 s / Play-Pause / +10 s"><br><sub>Full, with −10 s / Play-Pause / +10 s</sub></td>
    <td align="center"><img src="images/cards/tv_remote/tv_remote_card_full_mini.png" width="220" alt="Full, without them: bigger D-pad"><br><sub>Full, without them: bigger D-pad</sub></td>
  </tr>
</table>

### ✨ Features & Possibilities

- Header with the TV's name and a **power** button.
- **D-pad** with OK, then **Back**, **Home** and **Menu**.
- **Volume row**: − / mute / +, sent to the TV, or to another `remote` entity such as your soundbar's (`mute_entity`). Can be hidden.
- **Now playing strip**: the app in front, with the icon you gave it in the card, and a play/pause button. With a player that knows more (Cast, Plex, Kodi… from Home Assistant, set in `now_playing_entity`): title, cover and progress. Hidden while the TV is off.
- **Playback row** *(optional)*: rewind / play-pause / fast forward.
- **Full layout**: like the Apple TV card's — large cover, title, a progress bar you drag to move in the video, −10 s / Play-Pause / +10 s (can be hidden for a bigger D-pad), app icons, and a round D-pad between back / home / menu and the volume buttons, sized to fit the screen.
- **App shortcuts**: each launches an app on the TV (`media_player.play_media` with `media_content_type: app`) or calls any service you give it. As text buttons, two per row, or as **icons** with their name: your own icon (uploaded to the remote, or a URL), or the app's initials on a colored tile.
- **Every command can be renamed** with `commands`, for TVs whose `remote` entity uses other names.
- **Builder**: the app buttons are picked from the device's own apps first, then a list of common Android TV apps (or any package name); **This device's apps** fills them in one click *(when the builder is opened from the remote)*. The commands come from the Android TV command list.

### ⚙️ Options Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | — | `tv_remote` |
| `remote_entity` | string | — | The `remote.*` entity. **Required.** |
| `name` | string | `TV` | Title of the card. |
| `media_entity` | string | `media_player.<same name as remote_entity>` | The TV's `media_player`, used by the `{ name, app }` buttons. The default is what the Android TV Remote integration creates. |
| `show_volume` | bool | `true` | The volume row. Off, the now-playing pop-up has none either. |
| `mute_entity` | string | `remote_entity` | The `remote.*` entity the volume row is sent to, e.g. a soundbar's. |
| `apps` | list | Netflix, YouTube, Prime Video, Plex (a [Zidoo](Zidoo-and-Eversolo)'s own apps for a Zidoo) | `{ "name", "app" }` (Android package name), or `{ "name", "service", "entity_id", "data" }`. Optional `icon` (`/sdcard/astrion/icons/xxx.png` or a URL) and `color` (`#RRGGBB`, the tile behind the initials): shown with `apps_style: icons` (in the builder, *Applications › Icons*); text buttons stay text. `[]` for none. |
| `layout` | string | `classic` | `classic`: the remote first, now playing on one line. `full`: large cover, progress bar to drag, −10 s / Play-Pause / +10 s, app icons, then a round D-pad between back / home / menu and the volume buttons, sized to fit the screen. |
| `show_skip` | bool | `true` | Full layout: the −10 s / Play-Pause / +10 s row. Without it the D-pad gets bigger; the progress bar still seeks. |
| `show_dpad` | bool | `true` | `false` hides the D-pad, e.g. when the remote's own arrow keys drive the TV through [hotkeys](Hotkeys). Back / home / menu and the volume stay, as rows. |
| `show_browse` | bool | `true` | A **Browse** button in the header, for a [Zidoo or an Eversolo added in Astrion](Zidoo-and-Eversolo#library): the Zidoo's films and series, the Eversolo's music |
| `show_sources` | bool | `true` | A button in the header opens every source / app of `media_entity` in a pop-up (tiles with the card's app icons, or the icon [uploaded](Web-Page#icons) with the app's name, e.g. `Netflix.png`, `disney.png` for *Disney+*; the current one outlined). The card's own `apps` come first, in their order, then the player's other sources; a tap selects it; the remote's buttons (hotkeys) keep working while it is open, BACK closes it. Only shown when the player gives a `source_list` (Zidoo, Apple TV, Android TV, a TV's or amplifier's inputs…). |
| `show_apps` | bool | `true` | `false`: no app shortcuts on the card; its `apps` still set the order and icons of the sources pop-up. |
| `show_keypad` | bool | `false` | A button in the header opens a 0–9 keypad, for channels or a Zidoo's skip speed. By default each digit goes to `remote_entity` and OK sends the card's `center` command; the `keypad_*` options below send it elsewhere. |
| `keypad_entity` / `keypad_remote_device` | string | — | Another `remote` entity for the digits; `keypad_remote_device` adds `device` (Home Assistant's Harmony remote). |
| `keypad_ir_device` | string | — | An [IR device](IR-Devices) id: the digits go through the remote's blaster or its extender. |
| `keypad_harmony_device` / `keypad_hub` | string | — | A Harmony device id (and its hub, else the first one). |
| `keypad_commands` | object | — | What each key sends, e.g. `{"1": "Num1", "ok": "Select"}`; a digit sends itself by default. |
| `apps_style` | string | `buttons` | `buttons`: text buttons, two per row. `icons`: icons with their name, up to 5 per row. |
| `show_now_playing` | bool | `true` | The now-playing strip. |
| `now_playing_entity` | string | `media_entity` | The `media_player` the strip shows, e.g. the TV's Cast or Plex player from Home Assistant. |
| `now_playing_tap` | string | — | A tap on the cover or title of what plays opens the **media player view** in a pop-up (large cover, progress bar, controls, browse); it closes by itself when playback ends (the strip goes away). `"none"`: the tap does nothing. |
| `show_transport` | bool | `false` | The rewind / play-pause / fast-forward row. |
| `commands` | object | Android TV names | Override a key's command: `power`, `up`, `down`, `left`, `right`, `center`, `back`, `home`, `menu`, `volume_up`, `volume_down`, `mute`, `play_pause`, `rewind`, `fast_forward`. Defaults: `POWER`, `DPAD_UP`, `DPAD_DOWN`, `DPAD_LEFT`, `DPAD_RIGHT`, `DPAD_CENTER`, `BACK`, `HOME`, `MENU`, `VOLUME_UP`, `VOLUME_DOWN`, `MUTE`, `MEDIA_PLAY_PAUSE`, `MEDIA_REWIND`, `MEDIA_FAST_FORWARD`. |

### 📄 JSON Configuration Example

```json
{
  "type": "tv_remote",
  "options": {
    "name": "Living room TV",
    "remote_entity": "remote.living_room_tv",
    "mute_entity": "remote.soundbar",
    "apps_style": "icons",
    "apps": [
      { "name": "myCANAL", "app": "com.canal.android.canal", "icon": "/sdcard/astrion/icons/mycanal.png" },
      { "name": "Netflix", "app": "com.netflix.ninja", "color": "#B3261E" },
      { "name": "YouTube", "app": "com.google.android.youtube.tv" },
      { "name": "Plex", "app": "com.plexapp.android" },
      { "name": "Sonos night", "service": "script.sonos_night_mode" }
    ]
  }
}
```

💡 **Title and cover with an Android TV paired directly**: install the [Astrion TV Helper](Android-TV#astrion-tv-helper-title-cover-any-app) on the TV. The Android TV remote protocol (the Google TV app's) only tells which app is in front, not what it plays; the helper reads it on the TV. Some apps share nothing (myCANAL only says playing / paused). With Home Assistant, a richer player (Cast, Plex, Kodi…) can also go in `now_playing_entity`.

💡 A card without `media_entity` uses the `media_player` with the same name as its `remote`: set `media_entity` if your TV's has another name.

---

## 🍎 Apple TV Remote Card (`apple_tv_remote`)

An Apple TV remote with a touch-style clickpad, what's playing, and app shortcuts. It drives the Apple TV in one of two ways:

| | **Direct** (`appleTv`) | **Through Harmony** (`hub` + `deviceId`) |
| :--- | :--- | :--- |
| Setup | Pair the Apple TV on the remote ([Apple TV](Apple-TV)) | The Apple TV is a device of your Harmony hub |
| Now playing, artwork, progress | ✅ | Only if you give a Home Assistant `entity` |
| ±10 s on the clickpad, context menu | ✅ | — |
| App shortcuts | ✅ | Only with an `entity` |

### 📸 Preview

<!-- Add screenshots: classic, compact, full layouts, builder form -->

### ✨ Features & Possibilities

- **Three layouts**:
  - **Classic** *(default)*: a large clickpad, your buttons as pills, a play/pause button, then the apps. No now playing.
  - **Compact**: what's playing on a one-line strip, the clickpad, one row of round buttons, then the apps. Sized to fit the page.
  - **Full**: a whole-page remote with artwork, title and progress on top. Under the clickpad, −10 s / play-pause / +10 s with your first two buttons around them; the next ones (up to 6) go in side columns.
- **Clickpad** *(direct)*: tap = select, **hold the centre** = context menu, **hold left / right** = −10 s / +10 s.
- **Now playing** (compact and full): artwork and title. In the full layout, **drag the progress bar** to seek, when the app allows it.
- **Buttons of your choice**, see the list below.
- **App shortcuts** (needs a `media_player`, see `entity`): up to 5 (6 in compact). Each opens an app by its source name; shows its icon, or its initials on a colour. The full layout shows their labels.
- The builder preview shows the layout you chose.

### ⚙️ Options Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | — | `apple_tv_remote` |
| `appleTv` | string | — | **Direct** mode: the paired Apple TV, `media_player.appletv_…`. |
| `hub` | string | default hub | **Harmony** mode: the hub. |
| `deviceId` | string | — | **Harmony** mode: the Apple TV's Harmony device id. |
| `entity` | string | `appleTv` | `media_player` used for now playing and apps. In Harmony mode, set it to the Apple TV's Home Assistant entity to get them. |
| `layout` | string | `classic` | `classic`, `compact` or `full`. |
| `showArtwork` | bool | `true` | Show the artwork. |
| `showProgress` | bool | `true` | Show the progress bar. |
| `showSkip` | bool | `true` | ±10 s buttons and clickpad holds. Direct mode only. |
| `showApps` | bool | `true` | `false`: no app shortcut row; `apps` still set the order and icons of the **Apps (pop-up)** button's pop-up. |
| `showClickpad` | bool | `true` | `false` hides the clickpad, e.g. when the remote's own arrow keys drive the Apple TV, or for a card used only for what's playing and the apps. In the full layout, the buttons that sat beside it become one row. |
| `buttons` | list | see below | Ids of the buttons to show, in order. |
| `apps` | list | — | `{ "source", "label", "icon", "color" }`. `source` is the app name exactly as the Apple TV lists it (its *source list*). |

**Button ids**: `Menu`, `Home`, `SeekBackward`, `SeekForward`, `Rewind`, `FastForward`, `Previous`, `Next`, `Siri`, `Screensaver`, `Guide`, `VolumeUp`, `VolumeDown`, `ControlCenter`, and `AppPicker`: not a command, it opens every app of the Apple TV (`source_list`) in a pop-up.

**Default buttons**: `Menu`, `Home` (classic and full) · `Menu`, `SeekBackward`, `SeekForward`, `Home` (compact).

### 📄 JSON Configuration Example

Direct, full page:

```json
{
  "name": "Apple TV",
  "cards": [
    {
      "type": "apple_tv_remote",
      "options": {
        "appleTv": "media_player.appletv_living_room",
        "layout": "full",
        "buttons": ["Menu", "Home", "Siri", "ControlCenter", "Previous", "Next"],
        "apps": [
          { "source": "Netflix", "icon": "/sdcard/astrion/icons/netflix.png" },
          { "source": "YouTube", "color": "#FFCC0000" },
          { "source": "Disney+", "label": "Disney" },
          { "source": "Infuse 7", "label": "Infuse" }
        ]
      }
    }
  ]
}
```

Through Harmony, compact, with now playing from Home Assistant:

```json
{
  "type": "apple_tv_remote",
  "options": {
    "hub": "salon_hub",
    "deviceId": "62845790",
    "entity": "media_player.living_room_apple_tv",
    "layout": "compact"
  }
}
```

💡 Bind the remote's physical D-pad, OK and Back keys to the Apple TV in [Hotkeys](Hotkeys), so you don't have to look at the screen.

See also: [Apple TV](Apple-TV) · [Harmony](Harmony) · [Card Media player](Card-MediaPlayer)
