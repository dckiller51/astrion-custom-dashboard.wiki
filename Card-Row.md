## ↔️ Row Card (`row`)

Puts several cards **side by side** on one line, each taking the same width. Two switches, two blinds, a light next to a fan…

> No builder form yet: add the card with its JSON options (planned for 1.2.9).

## 📸 Preview

<!-- Add screenshots: two covers side by side, three switches -->

## ✨ Features & Possibilities

- Any card can go in a row, with its usual options.
- All the cards share the width **equally**.
- Best with **2 cards**, at most 3: the remote's screen is 480 px wide. Pick the narrow layouts where a card has them (e.g. `vertical` for a [Select](Card-Select)).

## ⚙️ Options Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | — | `row` |
| `cards` | list | — | The cards, each written like a card of a page: `{ "type", "options" }`. |

## 📄 JSON Configuration Example

```json
{
  "type": "row",
  "options": {
    "cards": [
      { "type": "cover", "options": { "entity_id": "cover.living_room_left", "name": "Left", "layout": "vertical" } },
      { "type": "cover", "options": { "entity_id": "cover.living_room_right", "name": "Right", "layout": "vertical" } }
    ]
  }
}
```

```json
{
  "type": "row",
  "options": {
    "cards": [
      { "type": "switch", "options": { "entity_id": "switch.towel_heater", "name": "Towels", "icon": "heater" } },
      { "type": "switch", "options": { "entity_id": "fan.bathroom", "name": "Fan", "icon": "fan" } }
    ]
  }
}
```

💡 Easiest way: build each card with the builder as a normal card, copy their JSON, then wrap them in a row.

See also: [Builder](Builder)