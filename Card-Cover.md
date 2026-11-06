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
| `layout` | String | `"default"` | `"default"`: icon and name, controls below; `"horizontal"`: controls on the right, one row; `"vertical"`: everything centred in one column. |
| `show_buttons_control` | Boolean | `true` | Open / stop / close buttons. |
| `show_position_control` | Boolean | `false` | A slider to drag the opening position (only when the cover reports a position). |
| `show_tilt_position_control` | Boolean | `false` | A slider to drag the tilt of Venetian blinds (only when the cover reports a tilt). |

> Without any of the three `show_…_control` options the card shows its open / stop / close buttons. As soon as one is set, only the ones set to `true` show; with several, a small chevron switches between them (as in Mushroom).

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
        "show_tilt_position_control": false
      }
    },
    {
      "type": "cover",
      "options": {
        "name": "Volet Chambre",
        "entity_id": "cover.volet_chambre",
        "show_position_control": true,
        "show_tilt_position_control": false
      }
    }
  ],
  "hotkeys": [],
  "longHotkeys": []
}
