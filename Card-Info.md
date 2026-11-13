# 🖼️ Info Card (`info`)

*New in 1.5.6.*

Images and text from **anything in Home Assistant**: a film's poster and synopsis from a TMDB sensor, a TV guide, a 3D printer's progress, a detailed weather report… The card is a list of **blocks** (images and texts), and each image URL and each text can be a **Home Assistant template**.

### ✨ How it works

- The templates are rendered **by Home Assistant itself**: the same Jinja you write in HA (`states()`, `state_attr()`, filters, `{% if %}`…). Nothing is computed on the remote.
- The card **updates by itself** when an entity the template reads changes.
- **Simple templates are filled by the remote itself**: a text or URL with only `{{ states('…') }}` and `{{ state_attr('…', '…') }}` in it. They work with the **direct devices** too (Sky, Samsung, Denon… which Home Assistant doesn't know), and **without Home Assistant**. Anything else (filters, `{% if %}`…) goes to Home Assistant.
- Text without `{{ }}` or `{% %}` is shown as it is.
- An image whose URL comes out empty, or ends in `None` (the sensor has no picture yet), is not shown; neither is an empty text.
- A template with a mistake shows its error in red, on the remote and in the builder's preview.

### ⚙️ Options

| Option | Default | What it does |
|---|---|---|
| `layout` | `stack` | `stack`: blocks one under the other. `side`: the first image on the left, the other blocks beside it. |
| `blocks` | — | The images and texts, in order (required). |

**Image block** (`"type": "image"`)

| Option | Default | What it does |
|---|---|---|
| `url` | — | The image's address, or a template that gives it. A Home Assistant path (`/api/…`) works too. |
| `ratio` | `poster` | `poster` (2:3), `wide` (16:9) or `square`. |

**Text block** (`"type": "text"`)

| Option | Default | What it does |
|---|---|---|
| `text` | — | The text, or a template. |
| `size` | `body` | `title`, `subtitle`, `body` or `caption` (small, dimmed). |
| `lines` | all | At most this many lines, then `…`. |
| `marquee` | `false` | One line that scrolls. |
| `align` | `start` | `start`, `center` or `end`. |

**Row of pictures** (`"type": "list"`, 1.5.7)

| Option | Default | What it does |
|---|---|---|
| `source` | — | A template that gives a list of objects, e.g. `{{ state_attr('sensor.kodi_movie_credits', 'cast') }}`. |
| `image` | — | Each item's picture, its fields as `{field}`: `https://image.tmdb.org/t/p/w185{profile_path}`. An item without a picture gets an empty frame. |
| `title`, `subtitle` | — | Each item's text, e.g. `{name}` and `{character}`. |
| `limit` | `10` | At most this many items (the row scrolls sideways). |
| `ratio` | `poster` | `poster`, `square` or `round` (a round photo). |

**Showing and hiding** (1.5.7)

- A text is hidden when a value in it is missing (`None`, or the whole text `unknown` / `unavailable`): "Next at None: None" after Sky's last programme doesn't show. Set `"hide_missing": false` on the block to keep it.
- The card is hidden when none of its blocks has anything to show (`"hide_when_empty": true`, the default).
- `visible_if` (card option): a template; the card shows only when it gives something else than nothing, `false`, `off`, `no`, `0`, `None`, `unknown`, `unavailable`, `standby` or `idle`. `{{ states('media_player.kodi') }}` hides it while Kodi plays nothing.

### 🎬 Example: the film playing, from TMDB

With REST sensors `sensor.kodi_movie_info` (TMDB's `/movie/{id}`, with `overview`, `poster_path`, `genres`, `runtime`, `vote_average`… as attributes):

```json
{
  "type": "info",
  "options": {
    "layout": "side",
    "blocks": [
      { "type": "image", "url": "https://image.tmdb.org/t/p/w500{{ state_attr('sensor.kodi_movie_info', 'poster_path') }}" },
      { "type": "text", "text": "{{ states('sensor.kodi_movie_info') }}", "size": "title" },
      { "type": "text", "size": "caption",
        "text": "{{ (state_attr('sensor.kodi_movie_info', 'release_date') or '')[:4] }} · {{ state_attr('sensor.kodi_movie_info', 'genres') | map(attribute='name') | join(', ') }} · {{ state_attr('sensor.kodi_movie_info', 'runtime') }} min · ★ {{ state_attr('sensor.kodi_movie_info', 'vote_average') | round(1) }}" },
      { "type": "text", "text": "{{ state_attr('sensor.kodi_movie_info', 'overview') }}", "lines": 6 }
    ]
  }
}
```

And the cast, with photos (a `sensor.kodi_movie_credits` with a `cast` list), as one more block:

```json
{ "type": "list", "source": "{{ state_attr('sensor.kodi_movie_credits', 'cast') }}",
  "image": "https://image.tmdb.org/t/p/w185{profile_path}", "title": "{name}", "subtitle": "{character}",
  "limit": 10, "ratio": "round" }
```

Add `"visible_if": "{{ states('media_player.homeserver') }}"` to the card's options to hide it while Kodi plays nothing.

### 📺 Example: a Sky box's guide (direct, no Home Assistant needed)

A Sky Q added on the remote's Devices page publishes what's on, from Sky's guide: `media_title`, `media_channel`, `entity_picture` (the programme's picture, else the channel's logo), `channel_logo` (the channel's logo alone, 1.5.7: `{ "type": "image", "url": "{{ state_attr('media_player.sky_salon', 'channel_logo') }}", "ratio": "square" }`, with `"layout": "side"` to put it on the left), `media_season`, `media_episode`, and for this card `programme_synopsis`, `programme_start`, `programme_end`, `next_title`, `next_start`, `next_synopsis`.

```json
{
  "type": "info",
  "options": {
    "blocks": [
      { "type": "image", "url": "{{ state_attr('media_player.sky_salon', 'entity_picture') }}", "ratio": "wide" },
      { "type": "text", "text": "{{ state_attr('media_player.sky_salon', 'media_title') }}", "size": "title" },
      { "type": "text", "size": "caption",
        "text": "{{ state_attr('media_player.sky_salon', 'media_channel') }} · {{ state_attr('media_player.sky_salon', 'programme_start') }}–{{ state_attr('media_player.sky_salon', 'programme_end') }}" },
      { "type": "text", "text": "{{ state_attr('media_player.sky_salon', 'programme_synopsis') }}", "lines": 4 },
      { "type": "text", "size": "subtitle",
        "text": "Next at {{ state_attr('media_player.sky_salon', 'next_start') }}: {{ state_attr('media_player.sky_salon', 'next_title') }}" }
    ]
  }
}
```

Replace `media_player.sky_salon` with your box's entity (shown on the Devices page).

### 🛠️ Builder

*Add card › Info: images and text*. Add image and text blocks, type the template in each, then order them with ↑ ↓. When the builder is opened from the remote, the preview shows what Home Assistant renders.

