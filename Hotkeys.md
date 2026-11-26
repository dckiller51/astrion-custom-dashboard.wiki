Every physical button of the HA100 can do what you want, with a **short** and a **long** press, on **every page** or only **on one page**.

Set them up in the [builder](Builder), section **1. Hotkeys**. They are saved in `dashboard.json` as `hotkeys` / `longHotkeys`, either global or inside a page.

## The keys

| Builder name | Key id | | Builder name | Key id |
| :--- | :--- | :--- | :--- | :--- |
| Back | `BACK` | | Mute | `MUTE` |
| Home | `HOME` | | Microphone | `VOICE` |
| Power | `POWER` | | Menu | `MAIN` |
| Volume + / − | `VOLUME_UP` / `VOLUME_DOWN` | | Rewind | `REWIND` |
| Previous / Next page | `PAGE_UP` / `PAGE_DOWN` | | Play / Pause | `PLAY` |
| Up / Down / Left / Right | `UP` `DOWN` `LEFT` `RIGHT` | | Stop | `STOP` |
| OK | `CENTER` | | Fast-forward | `FASTFORWARD` |
| | | | Red / Green / Blue / Yellow | `RED_BUTTON` `GREEN_BUTTON` `BLUE_BUTTON` `YELLOW_BUTTON` |

Hover a key on the remote picture in the builder's preview to see its name.

Only these names work. A hand-written dashboard may also use the Android names `MENU` (for `MAIN`), `FAST_FORWARD`, `MEDIA_PLAY_PAUSE` (for `PLAY`), `VOLUME_MUTE`, `PROG_RED`…. Any other name (`F4`, `NUM_0`, `CHANNEL_UP`, `PAUSE`…) is a button this remote doesn't have: that hotkey never fires, and the builder shows it with a ⚠.

## Adding a hotkey

1. **Scope**: *Global (every page)* or *This page only*. A page binding **overrides** the global one while that page is on screen, so the same key can do different things on the TV page and the lights page.
2. **Press type**: *Single press*, or *Long press (~500 ms hold)*.
3. **Physical key**.
4. **Action** (see below), then **Add hotkey**, then **Save to device**.

The preview lists the hotkeys active on the page you're looking at (⚡): only the ones that really apply. A global key that this page overrides isn't listed.

## Actions

| Action | What it does |
| :--- | :--- |
| **Go to page** | Jumps to a page. Tick **Open as a popup** to float the page over the current one instead; press the key again to close it. **‹ Previous page** / **› Next page** (1.6.4, `"page": "__prev__"` / `"__next__"`) go to the page beside the shown one, as a swipe would: on `PAGE_UP` / `PAGE_DOWN`, say. |
| **Open overlay** | Opens **Settings** or **Active Activities**. Give Settings a key: it's the only way to open it on the remote. |
| **Return to current Activity** | Jumps to the page of whatever Activity is running in a room. |
| **Turn off a room's Activity** | The Harmony-style "Off": stops the room's [Activity](Activities). `*` stops every room. |
| **Home Assistant event** | Fires `astrion_button` in Home Assistant with the event name, the key, short/long, the page and **which remote** sent it. Your automations do the rest. Needs an **administrator** token. |
| **Home Assistant service call** | Any service, e.g. `light.toggle`, `script.turn_on`, with an optional entity and extra data (JSON). |
| **Home Assistant remote command** | `remote.send_command` to a `remote.*` entity (Android TV, Broadlink…), with command suggestions. |
| **Device: a key or an app** | Pick the **device** first, then what to send. No Home Assistant needed. The list groups: **TVs and players** added in the remote ([Apple TV](Apple-TV), [LG TV](LG-TV), [Android TV](Android-TV), [Zidoo / Eversolo](Zidoo-and-Eversolo)), your **[IR devices](IR-Devices)**, and **Harmony** (a device of a hub). Then: an Apple TV's command (menu, home, play/pause, ±10 s, Siri, volume…); a TV's or player's **key** (`CHANNEL_UP`, `DPAD_UP`… and an LG TV's own buttons, `INPUT_HUB`, `QMENU`…, repeated while held, as fast as IR) or **app** (an LG TV's input too: `HDMI 1`), opened once even if held; an IR device's command, by its blaster or [IR extender](IR-Extenders); a Harmony device's command, straight to the hub. |
| **Start an Activity** | Starts one of your [Activities](Activities) exactly like its scene tile: devices on, inputs, then its page. No tile needed. |
| **Harmony activity** | Starts a Harmony activity (`-1` = power off). |

> 💡 Bind **VOLUME_UP / VOLUME_DOWN / MUTE** to a media player's volume service: the remote then shows a small **volume popup** with the current level. While that player is **muted** (by the key, Home Assistant, another remote…) the popup stays up, so you know why there's no sound; it goes once unmuted. While an Activity runs, its volume device is the one watched. A device whose mute state can't be read (IR, Harmony) only gets the short popup.

## Examples

Long press on Menu opens Settings, on every page (the remote adds this one by itself when no hotkey opens Settings):

```json
"longHotkeys": [
  { "key": "MAIN", "openOverlay": "settings" }
]
```

Long press on Menu opens the "AV" page as a popup:

```json
{ "key": "MAIN", "page": "AV", "pageMode": "popup" }
```

Red button: an event Home Assistant can react to, per remote:

```json
{ "key": "RED_BUTTON", "event": "movie_scene" }
```

```yaml
trigger:
  - platform: event
    event_type: astrion_button
    event_data: { event: movie_scene, remote_name: Living room }
```

Power, long press: everything off, like Harmony:

```json
{ "key": "POWER", "stopActivity": "*" }
```

## Good to know

- **BACK** also returns from a [child page](Builder#page-settings-) to its parent, unless that page binds BACK itself.
- **Activities set their own volume keys**: an Activity with a volume device binds VOLUME_UP / DOWN / MUTE on the page where you place it. See [Activities](Activities).
- A tracked hotkey (`"track": true` + `"room"` in the JSON) counts as an Activity. It shows in *Active Activities* and replaces whatever ran in that room.
- The remote's own **Settings › Sound & touch › Tap feedback** turns the click sound on or off.

See also: [Activities](Activities) · [Recipes](Recipes)

## Holding a key

Held down, a key that sends a command (volume, channel, arrows…) repeats it at a pace the device keeps up with: about 3 times a second through Home Assistant, about 7 times a second for IR and Harmony. It stops as soon as you release the key. A key that opens a page, a popup or an overlay, starts or stops an Activity, or sends an event does its action once per press, however long you hold it.
