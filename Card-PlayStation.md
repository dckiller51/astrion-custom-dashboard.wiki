## 🎮 PlayStation Card (`playstation`)

*New in 1.5.8.* Your PlayStation profile, the game you're playing and your trophies, from Home Assistant's official [PlayStation Network integration](https://www.home-assistant.io/integrations/playstation_network/).

| Part | What it shows | From |
| :--- | :--- | :--- |
| Profile | Avatar, online ID, status (online · online on the PS App · away · offline), **PS Plus** badge | Online ID, Online status, Subscribed to PlayStation Plus |
| Game | Cover and title of the game being played; *No game* or *Console off* otherwise | The console's media player (or the *Now playing* sensor), *Now playing* image |
| Trophies | Trophy level with a bar to the next one, then **platinum · gold · silver · bronze** in their colours | Trophy level, Next level, the four trophy counts |

Tap any part for all its details.

> [!NOTE]
> The integration only knows **games**: an app (Netflix, YouTube…) or a Blu-ray shows as *No game*. It gives the account's trophies, not the current game's, nor the time played.

## ⚙️ Setup

1. In Home Assistant, add the **PlayStation Network** integration (it asks for an NPSSO token from playstation.com, valid about two months).
2. In the builder, add a **PlayStation Network** card, choose your account and tap **Fill**: every entity is found, whatever Home Assistant's language (`sensor.zavie_statut_en_ligne` in French…).
3. Untick what you don't want to show (profile, game, trophies).

## 🧩 Options

```json
{ "type": "playstation", "options": {
    "profile_entity": "sensor.zavie_online_id",
    "status_entity": "sensor.zavie_online_status",
    "plus_entity": "binary_sensor.zavie_subscribed_to_playstation_plus",
    "game_entity": "media_player.playstation_5",
    "picture_entity": "image.zavie_now_playing",
    "level_entity": "sensor.zavie_trophy_level",
    "progress_entity": "sensor.zavie_next_level",
    "platinum_entity": "sensor.zavie_platinum_trophies",
    "gold_entity": "sensor.zavie_gold_trophies",
    "silver_entity": "sensor.zavie_silver_trophies",
    "bronze_entity": "sensor.zavie_bronze_trophies",
    "show_profile": true, "show_game": true, "show_trophies": true
} }
```

| Option | Default | Meaning |
| :--- | :---: | :--- |
| `profile_entity` | — | The *Online ID* sensor: the name, and the avatar. |
| `status_entity` | — | The *Online status* sensor. |
| `plus_entity` | — | *Subscribed to PlayStation Plus*: a **PS Plus** badge when on. |
| `game_entity` | — | The console's media player (`media_player.playstation_5`), or the account's *Now playing* sensor. |
| `picture_entity` | — | Optional cover (the *Now playing* image entity); without it, the media player's picture. |
| `level_entity`, `progress_entity` | — | *Trophy level* and *Next level* (%). |
| `platinum_entity` … `bronze_entity` | — | The four trophy counts. |
| `show_profile`, `show_game`, `show_trophies` | `true` | Each part can be hidden. |

The console itself can't be turned on or controlled from this card: the integration only reads your account.
