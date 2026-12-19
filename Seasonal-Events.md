# Seasonal events

Use `/seasonevent list` to check registered IDs and `/seasonevent status OVERWORLD` to see what is running. Operators can use `/seasonevent start heat_wave OVERWORLD 1` and `/seasonevent stop OVERWORLD` for testing.

The default minimum is one player. The Overworld daily start chance is 42%. Nether attempts run every 900 seconds with a 35% chance per attempt. Season filters, quotas, active events and player conditions affect the result.

| Group | IDs in events.yml |
| --- | --- |
| Weather and hazards | blood_moon, heat_wave, winter_freeze, magic_storm, tornado |
| Festivals and bonuses | season_festival, fishing_festival, mining_blessing, restful_sleep |
| Calendar celebrations | christmas, halloween, new_year |
| Nether and heat events | nether_fishing_derby, piglin_market, quartz_rush, fungus_bloom, blaze_surge, magma_tides, ghast_alert, wither_loose, wither_skeleton_swarm |

Each definition specifies eligible channels. The [[Season Clock|Crafting & Season Clock]] uses saved calendar data to predict tomorrow. Player availability, tornado exposure, time changes and administrator commands can change the outcome. Periodic random attempts have no advance prediction.

[View this page for the previous plugin line](https://github.com/KinkinxD12/Aeternum-Seasons/wiki/Seasonal-Events/12d5359154b813a7735f5b5cba80639fe693ae10)
