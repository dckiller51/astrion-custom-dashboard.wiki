Step-by-step guides for common setups. Each recipe says what to click in the [builder](Builder), and shows the matching `dashboard.json`.

- [Open an AV popup with one key](#open-an-av-popup-with-one-key)
- [A TV input picker that closes itself](#a-tv-input-picker-that-closes-itself)
- [A Harmony-style "All off" button](#a-harmony-style-all-off-button)
- [A complete Apple TV page](#a-complete-apple-tv-page)
- [Show your amplifier's audio/video info](#show-your-amplifiers-audiovideo-info)
- [Doorbell: pop up the camera](#doorbell-pop-up-the-camera)
- [One remote per room](#one-remote-per-room)
- [Step a set-point up and down (subwoofer level…)](#step-a-set-point-up-and-down-subwoofer-level)
- [A media sheet for what's playing, with TMDB and Plex](Recipe-Media-Sheet-TMDB) (its own page)

---

## Open an AV popup with one key

A long press on **Menu** floats your "AV" page over whatever you're doing. Press it again to close.

1. ⚙ on the **AV** page › **Popup size & position**: e.g. 90 % × 60 %, bottom.
2. **1. Hotkeys**: scope *Global*, *Long press*, key **Menu (MAIN)**, action **Go to page** › **AV**, tick **Open as a popup** › *Add hotkey*.
3. **Save to device**.

```json
"longHotkeys": [
  { "key": "MAIN", "page": "AV", "pageMode": "popup" }
],
"pages": [
  { "name": "AV", "popupWidth": 0.9, "popupHeight": 0.6, "popupPosition": "bottom", "cards": [ … ] }
]
```

---

## A TV input picker that closes itself

A small popup with your HDMI inputs: tap one, the TV switches and the popup closes.

1. Create a page **Inputs** with a **Button grid**. One button per input, using *IR device + command* (or Harmony, or a service), with **Close the open popup after this button's action** ticked.
2. On your TV page, add a tile or a hotkey that opens **Inputs** as a popup (*Page to open* + *…as a popup*).

```json
{ "type": "button_grid", "options": { "columns": 2, "buttons": [
  { "name": "HDMI 1", "irDevice": "tv_lg", "irCommand": "hdmi1", "closePopup": true },
  { "name": "HDMI 2", "irDevice": "tv_lg", "irCommand": "hdmi2", "closePopup": true }
] } }
```

---

## A Harmony-style "All off" button

Turns off whatever Activity is running, in one room or everywhere.

- **A tile**: on a scene_grid tile, fill **Turn off a room's Activity** with the room name, or `*` for every room.
- **A key**: hotkey, *Long press* on **Power**, action **Turn off a room's Activity** › `*`.

```json
{ "name": "All off", "icon": "/sdcard/astrion/icons/power.png", "stopActivity": "*" }
```

```json
"longHotkeys": [ { "key": "POWER", "stopActivity": "*" } ]
```

Composed Activities switch their devices off according to each device's settings; Harmony activities power their own hub off. See [Activities](Activities).

---

## A complete Apple TV page

1. **Pair** the Apple TV on the web page, both codes (control + Now Playing). See [Apple TV](Apple-TV).
2. **Activity** *Watch Apple TV* (builder › *2. Activities*): devices TV + amplifier + Apple TV, volume on the amplifier. In the review step, set *Now playing* to the Apple TV.
3. **Page "Apple TV"**:
   - an **Apple TV remote** card, *Full* layout. Add buttons (e.g. Menu, Home, Siri, Guide) and your favourite **apps** (Netflix, YouTube…);
   - ⚙ › **Hide unless this Activity is running** › *Watch Apple TV*.
4. **Home page**: a scene_grid tile with **Composed Activity** › *Watch Apple TV*, **Page to open** › *Apple TV*.
5. **Hotkeys** on the Apple TV page *(This page only)*: **Play** → *Device: a key or an app* › the Apple TV › *Play / Pause*; **Rewind / Fast-forward** → *Back / Forward 10 s*.

Result: one tap on the home page turns everything on, opens the Apple TV page, the volume keys drive the amplifier, and the dock clock shows what's playing.

---

## Show your amplifier's audio/video info

AVR sensors often return long text (`3840x2160 HDR10 23.98Hz Dolby Vision 12-bit 4:2:2`). The **Monitor** card's options handle it:

1. Add a **Monitor** card (common cards), title *AVR*.
2. **Layout** › *Vertical*: the value gets its own full-width line.
3. Tick **Scroll long values on one line** if you'd rather keep one line that scrolls.
4. Add your sensors with **+ Add a sensor**.

```json
{ "type": "monitor", "options": {
  "title": "AVR", "layout": "vertical", "marquee": true,
  "entities": [
    { "entity_id": "sensor.avr_video", "name": "Video" },
    { "entity_id": "sensor.avr_audio", "name": "Audio" }
  ]
} }
```

---

## Doorbell: pop up the camera

When someone rings, the camera page pops up on the remote, then goes away by itself.

1. A page **Door** with a **Camera** card.
2. ⚙ on *Door*:
   - **Auto-open when this entity's state is**: `binary_sensor.doorbell`, state `on`;
   - **…and auto-close when its state is**: `off`;
   - **How it opens** › **Popup**, and set its size.

```json
{ "name": "Door", "openWhenEntity": "binary_sensor.doorbell", "openWhenState": "on",
  "closeWhenState": "off", "openMode": "popup", "cards": [ … ] }
```

The remote remembers where you were and goes back there when the popup closes.

---

## One remote per room

1. **Name** each remote after its room (Settings › About, or *Rename* on its web page).
2. Add each one to the [Home Assistant integration](HA-Integration) and turn on **push**.
3. In each remote's builder › *4. Dock screen* › **Room of this remote**: its room.
4. Give each remote its own Activities for its own room.
5. One automation for every remote's buttons, using `remote_name`:

```yaml
trigger:
  - platform: event
    event_type: astrion_button
    event_data: { event: lights_off }
action:
  - service: light.turn_off
    target:
      area_id: "{{ trigger.event.data.remote_name | lower | replace(' ', '_') }}"
```

See [Several remotes](Multiple-Remotes).

## Step a set-point up and down (subwoofer level…)

Some devices have no "+" / "−" for a setting, only a value to set: a soundbar's subwoofer level is a Home Assistant `number` entity (e.g. `number.living_room_ysp_2700_subwoofer_volume`). A small script turns it into up / down steps, which buttons and physical keys can call. Shared by a user with a Yamaha YSP-2700.

1. In Home Assistant, create this script (*Settings › Automations & scenes › Scripts › Add › Edit in YAML*), with your entity in `volume_entity`:

```yaml
alias: Subwoofer Adjust
mode: queued
max: 20
fields:
  direction:
    name: Direction
    required: true
    selector:
      select:
        options: [up, down]
sequence:
  - variables:
      volume_entity: number.living_room_ysp_2700_subwoofer_volume
  - condition: template
    value_template: >
      {{ is_number(states(volume_entity)) and direction | default('') in ['up', 'down'] }}
  - variables:
      current: "{{ states(volume_entity) | float }}"
      step: "{{ state_attr(volume_entity, 'step') | float(1) }}"
      minimum: "{{ state_attr(volume_entity, 'min') | float }}"
      maximum: "{{ state_attr(volume_entity, 'max') | float }}"
  - variables:
      new_value: >
        {% set change = step if direction == 'up' else -step %}
        {{ [minimum, [current + change, maximum] | min] | max }}
  - action: number.set_value
    target:
      entity_id: "{{ volume_entity }}"
    data:
      value: "{{ new_value }}"
  - wait_template: "{{ states(volume_entity) | float(none) == new_value }}"
    timeout: "00:00:02"
```

It steps by the entity's own `step` and stays between its `min` and `max`; `mode: queued` keeps quick presses in order, and the short wait lets each step land before the next.

2. In the builder, add two buttons (a **Button grid** card), e.g. *+ Sub* and *− Sub*:
   - **Service**: `script.subwoofer_adjust` (your script's entity id);
   - **Extra data**: `{"direction": "up"}` for one, `{"direction": "down"}` for the other.

```json
{ "type": "button_grid", "options": { "columns": 2, "buttons": [
  { "name": "+ Sub", "service": "script.subwoofer_adjust", "data": { "direction": "up" } },
  { "name": "− Sub", "service": "script.subwoofer_adjust", "data": { "direction": "down" } }
] } }
```

The same call works on a [physical key](Hotkeys) (action *Call a service*), e.g. on a page's colour keys.

---

💡 Have a setup worth sharing? Post it on Discord or in an issue and it can become a recipe here.
