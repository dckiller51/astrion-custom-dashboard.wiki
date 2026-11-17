# 📺 TV guide card

*New in 1.6.0.* What's on now and next on your channels, from the [TV guide](TV-Guide): each channel with its logo, the programme on now, its times and progress, and what's next. A tap opens the programme's page: synopsis, category, what's next, and a **Watch** button when the channel has an action.


> Set the [TV guide](TV-Guide) first (*Devices › TV guide* on the web page): the card lists its channels.

## In the builder

*Add card › Media › TV guide*.

- **Channels**: none added lists every channel of the guide, by name. **Add all the guide's channels** fills the list, to reorder, rename or give actions.
- **Order**: the arrows move a channel; **Sort A → Z** sorts the list; **Edit the list as text** shows it one channel per line (`sensor.epg_… | name`): cut and paste lines to reorder a long list at once, copy the text to keep it, paste it back to restore it (a channel already listed keeps its action). The order is saved with the card in `dashboard.json`.
- **Action (Watch)**, per channel, optional: a service, its entity and its data, run by **Watch** on the programme's page (or by a tap with *A tap on a channel › Runs the channel's action at once*).

## Examples of actions

| To | Service | Entity | Data |
|---|---|---|---|
| Switch a TV or a box to a channel's source | `media_player.select_source` | your TV | `{"source": "France 2"}` |
| Open a channel's app on an Apple TV | `media_player.play_media` | the Apple TV | `{"media_content_type": "url", "media_content_id": "https://www.canalplus.com/chaines/france-2/"}` |
| Run a script | `script.turn_on` | `script.watch_tf1` | |

In `dashboard.json`, a channel also takes the [button grid](Card-ButtonGrid)'s other actions (`irDevice` / `irCommands`, `harmonyDevice` / `harmonyCommand`, `activityId`, `page`).

## Options

```json
{ "type": "tv_guide", "options": {
    "title": "TV guide",
    "channels": [
      { "entity_id": "sensor.epg_france2_fr", "name": "France 2",
        "service": "media_player.select_source", "target_entity": "media_player.tv",
        "data": { "source": "France 2" } },
      { "entity_id": "sensor.epg_tf1_fr" }
    ],
    "show_next": true,
    "show_progress": true,
    "show_logo": true,
    "tap": "details",
    "max_height": 520
} }
```

| Option | Type | Default | |
|---|---|---|---|
| `title` | string | — | Above the list |
| `channels` | list | every guide channel | `entity_id` (the guide's `sensor.epg_…`), `name` (else the channel's), and an optional action: `service`, `target_entity` (its entity), `data`, or the button grid's keys |
| `show_next` | bool | `true` | What's next, under each programme |
| `show_progress` | bool | `true` | How far the programme is |
| `show_logo` | bool | `true` | The channel's logo (its initials when the guide has none) |
| `tap` | string | `details` | `action`: a tap runs the channel's action at once (its page when it has none) |
| `max_height` | int | `520` | The list's height in dp: beyond, it scrolls inside the card |
