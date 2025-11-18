# Seasons & Calendar

Aeternum Seasons adds a **full in-game calendar** with four complete seasons:

- **Spring**
- **Summer**
- **Autumn**
- **Winter**

Each season lasts **28 Minecraft days**, so a full Aeternum year is **112 days**.

The calendar controls **weather, visuals, crops, wildlife and events**, making the world feel like it’s moving through a real yearly cycle.

---

## 🧭 How the Calendar Works

Internally, Aeternum tracks:

- **Current day** in the season (1–28)  
- **Current season** (Spring, Summer, Autumn, Winter)  
- **Current year** (Year 1, Year 2, etc.)

As the server runs:

- Minecraft days pass normally  
- Aeternum updates its **calendar state** when a new day begins  
- Visual systems (weather, colors, snow, etc.) react to the **current season**

You can always check the current calendar with:

    /season
    /season info

These show things like:

- Current **season**  
- Current **day**  
- Current **year**  
- Total days passed (depending on version)

For command details, see:  
👉 [Commands & Permissions](./Commands-&-Permissions)

---

## 📅 Season Length & Year Structure

By default:

- **4 seasons**: Spring → Summer → Autumn → Winter  
- **28 days per season**  
- **112 days** per full year  

This keeps the cycle:

- **Long enough** to matter for survival/progression  
- But **short enough** that players can see multiple years on a long-term world

If you change season lengths in the config in future versions, make sure to update this wiki page so it matches your `config.yml`.

---

## 🌦 What Changes With the Season?

The calendar isn’t just cosmetic; it drives other systems.

### Weather & Sky

Different seasons favour **rain, snow, fog or clear skies**:

- Winter tends to be colder with more **snow and frost**  
- Summer is hotter with more **storms and lightning** (depending on your config)

### Crops & Farming

Each season has **preferred crops** (by default):

- **Spring:** wheat, carrots, potatoes, pumpkins  
- **Summer:** melons, sugarcane, cactus  
- **Autumn:** mushrooms, sweet berries  
- **Winter:** harsh for outdoor farming, most crops slow or stop

More details:  
👉 [Crops & Farming](./Crops-&-Farming)

### Wildlife Migration

Animals change with the season (conceptually):

- **Spring:** bees, sheep  
- **Summer:** turtles, fish  
- **Autumn:** foxes  
- **Winter:** wolves, skeleton horses  

More details:  
👉 [Wildlife Migration](./Wildlife-Migration)

### Seasonal Events

Some events are more common or only possible in certain seasons, for example:

- Blood Moon  
- Heat Wave  
- Cold Snap  
- Tornadoes  
- Magical Storms  
- Festivals  
- Fishing Festival  
- Miner’s Blessing  
- Restorative Sleep  

More details:  
👉 [Seasonal Events](./Seasonal-Events)

---

## 🎛 Calendar HUD (BossBar)

Aeternum can show the calendar as a **BossBar HUD** at the top of the screen.

Use:

    /season hud FIXED
    /season hud VARIABLE
    /season hud OFF

**Modes:**

- **FIXED**  
  Static bar, always visible while enabled.  
  Good for players who want permanent calendar info.

- **VARIABLE**  
  The bar appears or updates based on interaction / changes  
  (exact behaviour depends on version/config).

- **OFF**  
  Disables the HUD for that player.

Permissions and more details:  
👉 [Commands & Permissions](./Commands-&-Permissions)

---

## 🧾 Admin Control Over the Calendar

Admins can manually control the calendar. Common commands:

    /season               # Shows current season/day/year
    /season info          # Detailed info
    /season day <n>       # Set the current day of the season to <n>
    /season skipday [n]   # Skip one or more days (default 1)
    /season set <season>  # Force the current season (spring, summer, autumn, winter)
    /season reload        # Reload Aeternum config and language files

**Typical use cases:**

- Fast-forward to Winter to test snow and frost  
- Set a specific day for events, festivals or server story arcs  
- Reload config after editing `config.yml` or `lang/*.yml`

---

## 🎮 Design Goals

The calendar system is meant to:

- Make the world feel like it has a **real yearly rhythm**  
- Tie together:
  - Weather  
  - Crops  
  - Animals  
  - Events  
  - Dimensions (Frost / Heat, if enabled)  
- Stay **vanilla-friendly**: it should feel like an extension of Minecraft, not a completely different game

If you want a lighter experience, you can keep the calendar enabled but:

- Soften crop penalties  
- Use fewer events  
- Or disable dimensions and keep things mostly overworld-based

---

## 🔗 Related Pages

- [Seasonal Events](./Seasonal-Events)  
- [Crops & Farming](./Crops-&-Farming)  
- [Wildlife Migration](./Wildlife-Migration)  
- [Dimensions (Frost / Heat)](./Dimensions)  
- [Performance & Best Practices](./Performance-&-Best-Practices)
