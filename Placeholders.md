# PlaceholderAPI

Install PlaceholderAPI and restart. The bundled `aeternum` expansion registers automatically. Try `/papi parse me %aeternum_season%` in a mapped world. Existing aliases are listed together.

| Placeholder | Output |
| --- | --- |
| `%aeternum_day%`, `%aeternum_seasons_day%` | Day |
| `%aeternum_year%`, `%aeternum_seasons_year%` | Year |
| `%aeternum_season%`, `%aeternum_seasons_season%` | Localized season |
| `%aeternum_realm%`, `%aeternum_dimension%`, `%aeternum_seasons_realm%` | Calendar realm |
| `%aeternum_world_name%` | World name |
| `%aeternum_temperature%` | Body temperature with unit |
| `%aeternum_temperature_value%` | Numeric temperature |
| `%aeternum_temperature_unit%` | Temperature unit |
| `%aeternum_temperature_celsius%`, `%aeternum_temperature_fahrenheit%` | Reading in the requested unit |
| `%aeternum_event_active%` | Active event or localized absence message |
| `%aeternum_event_active_days_left%` | Days left or blank |
| `%aeternum_event_next%` | Predicted event or localized status |
| `%aeternum_event_next_in%` | 1d when predicted, otherwise localized status |
| `%aeternum_weather_tomorrow%` | Weather forecast |
| `%aeternum_rain_tomorrow%` | true for rain or thunder, false for clear, blank without data |

Temperature stays blank until the first reading. Calendar and event values are blank in the End. Localized values use the configured plugin language. See [[Crafting & Season Clock]] for forecast limits.

[View this page for the previous plugin line](https://github.com/KinkinxD12/Aeternum-Seasons/wiki/Placeholders/12d5359154b813a7735f5b5cba80639fe693ae10)
