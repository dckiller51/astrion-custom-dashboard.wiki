# 🚪 Cover Card (`cover`)

The Cover card allows you to control roller shutters, Venetian blinds, gates, and garage doors connected via Home Assistant with precise positioning and status feedback.

---

## 📸 Preview

<table>
  <tr>
    <td align="center"><img src="images/cards/cover/cover_card_default.png" width="250" alt="Cover card on the remote" /><br><em>On the remote</em></td>
    <td align="center"><img src="images/cards/cover/cover_card_detaildialog.png" width="250" alt="Cover card detail dialog" /><br><em>Long press: details</em></td>
    <td align="center"><img src="images/cards/cover/cover_card_builder.png" width="350" alt="Cover card in the builder" /><br><em>In the builder</em></td>
  </tr>
</table>

---

## ✨ Features & Possibilities

- **Direct Commands:** Open, close, and stop actions instantly.
- **Position Slider:** Precise opening percentage control (e.g., setting a roller shutter to 50%).
- **Tilt Control:** Support for tilt angles on Venetian blinds.

---

## ⚙️ Options Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | String | *Required* | Must be set to `"cover"`. |
| `name` | String | Optional | Custom display name for the card. |
| `entity_id` | String | *Required* | The Home Assistant entity ID (e.g., `cover.volet_salon`). |
| `show_position_control` | Boolean | `true` | Displays the slider to control the opening position. |
| `show_tilt_control` | Boolean | `false` | Displays the controls for adjusting blind tilt angles. |

---

## 📄 JSON Configuration Example

Voici un exemple de configuration JSON pour intégrer des volets et stores dans votre tableau de bord :

```json
{
  "name": "Volets",
  "cards": [
    {
      "type": "cover",
      "options": {
        "name": "Volet Salon",
        "entity_id": "cover.volet_salon",
        "show_position_control": true,
        "show_tilt_control": false
      }
    },
    {
      "type": "cover",
      "options": {
        "name": "Volet Chambre",
        "entity_id": "cover.volet_chambre",
        "show_position_control": true,
        "show_tilt_control": false
      }
    }
  ],
  "hotkeys": [],
  "longHotkeys": []
}
