## 🔌 Switch Card (`switch`)

A simple on/off tile. Tap it to toggle. Made for `switch.*` entities, and works with anything Home Assistant can toggle whose state is `on` / `off`: `input_boolean`, `fan`, `automation`…

For a light with brightness and colour, use the [Light card](Card-Light) instead.

## 📸 Preview

<!-- Add screenshots: off, on with default colour, on with a custom on_color, builder form -->

## ✨ Features & Possibilities

- **Tap anywhere** on the tile: calls `<domain>.toggle` on the entity.
- **Name and state** (*On* / *Off*, in the remote's language).
- **Colour when on**: the whole tile takes the `on_color` background, green by default. A dark red for a heater, a blue for a fan…
- **Icon** chosen by keyword: power (default), heater, fan or bulb.

## ⚙️ Options Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | — | `switch` |
| `entity_id` | string | — | The entity to toggle. **Required.** |
| `name` | string | friendly name | Name shown on the tile. |
| `on_color` | string | `#FF2E5A46` (green) | Tile background when on. Use the **8-digit** form `#AARRGGBB`, e.g. `#FF5A1F1F`. |
| `icon` | string | power | Keyword: `heater` (or `heat`), `fan`, `bulb` (or `light`). Anything else shows the power icon. |

> ⚠️ For now, the builder's icon field offers your uploaded PNG icons, but this card only understands the keywords above, so a PNG path shows the power icon. Planned for 1.2.9.

## 📄 JSON Configuration Example

```json
[
  { "type": "switch", "options": { "entity_id": "switch.towel_heater", "name": "Towel heater",
                                   "icon": "heater", "on_color": "#FF5A1F1F" } },
  { "type": "switch", "options": { "entity_id": "fan.bedroom", "name": "Bedroom fan", "icon": "fan",
                                   "on_color": "#FF1F3A5A" } },
  { "type": "switch", "options": { "entity_id": "input_boolean.guest_mode", "name": "Guest mode" } }
]
```

💡 Two switches side by side: put them in a [Row](Card-Row).

See also: [Card Light](Card-Light) · [Builder](Builder)