# 💡 Light Card (`light`)

The Light card allows you to control smart bulbs, LED strips, and dimmers connected via Home Assistant with real-time state feedback, or [Philips Hue lights through their bridge](Philips-Hue), without Home Assistant.

---

## 📸 Preview

<table>
  <tr>
    <td align="center"><img src="images/cards/light/light_card_default.png" width="250" alt="Light card on the remote" /><br><em>On the remote</em></td>
    <td align="center"><img src="images/cards/light/light_card_detaildialog.png" width="250" alt="Long press: brightness and colour" /><br><em>Long press: brightness &amp; colour</em></td>
    <td align="center"><img src="images/cards/light/light_card_builder.png" width="250" alt="Light card in the builder" /><br><em>In the builder</em></td>
  </tr>
</table>

---

## ✨ Features & Possibilities

- **On/Off Toggle:** Instant visual feedback of the light state.
- **Brightness Slider:** Smooth dimming control from 1% to 100%.
- **Advanced Controls:** Support for color temperature, RGB colors, and collapsible control panels to keep the dashboard clean.
- **Long press: the full popup**: the brightness in the middle with the power button on its right or left, the brightness pill, then one panel at a time:
  - **Colour**: your swatches and a **colour wheel**, under them, above them or hidden (drag or tap; with the remote's D-pad press **OK** on the wheel, then left/right turn the colour, up/down its strength, **OK** again to leave it);
  - **White**: a **warm-to-cool slider** within your bulb's own range, and four presets (Candle, Warm, Neutral, Cool);
  - **Effects**: the light's effects (WLED, LED strips…), the running one highlighted.

  Only the panels your light supports show.

---

## ⚙️ Options Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | String | *Required* | Must be set to `"light"`. |
| `name` | String | Optional | Custom display name for the card. |
| `entity_id` | String | *Required* | The Home Assistant entity ID (e.g., `light.lumieres_salon`). |
| `layout` | String | `"default"` | `"default"`: icon and name, controls below; `"horizontal"`: controls on the right, one row; `"vertical"`: everything centred in one column. |
| `use_light_color` | Boolean | `false` | Adapts the card accent color based on the light's current color/state. |
| `show_brightness` | Boolean | `true` | The state line reads the brightness (`60%`) while the light is on; `false` always shows a plain *On*. |
| `show_brightness_control` | Boolean | `true` | Displays the slider to control brightness. |
| `show_color_temp_control` | Boolean | `false` | Displays the color temperature selector (warm/cool white). |
| `show_color_control` | Boolean | `false` | Displays a row of colour swatches on the card (the colour wheel is in the long-press popup). |
| `colors` | List | the usual 8 | Your own swatches, as hex codes (`["#FF0000", "#FFA500", "#FFFFFF"]`, up to 15). The card's row shows the first 8, the long-press popup all of them. In the builder, *Swatch colours*: a colour picker per swatch, ✕ to remove, + to add. |
| `color_wheel` | String | `"bottom"` | The popup's colour wheel: `"bottom"` (under the swatches), `"top"` (above them) or `"hidden"`. |
| `popup_power` | String | `"right"` | The popup's power button, `"right"` or `"left"` of the brightness. |
| `collapsible_controls` | Boolean | `false` | Hides advanced sliders behind an expandable toggle to save vertical space. |

---

## 📄 JSON Configuration Example

Here is a full example of a "Lumières" page containing multiple light cards with collapsible controls enabled:

```json
{
  "name": "Lumières",
  "cards": [
    {
      "type": "light",
      "options": {
        "name": "Applique Arrière Droite",
        "entity_id": "light.applique_arriere_droite_salon",
        "use_light_color": true,
        "show_brightness_control": true,
        "show_color_temp_control": false,
        "show_color_control": false,
        "collapsible_controls": true
      }
    },
    {
      "type": "light",
      "options": {
        "name": "Applique droite",
        "entity_id": "light.applique_droite_salon",
        "use_light_color": true,
        "show_brightness_control": true,
        "show_color_temp_control": false,
        "show_color_control": false,
        "collapsible_controls": true
      }
    },
    {
      "type": "light",
      "options": {
        "name": "Applique Gauche",
        "entity_id": "light.applique_gauche_salon",
        "use_light_color": true,
        "show_brightness_control": true,
        "show_color_temp_control": false,
        "show_color_control": false,
        "collapsible_controls": true
      }
    },
    {
      "type": "light",
      "options": {
        "name": "Lumières Salon",
        "entity_id": "light.lumieres_salon",
        "use_light_color": true,
        "show_brightness_control": true,
        "show_color_temp_control": false,
        "show_color_control": false,
        "collapsible_controls": true
      }
    }
  ],
  "hotkeys": [],
  "longHotkeys": []
}
