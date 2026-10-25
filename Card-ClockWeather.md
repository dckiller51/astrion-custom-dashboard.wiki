## 🌤️ Clock & Weather Card (`clock_weather`)

A big clock, the date, today's weather and a forecast for the next days. A good header for the first page.

## 📸 Preview

<table>
  <tr>
    <td align="center"><img src="images/cards/clock_weather/clock_weather_card.png" width="250" alt="Clock and weather card" /><br><em>On the remote</em></td>
    <td align="center"><img src="images/cards/clock_weather/clock_weather_card_active_test_event.png" width="250" alt="Clock and weather card with today's calendar event" /><br><em>With today's calendar event</em></td>
    <td align="center"><img src="images/cards/clock_weather/clock_weather_card_builder.png" width="350" alt="Clock and weather card in the builder" /><br><em>In the builder</em></td>
  </tr>
</table>

## ✨ Features & Possibilities

- **Clock** from the remote itself (works even without Home Assistant), in **12 h or 24 h**, and the **date**.
- **Current weather** from a `weather.*` entity: an icon for the condition, its name in the remote's language, the temperature.
- **No Home Assistant?** Use the [built-in weather](#-weather-without-home-assistant-since-132): `weather.astrion`.
- **Forecast**: one row per day, with a bar from the minimum to the maximum temperature, like Home Assistant's clock-weather-card. Read with `weather.get_forecasts` and refreshed every 30 minutes.
- **Today's event** *(optional)*: give a `calendar.*` entity and the card shows its event of the day on one thin line, e.g. *Dentist · 2:30 PM–3:00 PM*. Nothing shown when the next event isn't today.

## ⚙️ Options Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | — | `clock_weather` |
| `entity_id` | string | `weather.forecast_home` | The `weather` entity, or `weather.astrion` for the built-in weather. |
| `time_format` | int | `12` | `12` or `24`. |
| `forecast_rows` | int | `4` | Number of forecast days. `0` for none. |
| `calendar_entity` | string | — | A `calendar` entity for today's event. |

## 📄 JSON Configuration Example

```json
{
  "type": "clock_weather",
  "options": {
    "entity_id": "weather.forecast_home",
    "time_format": 24,
    "forecast_rows": 3,
    "calendar_entity": "calendar.family"
  }
}
```

## 🌍 Weather without Home Assistant *(since 1.3.2)*

The remote can fetch the weather itself from **[Open-Meteo](https://open-meteo.com)**: free, no account, no key.

1. On the remote's [web page](Web-Page), open the **🌤️ Weather** tile › type your town (or postcode) › **Search** › pick it in the list. It's saved right away.
2. *Forecast*: **Automatic** (the best model for the place, 7 days) or **Météo-France** (France and Europe, 4 days).
3. In the [builder](Builder), choose **Built-in weather** as the weather of this card, or of the [dock screen](Dock-Screen).

It's stored in `dashboard.json`:

```json
"weather": { "name": "Saint-Martin-sur-le-Pré", "latitude": 48.9833, "longitude": 4.3333, "model": "meteofrance" }
```

`model`: `auto` (default) or `meteofrance` · `unit`: `celsius` (default) or `fahrenheit`.

- Updated **every 30 minutes, only while the screen is on** (the dock clock keeps it on): no effect on standby battery.
- The remote does the town search itself, so it needs Internet access.
- With Home Assistant too, `weather.astrion` simply sits next to your HA weather entities: use either.

Weather data by [Open-Meteo.com](https://open-meteo.com) (CC BY 4.0).

💡 On the dock, the remote shows its own [dock screen](Dock-Screen) with a clock and now playing: this card is for your pages.

See also: [Dock screen](Dock-Screen) · [Card Monitor](Card-Monitor)
