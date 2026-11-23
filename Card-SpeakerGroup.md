## 🔊 Speaker Group Card (`speaker_group`)

Group speakers together and set each one's volume, Sonos-style. One row per speaker: tick it to join the group, untick to leave.

Works with any `media_player` that supports grouping in Home Assistant (`media_player.join` / `unjoin`): Sonos, and other multi-room integrations. Since 1.6.3 it also works with [Sonos speakers added directly in Astrion](Sonos), without Home Assistant.

In the builder: pick the main speaker and the others from your [devices](Home-Assistant#3-add-your-devices), name and reorder them.

## 📸 Preview

<!-- Add screenshots: master + grouped / ungrouped speakers -->

## ✨ Features & Possibilities

- **The master** first, with a speaker icon. The others join **its** group.
- **Tick a speaker**: it joins the master right away (`media_player.join`). **Untick**: it leaves (`media_player.unjoin`). No "apply" button.
- **Live membership**: the ticks follow the real groups, even when you group from the Sonos app.
- **Per speaker**: volume in %, a **volume bar** to tap or drag, and mute / − / + buttons.

## ⚙️ Options Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | — | `speaker_group` |
| `master` | string | — | The `media_player` the others join. **Required.** |
| `name` | string | friendly name | Name of the master. |
| `speakers` | list | — | The other speakers: `{ "entity_id", "name" }`. |

## 📄 JSON Configuration Example

```json
{
  "type": "speaker_group",
  "options": {
    "master": "media_player.sonos_living_room",
    "name": "Living room",
    "speakers": [
      { "entity_id": "media_player.sonos_kitchen", "name": "Kitchen" },
      { "entity_id": "media_player.sonos_bedroom", "name": "Bedroom" },
      { "entity_id": "media_player.sonos_bathroom", "name": "Bathroom" }
    ]
  }
}
```

**In the builder**: the master is typed with suggestions (any `media_player` Home Assistant knows), the speakers added one per line, each with an optional name and its place in the list.

It needs players Home Assistant can group (Sonos, HEOS through Home Assistant, Music Assistant, Squeezebox…); the devices Astrion drives directly (Denon, Zidoo, Samsung…) don't join groups, except [Sonos speakers added directly](Sonos).

💡 Put it under a full [Media player](Card-MediaPlayer) of the master: what's playing on top, who's playing it below.

See also: [Card Media player](Card-MediaPlayer)
