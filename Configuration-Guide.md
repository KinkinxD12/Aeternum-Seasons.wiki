# Configuration Guide

Aeternum Seasons splits its configuration into **several small YAML files**.  
This keeps things organized and easier to maintain.

All files live in the main plugin folder:

- `plugins/AeternumSeasons/`

Typical layout:

- `calendar.yml`
- `climate.yml`
- `config.yml`
- `crops.yml`
- `events.yml`
- `hud.yml`
- `lang.yml`
- `survival.yml`
- `data/` (internal data)
- `lang/` (translations)

This page gives a high-level overview of what each file controls.

---

## 📅 calendar.yml

Controls the **Aeternum calendar channels** and time progression logic across different dimensions:

### 🌍 Multi-Channel System
* **Independent Calendars:** You can now define separate calendar channels (e.g., **OVERWORLD** and **NETHER**) with their own specific rules and linked worlds.
* **World Linking:** Specific worlds can be assigned to a channel, allowing dimensions like the Nether to have a completely different time flow than the main world.

### 🔄 Operation Modes
* **SEASONS Mode:** Cycles through the four standard seasons based on a fixed number of days.
* **MONTHS Mode:** Enables a detailed month-based system where each month can have its own name, duration, and associated season.

### 🗓️ Advanced Calendar Features
* **Custom Season Lengths:** You can set a global duration for all seasons or define specific lengths for each one (e.g., making Winter longer than Summer).
* **Dynamic Day/Night Cycles:** Each month or channel can have its own unique duration for daylight and night minutes, allowing for shorter days in winter and longer days in summer.
* **Time Progression Logic:** * **Follow Overworld:** Channels can be set to sync with the Overworld time or run independently.
    * **Catch-up Mechanism:** The system can "catch up" missed days (up to a configurable limit) if the server was offline.
    * **Sleep Advancement:** Option to advance the calendar when players sleep.

### 🌑 Dimension-Specific Examples
* **Overworld:** Typically uses a 12-month Gregorian-style calendar with varying day/night ratios.
* **Nether:** Can utilize unique "Nether Months" (like Ember, Ash, Slag, and Sulfur) with custom seasonal ties and much harsher time conditions.

---

## 🌤 climate.yml

Handles **climate and weather behaviour** per season:

- How often it **rains, storms or snows** in each season.
- Extra chances of:
  - Thunderstorms  
  - Foggy / clear days  
- Optional tweaks to **sky/biome feeling** (depending on version).

Use this file if you want, for example:

- Very rainy Springs,  
- Dry Summers,  
- Snowy Winters,  
- Or a generally calmer climate for casual servers.

---

## ⚙️ config.yml (Main Config)

Main **global configuration** file.

Typical things you’ll find here:

- Feature toggles:
  - Enable / disable specific systems.
  - Global behaviour flags.
- Performance settings:
  - Tick periods and “budget per tick” for world changes.
- Dimension / portal settings (if not separated):
  - Enable/disable **Frost / Heat** portals.
  - World names or generator options.

When in doubt, start reading this file first.  
It’s the “central hub” that links everything else.

---

## 🌱 crops.yml

Controls **Crops & Farming**.

Here you’ll usually find:

- Per-crop **season rules**:
  - Which seasons they like.
  - Growth multipliers or penalties.
- Global farming options:
  - Whether some crops can grow in Winter.
  - Extra rules for **greenhouses / protected farms** (if your version supports it).
- Any break / wither chances for extreme weather events that affect plants.

If you want to change how farming behaves, this is the file to edit.  
Related wiki page: 👉 `Crops & Farming`

---

## ☄️ events.yml

Controls **Seasonal Events**.

Typical content:

- Enable / disable each event:
  - Blood Moon, Heat Wave, Cold Snap, Tornado, Magical Storm, Festivals, etc.
- Chances and cooldowns:
  - How often each event can start.
  - Minimum / maximum gaps between events.
- Durations:
  - How long an event lasts in minutes or Minecraft days.
- Extra parameters:
  - Mob multipliers, loot bonuses, block effects, etc.

Use this to:

- Make events **rarer or more common**.  
- Disable any event that doesn’t fit your server.  
- Shorten or lengthen event durations.

Wiki: 👉 `Seasonal Events` and 👉 `Performance & Best Practices`

---

## 🎛 hud.yml

Controls the **HUD / BossBar** that shows the current season and day.

Typical settings:

- Default HUD mode:
  - FIXED, VARIABLE or OFF for new players.
- Colours and style of the BossBar.
- Text format (what is shown in the bar).

If players complain that the bar is too big, too frequent, or want different colours, tweak this file.  
Commands related: `/season hud ...`

---

## 🌐 lang.yml

