# Commands & Permissions

Aeternum Seasons provides a small set of admin and utility commands:

- **`/season`** – calendar & HUD control. :contentReference[oaicite:0]{index=0}  
- **`/seasonguide`** – gives the in-game guide book. :contentReference[oaicite:1]{index=1}  
- **`/asevent`** – controls seasonal events. :contentReference[oaicite:2]{index=2}  

All commands and permission nodes are fully configurable in `plugin.yml` / permissions plugin as usual.

---

## 📆 /season

Base command for viewing and controlling the Aeternum calendar. :contentReference[oaicite:3]{index=3}  

### Subcommands

| Command | Description |
|--------|-------------|
| `/season` | Main Command. |
| `/season info` | Displays detailed season info (day, year, total days, etc.). |
| `/season day <n>` | Sets the current day of the season to `<n>`. |
| `/season skipday [n]` | Skips one or more days (default is 1). |
| `/season set <spring-summer-autumn-winter>` | Forces the current season. |
| `/season hud <FIXED-VARIABLE>` | Controls the calendar HUD (BossBar)Fixed - The BossBar remains fixed at all times VARIABLE - The BossBar only appears for morning, afternoon, and evening   |
| `/season reload` | Reloads the plugin configuration and language files. |

### Permissions (suggested)

/> Ajusta los nodos al gusto en tu perms plugin, estos son ejemplos comunes.

| Permission | Default | Allows |
|-----------|---------|--------|
| `aeternum.season.view` | `true` | Use `/season` and `/season info`. |
| `aeternum.season.hud` | `true` or `op` | Use `/season hud ...` to toggle HUD. |
| `aeternum.season.admin` | `op` | Use `/season day`, `skipday`, `set`, `reload`. |

A common setup:

- **Players:** `aeternum.season.view`, `aeternum.season.hud`  
- **Staff/Admins:** `aeternum.season.admin` (and everything else via wildcard).

---

## 📖 /seasonguide

Gives the player the **Season Guide** book, auto-translated to their language (if a translation is available). :contentReference[oaicite:4]{index=4}  

| Command | Description |
|--------|-------------|
| `/seasonguide` | Gives the Season Guide book. |
| `/season guide` | (Alternative alias on some versions/configs). |

### Permissions

| Permission | Default | Allows |
|-----------|---------|--------|
| `aeternum.guide` | `true` or `op` | Use `/seasonguide` / `/season guide`. |

Recommended:

- Give `aeternum.guide` to **all players** so they can recover their guide if they lose it.

---

## 🌩️ /asevent

Admin tool to control **Seasonal Events** (Blood Moon, Tornadoes, Festivals, etc.). :contentReference[oaicite:5]{index=5}  

### Subcommands

| Command | Description |
|--------|-------------|
| `/asevent info` | Shows info about the current seasonal event (name, season, duration, status). |
| `/asevent list` | Lists all available events (blood_moon, festival, magic_storm, etc.). |
| `/asevent start <event>` | Starts a specific event manually. |
| `/asevent stop` | Stops the active event and clears its effects. |

### Permissions

| Permission | Default | Allows |
|-----------|---------|--------|
| `aeternum.event.info` | `op` | Use `/asevent info`. |
| `aeternum.event.list` | `op` | Use `/asevent list`. |
| `aeternum.event.start` | `op` | Use `/asevent start <event>`. |
| `aeternum.event.stop` | `op` | Use `/asevent stop`. |
| `aeternum.event.admin` | `op` | Shortcut node for all `/asevent` commands. |

Most servers just give `aeternum.event.admin` to moderators/admins.

---

## 🧩 Suggested Permission Setup

**Default players:**

- `aeternum.season.view` – see current season/day/year.  
- `aeternum.season.hud` – toggle their own HUD.  
- `aeternum.guide` – get the Season Guide again if they lose it.

**Staff / Moderators:**

- `aeternum.season.admin` – manage calendar, reload config.  
- `aeternum.event.admin` – control events for testing or special occasions.

---

## 🧪 Testing Commands

On a test server or local instance:

1. Use `/season set winter` + `/season day 28` to jump to the end of Winter.
2. Run `/asevent start blood_moon` to see combat changes.
3. Run `/asevent start magic_storm` to test special mobs.
4. After testing, `/asevent stop` and `/season reload` if you edited the config.

This helps you balance **events + seasons** for your community before going live.
