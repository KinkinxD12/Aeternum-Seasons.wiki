# Installation & Compatibility

## Supported Versions

- **Server software:** Paper / Spigot  
- **Minecraft:** 1.21+ (native 1.21) :contentReference[oaicite:13]{index=13}  

For the best performance and features, **Paper** is recommended.

---

## Requirements

- (Optional) **PlaceholderAPI** – to use Aeternum’s placeholders in scoreboards, holograms and menus.

---

## Installation

1. Download the latest `AeternumSeasons-X.Y.jar` [[text](from:)](https://modrinth.com/plugin/aeternum-seasons)
   - Spigot resource page, or Paper
   - GitHub Releases (recommended).

2. Drop the `.jar` file into the `plugins/` folder of your server.

3. Start the server once so Aeternum Seasons can generate its config and language files.

4. Stop the server and edit the plugin configuration in `plugins/AeternumSeasons/`:
   - `config.yml` – main behaviour (calendar, events, performance, etc.).
   - `lang/*.yml` – translations.

5. Start the server again and use:
   - `/season` to check that the calendar is working.
   - `/season hud VARIABLE` or `FIXED` to enable the season HUD.
   - `/seasonguide` to test the guide book.

---

## Updating

1. Backup your `AeternumSeasons` folder and your world.  
2. Replace the old `.jar` with the new version.  
3. Start the server.  
4. Check the console for **config changes** mentioned in the changelog.  
   - If new options are added, delete or rename the old config so a fresh one is generated, then re-apply your custom values.
