# Placeholders (PlaceholderAPI)

Aeternum Seasons includes **optional integration with PlaceholderAPI**.

If **PlaceholderAPI** is installed on your server, the plugin will register a small set of placeholders that you can use in:

- Scoreboards
- Holograms
- Menus / GUIs
- Chat formats
- Any other plugin that supports PlaceholderAPI placeholders :contentReference[oaicite:0]{index=0}  

If PlaceholderAPI is **not** installed, Aeternum Seasons works normally;  
the placeholders are simply **not registered**.

---

## 📦 Available Placeholders

Current list of placeholders:

| Placeholder                         | Description                                                                                 |
|-------------------------------------|---------------------------------------------------------------------------------------------|
| `%aeternum_day%`                    | Current day in the Aeternum calendar.                                                       |
| `%aeternum_year%`                   | Current Aeternum year.                                                                      |
| `%aeternum_season%`                 | Current season name, using the plugin’s translations (Spring, Summer, etc.).               |
| `%aeternum_realm%`                  | Friendly name of the current realm/world (Main world, Frost realm, Heat realm, etc.).      |
| `%aeternum_world_name%`            | Technical Minecraft world name (e.g. `world`, `world_nether`, `aeternum_frost`).           |
| `%aeternum_event_active%`          | Name of the currently active seasonal event, translated.                                    |
| `%aeternum_event_active_days_left%`| Days remaining for the currently active event.                                              |
| `%aeternum_event_next%`            | Name of the next possible event (queued for tomorrow), translated.                         |
| `%aeternum_event_next_in%`         | Time until the next event. Currently returns `1d` when an event is queued for tomorrow.    |
| `%aeternum_temperature%`         | → 20 °C    |
| `%aeternum_temperature_value%`         | → 20   |
| `%aeternum_temperature_unit%`         | → °C   |
| `%aeternum_temperature_celsius%`         | → 20   |
| `%aeternum_temperature_fahrenheit%`         | → 68   |


> The exact text for seasons and realm names is taken from the plugin’s **language files** (`lang/*.yml`),  
> so they will appear in the **player’s language** when possible.

---

## ⚙️ Requirements

To use the placeholders, you need:

1. A **compatible server jar** (Paper or Spigot for the version your Aeternum jar targets).
2. **PlaceholderAPI** installed in your `plugins/` folder.
3. Any plugin that can read PlaceholderAPI placeholders:
   - Scoreboard plugins
   - Hologram plugins
   - Menus / GUI plugins
   - Chat / tablist plugins, etc.

Aeternum Seasons automatically detects PlaceholderAPI on startup and registers its placeholders. No extra configuration is required on the Aeternum side. :contentReference[oaicite:2]{index=2}  

---

## 🧪 Example Usages

### Scoreboard Example

Example for a generic scoreboard plugin that supports PlaceholderAPI:

```text
&bSeason: &f%aeternum_season%
&bDay: &f%aeternum_day%
&bYear: &f%aeternum_year%
&bRealm: &f%aeternum_realm%
```
This will show something like:
```text
Season: Spring
Day: 12
Year: 3
Realm: Overworld
```
Or, in Spanish (depending on your language setup):
```text
Estación: Primavera
Día: 12
Año: 3
Reino: Mundo principal
```
Hologram Example

For a hologram plugin (e.g. Holographic Displays, DecentHolograms, etc.):
```text
&b&lAeternum Seasons
&7Season: &f%aeternum_season%
&7Day: &f%aeternum_day% &8/ &f28
&7Realm: &f%aeternum_realm%
```

Scoreboard example

For a scoreboard plugin that supports PlaceholderAPI (for example **TAB**):

```yaml
scoreboard:
  enabled: true
  scoreboards:
    aeternum:
      title: "&bAeternum Seasons"
      lines:
        - "&7Day: &f%aeternum_day%"
        - "&7Year: &f%aeternum_year%"
        - "&7Season: &f%aeternum_season%"
        - "&7Realm: &f%aeternum_realm%"
        - "&7World: &f%aeternum_world_name%"
        - "&f%aeternum_event_active%"
```

Place this at your spawn to give players a quick overview of the current season.

Menu / GUI Example

In a menu item description:
```text
&bCurrent Season:
&7%aeternum_season%

&bDay:
&7%aeternum_day% of 28

&bRealm:
&7%aeternum_realm%
```

This works well for server selectors, info menus or /help GUIs.

🧷 Troubleshooting

1. The placeholders show as %aeternum_day% instead of a number

Check that PlaceholderAPI is installed and loaded correctly.

Make sure your scoreboard/hologram/menu plugin supports PlaceholderAPI.

Verify you don’t have typos in the placeholder names.

2. Season names are in the wrong language

Aeternum uses its own language system (lang/*.yml).

Check:

Player locale,

Server default language,

And Aeternum language configuration.

If you edited translations, make sure your YAML is valid (no syntax errors).

3. Realm name doesn’t match your expectations

%aeternum_realm% uses the friendly names defined by Aeternum
(e.g. “Frozen World”, “Infernal World”, “Overworld”), not the raw world folder name.

%aeternum_world_name% shows the technical Minecraft world name if you need that instead.

🔗 Related Pages

* Commands & Permissions

* Seasons & Calendar

* Dimensions (Frost / Heat)

* Seasonal Events
