# Configuration guide

Edit the files under `plugins/AeternumSeasons/`. Start with `config.yml`. A module must be enabled there before its own settings can take effect.

| File | What to change |
| --- | --- |
| config.yml | Set `language` to `en_US` or `es_MX`. Add world folder names to `disabled_season_fx`. The default example excludes Spawn. |
| calendar.yml | Assign worlds to channels, select seasons or months and set period lengths. |
| hud.yml | Adjust player information bars. |
| climate.yml | Configure seasonal biomes and ecology. |
| weather.yml and snow.yml | Tune the weather schedule and snow behavior. |
| temperature.yml | Configure body temperature after enabling `modules.temperature`. |
| crops.yml and farming.yml | Adjust vanilla growth, greenhouses, custom species and models. |
| crafting.yml | Toggle recipes and tune tools, traps and soil. |
| events.yml | Edit event chances, durations, eligibility and mechanics. |
| resourcepack.yml | Manage Java delivery and local Geyser installation. See [[Resource Packs]]. |

Back up edited YAML files. Run `/season reload` and check the console for errors. Restart for startup integrations. Test with a player in a mapped world before changing other channels.

[View this page for the previous plugin line](https://github.com/KinkinxD12/Aeternum-Seasons/wiki/Configuration-Guide/12d5359154b813a7735f5b5cba80639fe693ae10)
