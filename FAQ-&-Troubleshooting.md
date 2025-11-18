# FAQ & Troubleshooting

This page covers the most common questions and issues when running **Aeternum Seasons**.

If your problem isn’t here, feel free to open an issue on GitHub or contact me via the Spigot resource page.

---

## General

### The plugin doesn’t load / shows errors on startup

1. Make sure you are using a **supported server version** (Paper/Spigot for the version mentioned on the Spigot page).  
2. Check that the file name is something like:  
   `AeternumSeasons-x.y.jar` (not `-sources`, not `.zip`, etc).  
3. Look at the console for errors mentioning:
   - `JavaPlugin` main class not found  
   - Invalid YAML in a config file  
4. If YAML is broken:
   - Rename the config file (e.g. `config_broken.yml`)  
   - Restart the server so a fresh file is generated  
   - Reapply your changes carefully.

---

## HUD & /season

### The season HUD (BossBar) is not visible

Check these steps:

1. Player has permission to use the HUD:
   - `aeternum.season.hud` or `aeternum.season.view` (depending on your setup).  
2. The HUD is actually enabled for the player:
   
       /season hud FIXED
       /season hud VARIABLE

3. Another plugin isn’t hiding BossBars:
   - Check scoreboard/hud/bossbar plugins that may override or clear bars.

If it still doesn’t appear, try:

- `/season reload`  
- Reconnect to the server.

---

## Language & Guide Book

### The Season Guide book appears in the wrong language

1. Check the **player’s Minecraft language** (client settings).  
2. Open `lang.yml`:
   - Confirm that auto-detection is enabled if you want dynamic languages.  
   - Verify the default fallback language.  
3. Make sure the corresponding file exists in `lang/`:
   - Example: `es_MX.yml`, `en_US.yml`, etc.  

If the console shows errors like “Cannot load lang/xx_XX.yml”:

- There is probably a YAML error (bad quotes, wrong indentation).  
- Fix it or temporarily remove that file so the plugin falls back to another language.

### Some mobs or messages stay in English only

If a specific key is missing from a language file:

- The plugin will fall back to the **default language** (usually English).  
- Add the missing key to your language file, copying the structure from `en_US.yml`.

Example original key:

    magic_storm:
      mob_name: "&bStorm-touched Creature"

Translated key:

    magic_storm:
      mob_name: "&bCriatura de la Tormenta"

Then run `/season reload`.

---

## Events

### Events never trigger automatically

Check `events.yml`:

1. Make sure the global events system is enabled.  
2. For each event:
   - `enabled: true`  
   - Reasonable **chance** and **cooldown** values.  
3. Confirm your world is eligible (some events may require overworld / certain seasons).

For testing, use:

- `/asevent list` – to see all available events.  
- `/asevent start <event>` – to start one manually.

If manual start works but automatic doesn’t, your chances/cooldowns are probably too strict.

### Events feel too frequent or too strong

In `events.yml`:

- Increase cooldowns or reduce chances.  
- Shorten the event duration.  
- For heavy events (like Tornado), reduce block destruction, spawn rates or radius.

---

## Portals & Dimensions

### Portals don’t work / nothing happens

1. Check `config.yml` (or the portals section) and verify:

       features:
         portals:
           frost:
             enabled: true
           heat:
             enabled: true

2. Make sure you’re using the **correct frame block**:
   - Frost Realm: Glowstone (by default).  
   - Heat Realm: Nether Wart Block (by default).  

3. Follow the in-game Season Guide instructions:
   - Some portals activate by **throwing an item** (snowball, etc.).  
   - Others may use a right-click action or similar.

If you changed frame/activation items, update your documentation and signs accordingly.

### The portal sends me to the Nether instead of the Frost/Heat world

This usually happens if another plugin or vanilla logic catches the portal first.

- Make sure the frame **matches exactly** what Aeternum expects (shape and blocks).  
- Avoid using vanilla obsidian Nether portals for Aeternum dimensions.  
- If you have portal-management plugins, check their configs so they don’t override Aeternum’s custom portals.

---

## Performance

### My TPS drops when lots of chunks load or during season transitions

Look at:

- `config.yml`  
- `climate.yml`  
- `survival.yml`  
- Any section mentioning **budget** or **tick_period**.

General tricks:

1. Lower per-tick budgets:
   
       ...budget_blocks_per_tick: 50

   (or less on weaker servers).  

2. Increase tick periods:
   
       ...tick_period_ticks: 200

   or higher = less frequent work.  

3. Make heavy events (Tornado, Magic Storm) rarer and shorter.

If you can, profile with `spark` or your timing tool to confirm which part is heavy (snow, events, dimensions, etc.).

---

## Crops & Farming

### Crops don’t grow like vanilla

This is intentional: Aeternum makes farming **season-aware**.

Check `crops.yml`:

- Each crop has a list of **preferred seasons** and growth multipliers.  
- Some seasons may completely disable growth for certain crops, especially in Winter.

If you want easier farming:

- Increase the multipliers.  
- Allow more crops in more seasons.  
- Or disable the harshest penalties for Winter.

---

## PlaceholderAPI

### `%aeternum_*%` placeholders don’t work

1. Make sure **PlaceholderAPI** is installed and up to date.  
2. Check that your scoreboard/hologram/menu plugin actually supports PlaceholderAPI.  
3. Use the correct placeholder names:

   - `%aeternum_day%`  
   - `%aeternum_year%`  
   - `%aeternum_season%`  
   - `%aeternum_realm%`  
   - `%aeternum_world_name%`

If the placeholders show up literally (not replaced), then PlaceholderAPI is not hooked or the plugin you are using doesn’t support it.

---

## Config Files

### I edited a config and now the plugin throws YAML errors

1. Stop the server.  
2. Rename the broken file (for example `config_broken.yml`).  
3. Start the server to let Aeternum generate a **fresh default** file.  
4. Reapply your changes carefully, watching quotes and indentation.

A single wrong quote or misplaced space can break the entire file.

Good editors for YAML:

- VS Code  
- Notepad++  
- IntelliJ / similar IDEs  

---

## About this Project & Support

This plugin was born from a simple idea – and a lot of heart.

Recently, I lost my job, and thanks to that unexpected turn, I was able to dedicate myself full-time to building this during the holidays. It’s been a labor of love, and I hope you enjoy it as much as I’ve enjoyed creating it. If you’d like to support me while I look for work, that would mean the world. I’ll keep updating and improving Aeternum Seasons over time!

**Donation link:**  
https://www.paypal.com/paypalme/KinkinxD
