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

Controls the **Aeternum calendar**:

- Length of **seasons** (days per season).
- Order of seasons (Spring → Summer → Autumn → Winter).
- Starting **day/year** for a new world (if configurable in your version).
- Any advanced calendar options.

If you change season lengths here, remember to update the wiki page:  
👉 `Seasons & Calendar`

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

Controls **survival / difficulty tuning** related to Aeternum:

- Extra damage or effects from:
  - Cold, heat or weather.
  - Certain events (e.g. debuffs during storms).
- Health, regen or protection modifiers tied to seasons.
- Any settings that affect how “hard” the survival experience feels.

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
