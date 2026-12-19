# Installation and compatibility

1. Stop the server. Back up the worlds, the previous JAR and the plugin data folder.
2. Use Java 21 or newer and the Java version required by your specific server build. Place one AeternumSeasons JAR in `plugins/`.
3. Start the server and check the console. Existing installations receive missing configuration keys. Review `configuration_backups/` after migration.
4. Check the world folder names in `calendar.yml` and the excluded worlds in `config.yml`. Reconnect and open `/season guide`.
5. Follow [[Resource Packs]] for proxy installs or a custom pack stack.

## Server platforms

The guide and clock have been tested on Spigot 1.21.8, Folia 1.21.11, Paper 26.4 and Purpur 26.3. Use a matching build of each external plugin for your server. The core can start without any of the integrations below.

| Optional plugin | Integration |
| --- | --- |
| PlaceholderAPI | Internal aeternum expansion. See [[Placeholders]]. |
| WorldGuard and WorldEdit | Region checks through WorldGuard and the WorldEdit coordinate adapter. WorldEdit alone does not define protection rules. |
| GriefPrevention | Checks claim build permissions on area tools and protects claims against tornado crop damage and seasonal melting. |
| GPFlags | Honors NoBlockForm, NoSnowForm and NoIceForm. |
| Citizens | Excludes NPCs marked with NPC metadata from guide delivery, HUD, temperature and event participant lists. |
| Geyser-Spigot and floodgate | Detect Bedrock players, simplify special characters and use full biome refreshes when needed. See [[Resource Packs]]. |

Restart after adding integrations. Check the console for integration errors. A failed land permission lookup skips the affected change.

## Version-specific observations

GPFlags 5.13.8 worked with GriefPrevention 16.18.5 on Spigot 1.21.8. GPFlags 5.13.9 failed there while loading Adventure. Geyser build 1344 failed during its own startup on Paper 26.4. On Folia 1.21.11 it loaded the mappings and reported a protocol mismatch requiring a compatible translator such as ViaVersion. Check the requirements of your Geyser build before opening the server to Bedrock clients.

[View this page for the previous plugin line](https://github.com/KinkinxD12/Aeternum-Seasons/wiki/Installation-%26-Compatibility/12d5359154b813a7735f5b5cba80639fe693ae10)
