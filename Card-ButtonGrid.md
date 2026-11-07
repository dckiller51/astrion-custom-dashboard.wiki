## 🔘 Button Grid Card (`button_grid`)

A grid of smaller buttons, each firing any action: a Home Assistant service, a Harmony or IR command, a Harmony activity. Good for inputs, apps, playlists, the less used keys of a device.

## 📸 Preview

<!-- Add screenshots: 3-column grid, icons left, an active button, builder form -->

## ✨ Features & Possibilities

- **Any Home Assistant service**, with an entity and extra `data`: launch an app, select a source, run a script.
- **Harmony** device commands and activities, straight to the hub (no Home Assistant needed).
- **IR** commands from the remote's blaster or an [extender](IR-Extenders).
- **Several actions on one button**: they all fire, e.g. an IR input switch **and** an HA script.
- **Long press**: a separate action, e.g. tap = *Group*, hold = *Ungroup*.
- **Close the popup** after the press: ideal for an *Inputs* page opened as a popup.
- **Active state**: colour or outline a button while an entity has a given state, e.g. the current source.
- **Icons**, above, below, left or right of the label.
- **Size and placement**: bigger buttons and text (`tile_height`, `font_size`), **empty cells** to place buttons where you want, and a centred last row. In the builder: the card's size fields and **+ Empty cell**.

### Scene grid or button grid?

| | [Scene grid](Card-SceneGrid) | Button grid |
| :--- | :--- | :--- |
| Size | Big tiles, 2 per row | Smaller buttons, 3 per row |
| Starts composed Activities, opens pages | ✅ | — |
| Any HA service with `data` | — (scene / script only; on long press, yes) | ✅ |
| Typical use | Home page, Activities | Inputs, apps, extra keys |

## ⚙️ Options Reference

### Card

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | — | `button_grid` |
| `columns` | int | `3` | Buttons per row. |
| `iconPosition` | string | `top` | `top`, `bottom`, `left`, `right`. |
| `show_labels` | bool | `true` | `false`: a button with an icon shows only the icon; buttons without one keep their name. The name stays as the icon's description. |
| `tile_height` | int | `48` (`68` with an icon above) | Button height in dp. |
| `font_size` | int | `15` (`12` under an icon) | Label size in sp. |
| `icon_size` | int | `32` | Icon height in dp. A wide logo gets the width its shape needs, up to the tile's; without `tile_height` the tile grows with it. |
| `icon_fit` | string | `"contain"` | `"contain"`: the whole logo, its shape kept; `"fill"`: fills the tile's width at that height, cropping what spills over; `"stretch"`: stretched to the tile's width. |
| `icon_trim` | bool | `false` | Cuts the icons' transparent margins first: a logo drawn in a band of a larger picture (e.g. a 182 × 102 channel logo) then uses its full size. |
| `center_last_row` | bool | `false` | Center an incomplete last row instead of aligning it left. |
| `buttons` | list | — | The buttons, see below. An empty cell is `{ "spacer": true }`. |

### Each button (`buttons[]`)

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `name` | string | Label. |
| `icon` | string | Path of an uploaded icon. |
| `color` | string | Button colour, `#RRGGBB` or `#AARRGGBB`, over the theme's. Builder: *Button color*. |
| `text_color` | string | Label colour, over the theme's. Builder: *Text color*. |
| `service` | string | Home Assistant service, e.g. `media_player.select_source`. |
| `entity_id` | string | Target entity of the service. |
| `data` | object | Extra service data. |
| `harmonyDevice` / `harmonyCommand` | string | A Harmony device command. |
| `activityId` | string | A Harmony activity to start. |
| `hub` | string | Which Harmony hub, if you have several. |
| `irDevice` / `irCommand` | string | An IR command (see [IR devices](IR-Devices)). |
| `irCommands` / `irDelayMs` | list / number | Several commands sent one after the other, e.g. `["8", "0", "1"]` for channel 801; in the builder, commas in the command field. `irDelayMs`: gap between them (default: the device's inter-key delay, else 300 ms). |
| `stopActivity` | string | Turn off the Activity of this room, or `*`. |
| `page` | string | A page to open, picked in the builder from the dashboard's pages (e.g. a *LG OLED* button opening the *TV LG* page). |
| `pageMode` | string | `"popup"` floats the page over the current one instead. |
| `closePopup` | bool | Close the popup on screen after the press. |
| `long_press` | object | A second action on hold, same fields as a [scene grid tile](Card-SceneGrid#each-tile-scenes). |
| `long_press_only` | bool | `true`: a tap does nothing, **holding** sends the button's action. For a key you don't want to press by mistake, e.g. **Record** next to a number pad. Builder: *Only on a long press*. `long_press` is then not used. |
| `state_entity` | string | Entity to watch for the active state. |
| `state_value` | string or list | State(s) that count as active. |
| `active_color` | string | Button colour while active. Needs `state_entity` (the builder says so). |
| `active_border` | bool or string | `true` for an accent outline, or a colour. Needs `state_entity` too. |

## 📄 JSON Configuration Example

A keypad for channel numbers, big keys, the 0 under the 8, and a favourite that sends three keys:

```json
{
  "type": "button_grid",
  "options": {
    "columns": 3,
    "tile_height": 80,
    "font_size": 28,
    "buttons": [
      { "name": "1", "irDevice": "sky_box", "irCommand": "1" },
      { "name": "2", "irDevice": "sky_box", "irCommand": "2" },
      { "name": "3", "irDevice": "sky_box", "irCommand": "3" },
      { "name": "4", "irDevice": "sky_box", "irCommand": "4" },
      { "name": "5", "irDevice": "sky_box", "irCommand": "5" },
      { "name": "6", "irDevice": "sky_box", "irCommand": "6" },
      { "name": "7", "irDevice": "sky_box", "irCommand": "7" },
      { "name": "8", "irDevice": "sky_box", "irCommand": "8" },
      { "name": "9", "irDevice": "sky_box", "irCommand": "9" },
      { "spacer": true },
      { "name": "0", "irDevice": "sky_box", "irCommand": "0" },
      { "name": "801", "irDevice": "sky_box", "irCommands": ["8", "0", "1"] }
    ]
  }
}
```

An *Inputs* page meant to open as a popup:

```json
{
  "type": "button_grid",
  "options": {
    "columns": 3,
    "iconPosition": "left",
    "buttons": [
      { "name": "HDMI 1", "irDevice": "samsung_hw_m550", "irCommand": "hdmi1", "closePopup": true },
      { "name": "801", "irDevice": "sky_box", "irCommands": ["8", "0", "1"], "irDelayMs": 300 },
      { "name": "Netflix", "service": "media_player.play_media",
        "entity_id": "media_player.living_room_tv",
        "data": { "media_content_type": "app", "media_content_id": "com.netflix.ninja" } },
      { "name": "TV", "service": "media_player.select_source",
        "entity_id": "media_player.living_room_tv", "data": { "source": "TV" },
        "state_entity": "input_select.living_room_source", "state_value": "TV", "active_border": true },
      { "name": "Vol +", "harmonyDevice": "62845789", "harmonyCommand": "VolumeUp", "hub": "salon_hub" },
      { "name": "Group", "service": "script.sonos_group",
        "long_press": { "service": "script.sonos_ungroup" } }
    ]
  }
}
```

⚠️ `state_entity` compares the entity's **state**, not its attributes. A media player's source is an attribute, so to light up the current input, watch an `input_select` (or a template sensor) whose state is the source, as above.

See also: [Card Scene grid](Card-SceneGrid) · [IR devices](IR-Devices) · [Harmony](Harmony)
