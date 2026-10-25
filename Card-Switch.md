## 🔌 Switch Card (`switch`)

A simple on/off tile. Tap it to toggle. Made for `switch.*` entities, and works with anything Home Assistant can toggle whose state is `on` / `off`: `input_boolean`, `fan`, `automation`…

For a light with brightness and colour, use the [Light card](Card-Light) instead.

## 📸 Preview

<table>
  <tr>
    <td align="center"><img src="images/cards/switch/switch_card_on.png" width="250" alt="Switch card, on" /><br><em>On</em></td>
    <td align="center"><img src="images/cards/switch/switch_card_off.png" width="250" alt="Switch card, off" /><br><em>Off</em></td>
    <td align="center"><img src="images/cards/switch/switch_card_builder.png" width="350" alt="Switch card in the builder" /><br><em>In the builder</em></td>
  </tr>
</table>

## ✨ Features & Possibilities

- **Tap anywhere** on the tile: calls `<domain>.toggle` on the entity.
- **Name and state** (*On* / *Off*, in the remote's language).
- **Colour when on**: the whole tile takes the `on_color` background, green by default. A dark red for a heater, a blue for a fan…
- **Icon**: power (default), heater, fan or bulb, or one of your **PNG icons** *(since 1.2.9)*.

## ⚙️ Options Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | — | `switch` |
| `entity_id` | string | — | The entity to toggle. **Required.** |
| `name` | string | friendly name | Name shown on the tile. |
| `on_color` | string | `#FF2E5A46` (green) | Tile background when on: `#RRGGBB`, or `#AARRGGBB` for transparency, e.g. `#805A1F1F`. |
| `icon` | string | power | Keyword: `heater` (or `heat`), `fan`, `bulb` (or `light`), or a PNG path like `/sdcard/astrion/icons/heater.png` *(1.2.9+)*. Anything else shows the power icon. |

> Before 1.2.9, a PNG path showed the power icon and a 6-digit `on_color` made the tile transparent.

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
