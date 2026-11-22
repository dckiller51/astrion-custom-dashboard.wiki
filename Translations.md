Astrion is available in **English, French, German, Italian, Spanish and Dutch**. Adding a language mostly means translating text files, no programming. Thanks to everyone who helps! 🌍

## What there is to translate

| Part | File | Notes |
| :--- | :--- | :--- |
| **The app** on the remote (Settings, labels, messages) | `src/main/res/values-xx/strings.xml` | Standard Android format. English: `values/strings.xml` |
| **Home Assistant states** shown on cards (`heat_cool`, `clear-night`, `docked`…) | `src/main/assets/ha_labels/xx.json` | Grouped by kind: `hvac_mode`, `fan_mode`, `swing_mode`, `cover_state`, `vacuum_state`, `vacuum_fan_speed`, `weather_condition` |
| **The builder and the remote's web page** | `src/main/assets/docs/i18n/xx.json` | About 1,000 strings. Also contains the HA state labels for the builder's preview |
| **This wiki** *(optional)* | wiki pages | The `dashboard.json` guide already exists in EN, FR, DE, IT, ES |

`xx` is the language code: `nl`, `pt`, `pl`…

**English is the fallback**: anything not translated yet simply shows in English. A partial translation is fine and can be completed later.

## How to translate

1. Copy the English file and rename it with your language code:
   - `values/strings.xml` → `values-nl/strings.xml`
   - `ha_labels/en.json` → `ha_labels/nl.json`
   - `docs/i18n/en.json` → `docs/i18n/nl.json`
2. Translate **only the values**, never the keys:

   ```json
   "web_card_light_hint": "Tap toggles the light…"      ← key: keep · value: translate
   ```

   ```xml
   <string name="settings_title">Settings</string>     ← name: keep · text: translate
   ```

3. **Keep the placeholders** exactly as they are, in any order your language needs:
   - `%1$s`, `%2$d`… (`"Connected to %1$s"` → `"Verbunden mit %1$s"`)
   - HTML tags like `<code>…</code>`, `<strong>…</strong>`, `<a …>…</a>`
   - `\n` (new line), and `\'` / `\"` in `strings.xml`
4. Keep technical words as they are: entity ids (`media_player.tv`), JSON keys (`"track": true`), file paths, `Home Assistant`, `Harmony`, `Apple TV`.
5. **Check your files** *(optional)*: `python3 .github/scripts/check_translations.py` compares every language with English. It reports any placeholder, HTML tag or line break that differs, a key English doesn't have, an unescaped apostrophe in `strings.xml`, and the keys not translated yet. The same check runs automatically on every pull request.
6. Open a **pull request** with your files, or send them on Discord if git isn't your thing.

## Two small code changes (done by the maintainer)

- **The builder** loads only the languages it knows: the code is added to `SUPPORTED` in `docs/js/i18n.js`.
- **The remote's language picker** (Settings › Language) lists known languages: the code is added in `AppLanguage.kt`. With *System*, Android picks your translation by itself as soon as `values-xx` exists.

Just mention your language in the pull request and it will be wired in.

## Tips

- Keep it **short**: the remote's screen is small. Buttons and labels should be about as long as the English ones.
- Use the words your own Home Assistant and phone use in your language (e.g. "Scene", "Automation").
- Test it: install a beta build with your files, set the browser or remote language to yours, and look around.

## Credits

The builder's translation system was started by **Rob Johnston (@ClemsonJeeper)**. The French, German, Italian and Spanish texts come from the community and the maintainer. German: native speakers, corrections are very welcome. Dutch: a first draft, being reviewed by a native speaker from the community. Your name goes in the release notes.
