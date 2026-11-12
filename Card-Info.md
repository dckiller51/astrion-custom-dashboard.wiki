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

The cast (a `sensor.kodi_movie_credits` with a `cast` list) can be shown as text for now:

```jinja
{{ state_attr('sensor.kodi_movie_credits', 'cast')[:5] | map(attribute='name') | join(', ') }}
```

### 📺 Example: a Sky box's guide (direct, no Home Assistant needed)

A Sky Q added on the remote's Devices page publishes what's on, from Sky's guide: `media_title`, `media_channel`, `entity_picture` (the programme's picture, else the channel's logo), `media_season`, `media_episode`, and for this card `programme_synopsis`, `programme_start`, `programme_end`, `next_title`, `next_start`, `next_synopsis`.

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

> A row of pictures from a list (the cast with their photos), buttons and hiding the card when there's nothing to show are planned next.