Defines **language behaviour** and default locale:

- Which language file to use as **default** (e.g. `en_US`, `es_MX`, etc.).
- Whether the plugin tries to **auto-detect** the player’s locale.
- Fallback rules if the player language doesn’t exist.

Actual translations live in the `lang/` folder (see below).  
Use this file to set the **global language strategy** of your server.

---

## 🩸 survival.yml

Controls the **survival and difficulty tuning** related to the Aeternum environment. This file defines how weather, temperature, and seasons directly affect the player.

### 🌡️ Temperature System
* **Check Period:** The system validates the player's temperature every 20 ticks (1 second).
* **Stable Range:** The "safe" body temperature is between **10°C and 32°C**. Outside of this range, negative survival effects begin to apply.
* **Seasonal Offsets:** Seasons apply global temperature modifiers: from the heat of **Summer (+8°C)** to the extreme cold of **Winter (-14°C)**.

### 🌍 Climate Zones & Biomes
The world is divided into zones with distinct base temperatures and biome requirements:
* **Normal (21°C):** Standard biomes with a temperate climate.
* **Hot (36°C):** Deserts, Badlands, and Savannas. Requires heat protection.
* **Snowy (-8°C):** Snowy Plains, Taigas, and Groves. Requires at least 3 armor pieces to mitigate damage.
* **Frozen (-18°C):** Frozen Oceans and Peaks. Requires full armor (4 pieces) to survive.

### 🏠 Shelter & Heat Sources
* **Roof Detection:** The system scans up to 8 blocks above the player to detect shelter.
* **Heat Sources:** Campfires, torches, furnaces, and lava emit heat within a 6-block radius.
* **Portable Heat:** Holding items like torches or lanterns in your hand helps maintain warmth in cold climates.

### 🏜️ Extreme Heat Mechanics (Desert)
If a player overheats, the following effects are triggered:
* **Visual Effects:** Hallucinations occur after 2 minutes of exposure, and sandstorms cause blindness.
* **Debuffs:** Players suffer from Slowness, Hunger, and Nausea.
* **Damage:** After 5 minutes of exposure, the player takes 1.0 damage every 2 seconds.
* **Relief:** Drinking water, being splashed, or entering water provides between 2 to 3 minutes of relief.
* **Equipment:** Leather helmets are disallowed in hot zones; chainmail is recommended for better ventilation.

### ❄️ Extreme Cold Mechanics
Cold environments impact mobility and health if the player is unprepared:
* **Shelter:** Staying under a roof stabilizes the temperature to a safer 12°C.
* **Status Effects:** Players suffer from Slowness and an increased freezing rate (freeze ticks).
* **Damage:** In frozen zones, players take 1.0 damage every 2 seconds if they are not wearing full armor.

---

Use this to make Aeternum:

- Very **hardcore** (strong penalties), or  
- More **casual** (softer or disabled penalties).

---

## 📂 data/ folder

Internal **data storage** used by the plugin.

Examples (conceptual):

- Saved calendar state for each world.  
- Event cooldowns and persistent flags.  
- Any cached information Aeternum needs.

You normally **should not edit** anything in `data/` manually,  
unless the plugin author gives specific instructions.

---

## 🌎 lang/ folder

Contains all **translation files**:

- Example: `en_US.yml`, `es_MX.yml`, `es_ES.yml`, `fr_FR.yml`, etc.
- Each file stores:
  - Text for the **Season Guide book**.
  - Messages, titles, warnings.
  - Names of seasons, realms, events, etc.

Server owners can:

- Edit existing languages to customize wording.  
- Add new language files for more locales.

Be careful with YAML formatting: a single invalid line can break the file.  
Always check your console if something doesn’t load.

---

## 🧪 Safe Editing Workflow

Recommended workflow when changing configs:

1. **Stop the server** (or use `/season reload` for supported changes).  
2. Edit the desired `.yml` file with a proper text editor (VS Code, Notepad++, etc.).  
3. Make sure indentation and quotes are correct.  
4. Start the server again (or run `/season reload`).  
5. Check the console for any **YAML errors** or warnings.  
6. Test in-game:
   - Calendar with `/season`  
   - Events with `/asevent start ...`  
   - HUD with `/season hud ...`  

---

## 🔗 Related Wiki Pages

- [Seasons & Calendar](./Seasons-&-Calendar)  
- [Seasonal Events](./Seasonal-Events)  
- [Crops & Farming](./Crops-&-Farming)  
- [Wildlife Migration](./Wildlife-Migration)  
- [Dimensions (Frost / Heat)](./Dimensions)  
- [Placeholders (PlaceholderAPI)](./Placeholders)  
- [Performance & Best Practices](./Performance-&-Best-Practices)
