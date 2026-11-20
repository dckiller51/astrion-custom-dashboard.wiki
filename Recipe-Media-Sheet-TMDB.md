A **media sheet** for what's playing: poster, title, year, rating and synopsis, opened by the **⋯** key of a [media remote card](Card-MediaRemote)'s player view (`details_page`). Films and series watched in streaming apps (CANAL+, Prime Video, Disney+, Paramount+, HBO Max, Apple's TV app…) get their sheet from **TMDB**; your own films (a Zidoo, Infuse, Rivulet…) from your **Plex** library. Everything is read only: nothing is written to TMDB, Plex or your players.

*Recipe and files by **Zavie**.*

> **TMDB is built into Astrion**: paste your token on the web page and the media remote card shows the poster, year, rating and synopsis without any of this ([TMDB](TMDB)). This recipe stays useful for a full-page sheet through Home Assistant, and for local media through Plex.

## How it works

- **Streaming**: Home Assistant knows the title the player sends; a template sensor picks it, a REST sensor asks TMDB for it.
- **Local media** (optional): the Zidoo's own API says which film plays; your Plex library is searched for it. TMDB isn't used.
- **Plex on a TV** (a Samsung's Plex app): Home Assistant's Plex player already has the title, poster and synopsis.
- **On the remote**: a page with an [info card](Card-Info) whose blocks are Home Assistant templates, opened as a popup by the card's ⋯.

## What you need

- Home Assistant with the File editor add-on (or access to `/config`).
- A free [TMDB](https://www.themoviedb.org) account and its **API read access token** (not the short API key).
- For local media (optional): a Plex server and its token.
- The media remote card's `details_page` and `now_playing_entity`.

## 1. The TMDB token

1. Create an account on themoviedb.org.
2. *Settings › API*: ask for access, then copy the **API Read Access Token** (a long string starting with `eyJ`).
3. In `/config/secrets.yaml`, add (no `< >` around it; `Bearer` and a space are required):

```yaml
tmdb_bearer: "Bearer YOUR_TOKEN"
```

Never paste the token in a message or a screenshot. If it leaked, create a new one on TMDB and replace it.

## 2. The Home Assistant files

1. Copy `tmdb_media.yaml` (below) to `/config`.
2. In `configuration.yaml`:

```yaml
homeassistant:
  packages:
    tmdb: !include tmdb_media.yaml
```

   If `homeassistant:` already has `packages:`, only add the `tmdb:` line.
3. *Developer tools › Check configuration*, then restart Home Assistant.

It creates:

- `sensor.media_a_chercher_sur_tmdb`: the title to look up (`aucun` when none);
- `sensor.tmdb_resultat`: what TMDB found, with `overview`, `poster_path`, `release_date`, `first_air_date`, `vote_average`, `media_type`;
- an automation that asks TMDB again when the title changes.

<details><summary><b>tmdb_media.yaml</b></summary>

```yaml
# Astrion · TMDB metadata (streaming only)
# Put your own media_player entities in the « diffuseurs » (players) list.
# TMDB is only asked for streaming apps; never for local media.
# Secret needed in secrets.yaml: tmdb_bearer

template:
  - sensor:
      - name: "Média à chercher sur TMDB"
        unique_id: media_a_chercher_tmdb
        state: >
          {# Streaming apps, as found in the app's name #}
          {% set streaming = ['netflix', 'canal', 'prime', 'amazon', 'disney', 'apple tv', 'paramount', 'max'] %}
          {# The players that stream #}
          {% set diffuseurs = [
            'media_player.MON_APPLE_TV',
            'media_player.MA_TV_1',
            'media_player.MA_TV_2',
            'media_player.MON_BOITIER_ANDROID_TV'
          ] %}
          {% set ns = namespace(titre='aucun') %}
          {% for e in diffuseurs %}
            {% if ns.titre == 'aucun' and states(e) in ['playing', 'paused'] %}
              {% set app = (state_attr(e, 'app_name') or state_attr(e, 'source') or '') | lower %}
              {% set art = state_attr(e, 'media_artist') %}
              {% set titre = state_attr(e, 'media_series_title') or (art if ('hbo' in app and art) else none) or state_attr(e, 'media_title') %}
              {% if titre and ((streaming | select('in', app) | list | length) > 0 or app == 'tv') %}
                {% set ns.titre = titre %}
              {% endif %}
            {% endif %}
          {% endfor %}
          {{ ns.titre }}

rest:
  - resource_template: >-
      {% if states('sensor.media_a_chercher_sur_tmdb') not in ['aucun', 'unknown', 'unavailable'] %}
      https://api.themoviedb.org/3/search/multi?language=fr-FR&include_adult=false&query={{ (states('sensor.media_a_chercher_sur_tmdb') | regex_replace("(?i)^(marvel studios|disney|pixar|lucasfilm)\\W?s?\\s+", '') | regex_replace('[^\\w\\s]', ' ')) | urlencode }}
      {% else %}
      https://api.themoviedb.org/3/configuration
      {% endif %}
    headers:
      Authorization: !secret tmdb_bearer
      Accept: application/json
    scan_interval: 86400
    sensor:
      - name: "TMDB résultat"
        unique_id: tmdb_resultat
        value_template: >-
          {% if value_json.results is defined and value_json.results | length > 0 %}
            {{ value_json.results[0].title or value_json.results[0].name }}
          {% else %}
            aucun
          {% endif %}
        json_attributes_path: "$.results[0]"
        json_attributes:
          - overview
          - poster_path
          - release_date
          - first_air_date
          - vote_average
          - media_type

automation:
  - alias: "TMDB - interroger quand un titre est à chercher"
    id: tmdb_interroger_titre
    trigger:
      - platform: state
        entity_id: sensor.media_a_chercher_sur_tmdb
    condition:
      - condition: template
        value_template: "{{ trigger.to_state.state not in ['aucun', 'unknown', 'unavailable'] }}"
    action:
      - service: homeassistant.update_entity
        target:
          entity_id: sensor.tmdb_resultat
```

</details>

## 3. Fit it to your players

At the top of `tmdb_media.yaml`:

- `streaming`: words looked for in the app's name (`app_name`). Add your apps'. A short word such as `max` also matches *HBO Max*. Apple's TV app is called `TV` in Home Assistant, hence the `app == 'tv'` test.
- `diffuseurs`: the `media_player` entities that stream. **Replace `MON_APPLE_TV`, `MA_TV_1`, `MA_TV_2`, `MON_BOITIER_ANDROID_TV` with your entities.**

Already handled: the title is cleaned (punctuation, studio prefixes: *Marvel Studios' Avengers* → *Avengers*); **HBO Max** sends the episode as the title and the series as `media_artist`, which is read instead; on an Apple TV the season and episode are read from `media_artist` (*Saison 3, ép. 12…*) to show *S3 E12*.

Known limits: Netflix sends no title on an Apple TV (no sheet; the media remote shows your Netflix shortcut instead); a Samsung TV and an Android TV box that's off give neither title nor app; live TV and sport don't always find a match (the sheet falls back on what the player says).

## 4. Local media with Plex (optional)

1. In `secrets.yaml`: `plex_token: "YOUR_PLEX_TOKEN"`.
2. Copy `plex_local.yaml` (below) to `/config`, replace `IP_DU_ZIDOO` and `IP_DU_SERVEUR_PLEX`, and add `plexlocal: !include plex_local.yaml` under `packages:`.
3. So the remote can show the poster without a token: in Plex, *Settings › Network › List of IP addresses and networks that are allowed without auth*: your local network, e.g. `192.168.X.0/255.255.255.0`.

It creates `sensor.zidoo_lecture` (the film playing, from the Zidoo's API, no command sent), `sensor.media_local_a_chercher`, `sensor.plex_recherche_locale` and `sensor.fiche_plex_locale` (title, `synopsis`, `annee`, `note`, `affiche_url`).

<details><summary><b>plex_local.yaml</b></summary>

```yaml
# Astrion · metadata of local media played by a Zidoo (READ ONLY)
# Replace IP_DU_ZIDOO, IP_DU_SERVEUR_PLEX and media_player.MON_APPLE_TV with yours.
# Plex's default port: 32400; the Zidoo's API port: 9529.
# 1) The Zidoo says which film plays (its local API, no command sent).
# 2) Plex (your local library) is searched with that title and year.
# TMDB is never used here. Nothing is written to Plex or to the Zidoo.
# Secret needed in secrets.yaml: plex_token

rest:
  - resource: http://IP_DU_ZIDOO:9529/ZidooVideoPlay/getPlayStatus
    scan_interval: 30
    timeout: 5
    sensor:
      - name: "Zidoo lecture"
        unique_id: zidoo_lecture
        value_template: >-
          {{ value_json.video.title if value_json.video is defined and value_json.video.title else 'aucun' }}
        json_attributes:
          - video

  - resource_template: >-
      {% set t = states('sensor.media_local_a_chercher') %}
      http://IP_DU_SERVEUR_PLEX:32400/search?limit=4&query={{ (t if t not in ['aucun','unknown','unavailable'] else 'zzzaucunresultatzzz') | urlencode }}
    headers:
      X-Plex-Token: !secret plex_token
      Accept: application/json
    scan_interval: 3600
    sensor:
      - name: "Plex recherche locale"
        unique_id: plex_recherche_locale
        value_template: >-
          {{ value_json.MediaContainer.size | default(0) }}
        json_attributes_path: "$.MediaContainer"
        json_attributes:
          - Metadata

template:
  - sensor:
      - name: "Média local à chercher"
        unique_id: media_local_a_chercher
        state: >
          {# The Zidoo first, then the Apple TV (Infuse, Rivulet, Lilly) #}
          {% set v = state_attr('sensor.zidoo_lecture', 'video') %}
          {% set e = 'media_player.MON_APPLE_TV' %}
          {% set app = (state_attr(e, 'app_name') or '') | lower %}
          {% set locales = ['infuse', 'rivulet', 'lilly'] %}
          {% if v and v.title %}
            {{ v.title }}
          {% elif states(e) in ['playing', 'paused'] and (locales | select('in', app) | list | length) > 0 %}
            {% set t = state_attr(e, 'media_series_title') or state_attr(e, 'media_title') or '' %}
            {% set propre = t | regex_replace('[.](mkv|mp4|avi|m2ts|iso)$', '') | regex_replace('[._]', ' ') | regex_replace('(19|20)[0-9]{2}.*$', '') | regex_replace('(2160p|1080p|720p|4k|uhd|bluray|remux|x264|x265|hevc).*$', '', ignorecase=True) | trim %}
            {{ propre if propre else 'aucun' }}
          {% else %}
            aucun
          {% endif %}
        attributes:
          annee: >
            {% set v = state_attr('sensor.zidoo_lecture', 'video') %}
            {% set e = 'media_player.MON_APPLE_TV' %}
            {% if v and v.path %}
              {% set a = v.path | regex_findall('\\((\\d{4})\\)') %}
            {% else %}
              {% set a = (state_attr(e, 'media_title') or '') | regex_findall('(?:19|20)[0-9]{2}') %}
            {% endif %}
            {{ a[-1] if a else '' }}

      - name: "Fiche Plex locale"
        unique_id: fiche_plex_locale
        state: >
          {% set m = state_attr('sensor.plex_recherche_locale', 'Metadata') or [] %}
          {% set m = m | selectattr('type', 'in', ['movie', 'show']) | list %}
          {% set an = states.sensor.media_local_a_chercher.attributes.annee | int(0) %}
          {% set c = m | selectattr('year', 'defined') | selectattr('year', 'eq', an) | list %}
          {% set r = (c or m) %}
          {{ r[0].title if r else 'aucun' }}
        attributes:
          synopsis: >
            {% set m = state_attr('sensor.plex_recherche_locale', 'Metadata') or [] %}
            {% set m = m | selectattr('type', 'in', ['movie', 'show']) | list %}
            {% set an = states.sensor.media_local_a_chercher.attributes.annee | int(0) %}
            {% set c = m | selectattr('year', 'defined') | selectattr('year', 'eq', an) | list %}
            {% set r = (c or m) %}
            {{ r[0].summary if r and r[0].summary is defined else '' }}
          annee: >
            {% set m = state_attr('sensor.plex_recherche_locale', 'Metadata') or [] %}
            {% set m = m | selectattr('type', 'in', ['movie', 'show']) | list %}
            {% set an = states.sensor.media_local_a_chercher.attributes.annee | int(0) %}
            {% set c = m | selectattr('year', 'defined') | selectattr('year', 'eq', an) | list %}
            {% set r = (c or m) %}
            {{ r[0].year if r and r[0].year is defined else '' }}
          note: >
            {% set m = state_attr('sensor.plex_recherche_locale', 'Metadata') or [] %}
            {% set m = m | selectattr('type', 'in', ['movie', 'show']) | list %}
            {% set an = states.sensor.media_local_a_chercher.attributes.annee | int(0) %}
            {% set c = m | selectattr('year', 'defined') | selectattr('year', 'eq', an) | list %}
            {% set r = (c or m) %}
            {{ (r[0].audienceRating if r and r[0].audienceRating is defined else '') }}
          chemin_affiche: >
            {% set m = state_attr('sensor.plex_recherche_locale', 'Metadata') or [] %}
            {% set m = m | selectattr('type', 'in', ['movie', 'show']) | list %}
            {% set an = states.sensor.media_local_a_chercher.attributes.annee | int(0) %}
            {% set c = m | selectattr('year', 'defined') | selectattr('year', 'eq', an) | list %}
            {% set r = (c or m) %}
            {{ r[0].thumb if r and r[0].thumb is defined else '' }}
          affiche_url: >
            {% set m = state_attr('sensor.plex_recherche_locale', 'Metadata') or [] %}
            {% set m = m | selectattr('type', 'in', ['movie', 'show']) | list %}
            {% set an = states.sensor.media_local_a_chercher.attributes.annee | int(0) %}
            {% set c = m | selectattr('year', 'defined') | selectattr('year', 'eq', an) | list %}
            {% set r = (c or m) %}
            {% if r and r[0].thumb is defined %}http://IP_DU_SERVEUR_PLEX:32400/photo/:/transcode?width=400&height=600&minSize=1&upscale=0&url={{ r[0].thumb | urlencode }}{% endif %}

automation:
  - alias: "Plex local - interroger quand le Zidoo lit un film"
    id: plex_local_interroger
    trigger:
      - platform: state
        entity_id: sensor.media_local_a_chercher
    condition:
      - condition: template
        value_template: "{{ trigger.to_state.state not in ['aucun', 'unknown', 'unavailable'] }}"
    action:
      - service: homeassistant.update_entity
        target:
          entity_id: sensor.plex_recherche_locale
```

</details>

## 5. The sheet on the remote

1. In the [builder](Builder), add a page with an [info card](Card-Info), layout *side*, four blocks: an image, the title (scrolling on), a line of details, the synopsis. The JSON below is the whole page, each block's template included: add its two pages to your `dashboard.json`'s `pages` (the builder's *6. Import / export JSON*).
2. The page's settings: **Parent** = the page with your card (replace `NOM_DE_LA_PAGE_PARENTE`); **popup size** 95 % × 85 % (the default is too small for a synopsis).
3. On the [media remote card](Card-MediaRemote): **Page for ⋯** (`details_page`) = the page's name (*fiche média* here).
4. A Samsung TV with Plex: **What plays, from** (`now_playing_entity`) = the TV's Plex player (`PLEX_DE_MA_TV`), and **Page for ⋯** = the second page, *fiche média Plex*, fed by that player (`media_title`, `media_summary`, `entity_picture`).

<details><summary><b>The two pages (dashboard.json)</b></summary>

```json
{
  "pages": [
    {
      "name": "fiche média",
      "cards": [
        {
          "type": "info",
          "options": {
            "name": "Fiche média",
            "layout": "side",
            "blocks": [
              {
                "type": "image",
                "url": "{% set tm = states('sensor.media_a_chercher_sur_tmdb') not in ['aucun','unknown','unavailable'] and states('sensor.tmdb_resultat') not in ['aucun','unknown','unavailable'] %}{% set atv = states('media_player.MON_APPLE_TV') in ['playing','paused'] and state_attr('media_player.MON_APPLE_TV','media_title') %}{% set fp = states('sensor.fiche_plex_locale') not in ['aucun','unknown','unavailable'] %}{% if tm %}https://image.tmdb.org/t/p/w500{{ state_attr('sensor.tmdb_resultat','poster_path') }}{% elif atv and state_attr('media_player.MON_APPLE_TV','entity_picture') %}{{ state_attr('media_player.MON_APPLE_TV','entity_picture') }}{% elif fp %}{{ state_attr('sensor.fiche_plex_locale','affiche_url') }}{% endif %}"
              },
              {
                "type": "text",
                "text": "{% set tm = states('sensor.media_a_chercher_sur_tmdb') not in ['aucun','unknown','unavailable'] and states('sensor.tmdb_resultat') not in ['aucun','unknown','unavailable'] %}{% set atv = states('media_player.MON_APPLE_TV') in ['playing','paused'] and state_attr('media_player.MON_APPLE_TV','media_title') %}{% set fp = states('sensor.fiche_plex_locale') not in ['aucun','unknown','unavailable'] %}{% if tm %}{{ states('sensor.tmdb_resultat') }}{% elif atv %}{{ state_attr('media_player.MON_APPLE_TV','media_title') }}{% elif fp %}{{ states('sensor.fiche_plex_locale') }}{% endif %}",
                "marquee": true
              },
              {
                "type": "text",
                "text": "{% set tm = states('sensor.media_a_chercher_sur_tmdb') not in ['aucun','unknown','unavailable'] and states('sensor.tmdb_resultat') not in ['aucun','unknown','unavailable'] %}{% set atv = states('media_player.MON_APPLE_TV') in ['playing','paused'] and state_attr('media_player.MON_APPLE_TV','media_title') %}{% set fp = states('sensor.fiche_plex_locale') not in ['aucun','unknown','unavailable'] %}{% set same = fp and atv and ((states('sensor.fiche_plex_locale')|lower) in (atv|lower) or (atv|lower) in (states('sensor.fiche_plex_locale')|lower)) %}{% if tm %}{{ (state_attr('sensor.tmdb_resultat','release_date') or state_attr('sensor.tmdb_resultat','first_air_date') or '')[:4] }} · ★ {{ state_attr('sensor.tmdb_resultat','vote_average') | round(1) }}{% set art = state_attr('media_player.MON_APPLE_TV','media_artist') or '' %}{% set ep = art | regex_findall('Saison\\\\s*(\\\\d+)\\\\D+?(\\\\d+)') %}{% if atv and ep and state_attr('sensor.tmdb_resultat','media_type') == 'tv' %} · S{{ ep[0][0] }} E{{ ep[0][1] }}{% endif %}{% elif atv %}{% if same %}{{ state_attr('sensor.fiche_plex_locale','annee') }} · ★ {{ state_attr('sensor.fiche_plex_locale','note') }} · {% endif %}{{ state_attr('media_player.MON_APPLE_TV','app_name') }}{% elif fp %}{{ state_attr('sensor.fiche_plex_locale','annee') }} · ★ {{ state_attr('sensor.fiche_plex_locale','note') }}{% endif %}",
                "marquee": false
              },
              {
                "type": "text",
                "text": "{% set tm = states('sensor.media_a_chercher_sur_tmdb') not in ['aucun','unknown','unavailable'] and states('sensor.tmdb_resultat') not in ['aucun','unknown','unavailable'] %}{% set atv = states('media_player.MON_APPLE_TV') in ['playing','paused'] and state_attr('media_player.MON_APPLE_TV','media_title') %}{% set fp = states('sensor.fiche_plex_locale') not in ['aucun','unknown','unavailable'] %}{% set same = fp and atv and ((states('sensor.fiche_plex_locale')|lower) in (atv|lower) or (atv|lower) in (states('sensor.fiche_plex_locale')|lower)) %}{% if tm %}{{ (state_attr('sensor.tmdb_resultat','overview') or '') | truncate(380, True, '…') }}{% elif atv %}{% if same %}{{ (state_attr('sensor.fiche_plex_locale','synopsis') or '') | truncate(380, True, '…') }}{% else %}{{ state_attr('media_player.MON_APPLE_TV','media_artist') or state_attr('media_player.MON_APPLE_TV','media_series_title') or '' }}{% endif %}{% elif fp %}{{ (state_attr('sensor.fiche_plex_locale','synopsis') or '') | truncate(380, True, '…') }}{% endif %}",
                "marquee": false
              }
            ]
          }
        }
      ],
      "hotkeys": [],
      "longHotkeys": [],
      "parent": "NOM_DE_LA_PAGE_PARENTE",
      "popupWidth": 0.95,
      "popupHeight": 0.85,
      "hiddenUnlessActivity": "__page_fille__"
    },
    {
      "name": "fiche média Plex",
      "cards": [
        {
          "type": "info",
          "options": {
            "name": "Fiche média",
            "layout": "side",
            "blocks": [
              {
                "type": "image",
                "url": "{{ state_attr('media_player.PLEX_DE_MA_TV','entity_picture') or '' }}"
              },
              {
                "type": "text",
                "text": "{% set t = state_attr('media_player.PLEX_DE_MA_TV','media_title') or '' %}{{ t | regex_replace(' *\\\\((19|20)[0-9]{2}\\\\)$', '') }}",
                "marquee": true
              },
              {
                "type": "text",
                "text": "{% set t = state_attr('media_player.PLEX_DE_MA_TV','media_title') or '' %}{% set y = t | regex_findall('\\\\(((?:19|20)[0-9]{2})\\\\)') %}{% set r = (state_attr('media_player.PLEX_DE_MA_TV','media_content_rating') or '') | replace('fr/','') %}{% set m = ((state_attr('media_player.PLEX_DE_MA_TV','media_duration') or 0) / 60) | round(0) | int %}{{ ([y[-1] if y else '', ('-' ~ r) if r else '', (m ~ ' min') if m else ''] | select | join(' · ')) }}",
                "marquee": false
              },
              {
                "type": "text",
                "text": "{{ (state_attr('media_player.PLEX_DE_MA_TV','media_summary') or '') | truncate(380, True, '…') }}",
                "marquee": false
              }
            ]
          }
        }
      ],
      "hotkeys": [],
      "longHotkeys": [],
      "parent": "NOM_DE_LA_PAGE_PARENTE",
      "popupWidth": 0.95,
      "popupHeight": 0.85,
      "hiddenUnlessActivity": "__page_fille__"
    }
  ]
}
```

</details>

## Check it

1. Play a film or a series in a streaming app.
2. *Developer tools › States*: `sensor.media_a_chercher_sur_tmdb` shows the title, then `sensor.tmdb_resultat` the film found (a few seconds, up to a minute).
3. On the remote, the media remote card's ⋯: the sheet opens.

## Troubleshooting

| Symptom | Cause |
|---|---|
| *Invalid API key* in the logs | `< >` left around the token, or `Bearer ` missing in `secrets.yaml` |
| `sensor.tmdb_resultat` stays `aucun` | The title sent is wrong or has a prefix (add it to the cleaning), or the app isn't in `streaming` |
| Sensors *unknown* right after a reload | Normal: they update within a minute |
| The wrong film | TMDB's first result is taken: check what the app really sends (`media_title`, `media_series_title`, `media_artist`) |
| Connection errors while the Zidoo is off | Harmless |
| After editing the YAML | Check the configuration, then reload template entities and REST sensors (`template.reload`, `rest.reload`), or restart |
