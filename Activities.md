An **Activity** is what you're doing in a room: *Watch Apple TV*, *Listen to music*, *Play Xbox*. One tap starts it: the right devices turn on, inputs switch, the volume keys go to the right device and the right page opens. Another tap, or **Off**, ends it.

Like Harmony, Astrion runs **one Activity per room at a time**. Starting *Listen to music* in the living room replaces *Watch Apple TV* there, without touching the bedroom.

## Two kinds of Activities

| | **Composed Activity** | **Tracked tile** |
| :--- | :--- | :--- |
| What it is | Astrion drives each device itself: IR, Harmony device, Home Assistant entity, Apple TV, Android TV | A tile that already does everything by itself (a Harmony activity, an HA script…), flagged as an Activity |
| When to use it | Several devices, no existing Harmony activity or script for it | You already have a Harmony activity or an HA script |
| Where | Builder › **2. Activities** › **+ New Activity** | On a scene_grid tile: tick **Track as Activity** + a **Room** |

Both kinds show in **Active Activities**, outline their tile while running, and stop with **Off**.

## Creating a composed Activity

In the [builder](Builder), **2. Activities › + New Activity**. A wizard guides you:

1. **What kind of Activity?** *Watch TV*, *Watch a Movie*, *Netflix*, *Listen to Music*, *Smart TV* or *Custom*. This only suggests a name.
2. **Name & room**, plus an optional icon. Activities with the **same room** replace each other.
3. **Devices**: pick everything involved. You can mix:
   - IR devices (the remote's blaster or an [extender](IR-Extenders));
   - Harmony devices;
   - Home Assistant entities;
   - Apple TVs paired [directly](Apple-TV);
   - Android TVs paired [directly](Android-TV);
   - [Zidoo players](Zidoo-and-Eversolo) added in Astrion: they're in the Home Assistant section (`media_player.zidoo_…`).
4. **Configure each device**:
   - **Power on** / **Power off** commands;
   - **Input** to select, a single command or a full input sequence from a Harmony profile;
   - **Power on when this Activity starts**: uncheck it for an always-on device;
   - **Power off when this Activity ends**: with **Off** / the Power key, or when another Activity that doesn't use this device takes the room. Leave it ticked for an amp shared by all your Activities: switching between them never turns it off anyway (see below), and Off does. Untick it only for a device that must never be turned off by Astrion;
   - **Keep this device on when switching to another Activity**: a setting of the device, shared by every Activity that uses it. For a TV that Home Assistant sees as two entities (Bravia for power and HDMI, Android TV / ADB for the apps), tick it on the Android TV one: going from Netflix back to Watch TV won't switch the TV off through it. "Off" still switches it off if the box above is ticked;
   - **Delay** after power on, for slow TVs;
   - **Send the input again after** (seconds, 1.5.9): a TV that misses its input while it's still switching (leaving an app, another device powering on) gets it again once, after that delay, at the end of the start: nothing else waits for it. For example 3 s for a Sony Bravia going from Prime Video back to HDMI 1. In `dashboard.json`: `inputAgainAfterMs` (milliseconds).
5. **Volume**: which device the VOLUME / MUTE keys control while this Activity runs, and its commands.
6. **Review**, plus **Now playing on the dock clock**: the device whose title and artwork the [dock screen](Dock-Screen) shows. Then **Save Activity**.

**Order**: in the list, **↑** / **↓** move an Activity within its room, e.g. *Watch TV* then *Watch TV - Movies*. The builder's Activity pickers follow that order.

### Putting it on the dashboard

A composed Activity starts from a **scene_grid tile**:

1. Add or edit a scene_grid card and add a tile.
2. In **Composed Activity**, pick your Activity.
3. Optionally set **Page to open**. Otherwise the tile's own page becomes the Activity's page.

Saving that tile also binds the Activity's **volume keys** on that page.

## Switching between Activities

When a new Activity takes the room, Astrion compares the two:

- a device used by **both** (e.g. the amp) is **left alone**: no power cycle, and its input only changes if the new Activity needs a different one;
- a device only in the **old** one is powered off, if *power off on exit* is set;
- a device only in the **new** one is powered on.

So going from *Watch Apple TV* to *Watch TV* doesn't switch your amplifier off and on again.

## Active Activities

**Swipe down from the top of the screen** to see what's running, grouped by room:

- tap an Activity to **go to its page**;
- **Stop** turns it off;
- **Help** (composed Activities) fixes things that got out of sync, like Harmony's Help button. It lists each device with what Astrion *thinks* (on / off / unknown, last input). Tap a device to correct it, then **Fix** powers on what's off and selects the inputs again. Nothing is sent until you press Fix.

## Turning an Activity off

Every device with **Power off when this Activity ends** ticked is turned off; the others are left as they are.

- **Stop** in Active Activities;
- a tile's **Turn off a room's Activity** field: the room's name, or `*` for every room;
- a hotkey **Turn off a room's Activity**, e.g. a long press on Power with `*`, like Harmony's power-off (see [Hotkeys](Hotkeys));
- for a Harmony activity, anything that powers the hub off (the Harmony remote, the app, Home Assistant). The tile follows the hub's live state.

## Pages that follow the Activity

In a page's settings (✎ next to the page in the builder's page list):

- **Hide unless this Activity is running**: the page's dot appears only while the Activity runs. Tick **Hide completely** to also skip it when swiping, and leave it automatically when the Activity stops.
- A hotkey **Return to current Activity** jumps to the page of whatever runs in a room.

## Tracked tiles: details

On a scene_grid tile with **Track as Activity**:

- **Room**: required.
- **Devices** (optional): the catalogue ids of the devices this tile turns on. A later composed Activity in the same room then knows they're already on and won't toggle them needlessly. Useful for Harmony activities, whose devices Astrion can't see.
- **Now playing on the dock clock** (optional).

Hotkeys can be tracked too, in the JSON: `"track": true`, `"room": "Living room"`.

## Example (JSON)

```json
"activities": [
  {
    "id": "watch_apple_tv",
    "name": "Watch Apple TV",
    "room": "Living room",
    "devices": [
      { "deviceId": "tv_lg", "source": "ir", "powerOnCommand": "power_on", "inputCommand": "hdmi2", "delayAfterMs": 3000, "inputAgainAfterMs": 3000 },
      { "deviceId": "amp", "source": "ir", "powerOnCommand": "power_on", "inputCommand": "input_bd" },
      { "deviceId": "media_player.appletv_salon", "source": "ha" }
    ],
    "volumeDeviceId": "amp",
    "volumeUpCommand": "volume_up",
    "volumeDownCommand": "volume_down",
    "muteCommand": "mute",
    "nowPlayingEntity": "media_player.appletv_salon"
  }
]
```

See also: [Hotkeys](Hotkeys) · [Card Scene grid](Card-SceneGrid) · [Recipes](Recipes)

## Home Assistant devices

For a Home Assistant device, an Activity checks what Home Assistant reports when it starts: `turn_on` only if the device is off, `select_source` only if it isn't already on that source, no `turn_off` for a device already off. If Home Assistant doesn't know (entity unavailable, disconnected), the command is sent anyway. IR and Harmony devices can't report their state, so Astrion remembers it for them (see **Help** in Active Activities to correct it).

Everything an Activity sends to Home Assistant shows in the remote's logs (`http://<remote-ip>:8080/logs`, lines `AstrionActivity`).
