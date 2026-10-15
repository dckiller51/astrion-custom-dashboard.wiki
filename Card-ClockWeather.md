## 🌤️ Clock & Weather Card (`clock_weather`)

A big clock, the date, today's weather and a forecast for the next days. A good header for the first page.

## 📸 Preview

<!-- Add screenshots: 12 h / 24 h, with a calendar event, builder form -->

## ✨ Features & Possibilities

- **Clock** from the remote itself (works even without Home Assistant), in **12 h or 24 h**, and the **date**.
- **Current weather** from a `weather.*` entity: an icon for the condition, its name in the remote's language, the temperature.
- **Forecast**: one row per day, with a bar from the minimum to the maximum temperature, like Home Assistant's clock-weather-card. Read with `weather.get_forecasts` and refreshed every 30 minutes.
- **Today's event** *(optional)*: give a `calendar.*` entity and the card shows its event of the day on one thin line, e.g. *Dentist · 2:30 PM–3:00 PM*. Nothing shown when the next event isn't today.

## ⚙️ Options Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `type` | string | — | `clock_weather` |
| `entity_id` | string | `weather.forecast_home` | The `weather` entity. |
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

💡 On the dock, the remote shows its own [dock screen](Dock-Screen) with a clock and now playing: this card is for your pages.

See also: [Dock screen](Dock-Screen) · [Card Monitor](Card-Monitor)