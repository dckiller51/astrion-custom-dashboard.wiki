# 📺 TV guide card

*New in 1.6.0.* What's on now and next on your channels, from the [TV guide](TV-Guide): each channel with its logo, the programme on now, its times and progress, and what's next. A tap opens the programme's page: synopsis, category, what's next, and a **Watch** button when the channel has an action.


> Set the [TV guide](TV-Guide) first (*Devices › TV guide* on the web page): the card lists its channels.

## In the builder

*Add card › Media › TV guide*.

- **Channels**: none added lists every channel of the guide, by name. **Add all the guide's channels** fills the list, to reorder, rename or give actions.
- **Order**: the arrows move a channel; **Sort A → Z** sorts the list; **Edit the list as text** shows it one channel per line (`sensor.epg_… | name`): cut and paste lines to reorder a long list at once, copy the text to keep it, paste it back to restore it (a channel already listed keeps its action). The order is saved with the card in `dashboard.json`.
- **Action (Watch)**, per channel, optional: a service, its entity and its data, run by **Watch** on the programme's page (or by a tap with *A tap on a channel › Runs the channel's action at once*).

## Player and links (the simple way)

Give the card a **Player** (`player`: an Android TV, an Apple TV, a box, added in Astrion or in Home Assistant) and each channel its **Link** (`link`): **Watch** opens that link on the player (`media_player.play_media`). An address is sent as a `url`, a number as a `channel`.

| Player | Link | Opens |
|---|---|---|
| Android TV / Google TV with CANAL+ | `https://www.canalplus.com/live/?channel=313` | M6 live in CANAL+ |
| Apple TV with CANAL+ | `https://www.canalplus.com/chaines/france-2/` | France 2's page in CANAL+ (the Apple TV drops what follows `?`: no live link there) |
| A box that takes channel numbers | `6` | Channel 6 |

CANAL+'s numbers (`channel=…`) are those of its own channel list. In the builder's text mode a line is `sensor.epg_m6_fr | M6 | https://www.canalplus.com/live/?channel=313`.

A channel's own action (below) comes before its link.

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
      { "entity_id": "sensor.epg_m6_fr", "link": "https://www.canalplus.com/live/?channel=313" },
      { "entity_id": "sensor.epg_tf1_fr" }
    ],
    "show_next": true,
    "show_progress": true,
    "show_logo": true,
    "player": "media_player.shield",
    "tap": "details",
    "max_height": 520
} }
```

| Option | Type | Default | |
|---|---|---|---|
| `title` | string | — | Above the list |
| `channels` | list | every guide channel | `entity_id` (the guide's `sensor.epg_…`), `name` (else the channel's), `link` (played on `player`), and an optional action: `service`, `target_entity` (its entity), `data`, or the button grid's keys |
| `show_next` | bool | `true` | What's next, under each programme |
| `show_progress` | bool | `true` | How far the programme is |
| `show_logo` | bool | `true` | The channel's logo (its initials when the guide has none) |
| `player` | string | — | Where the channels' `link` plays |
| `tap` | string | `details` | `action`: a tap runs the channel's action at once (its page when it has none) |
| `max_height` | int | `520` | The list's height in dp: beyond, it scrolls inside the card |
