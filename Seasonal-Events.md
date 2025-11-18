# Seasonal Events

Seasonal events are temporary world modifiers that make each season feel unique and dangerous (or rewarding).

They:

- Trigger automatically based on **season, time and random chance** (all configurable).
- Only run **one at a time** per world.
- Show messages / HUD so players know what’s happening.
- Can be started or stopped manually with admin commands.

---

## 🔧 Event Basics

### Automatic events

By default, events:

- Have a **season requirement** (e.g., Heat Wave prefers Summer, Cold Snap prefers Winter).
- Have a **random chance** to trigger during the valid season window.
- Last a **fixed duration** (in minutes or Minecraft days, depending on the event).
- Modify **mobs, weather, environment or player stats**.

All of this is configurable in `config.yml` under the `events` section (enable/disable, chances, durations, etc.).

### Admin commands

Use `/asevent` commands to control events manually: :contentReference[oaicite:0]{index=0}  

- `/asevent info` – Shows info about the current event (name, season, duration, status).
- `/asevent list` – Lists all available events (blood_moon, festival, magic_storm, etc.).
- `/asevent start <event>` – Starts a specific event manually.
- `/asevent stop` – Stops the active event and clears its effects.

This is useful for **testing**, **special server events**, or disabling a broken configuration.

---

## ☄️ Event List

### Blood Moon

A dangerous night event that pushes combat and survival. :contentReference[oaicite:1]{index=1}  

**Effects (default behaviour):**

- **You can’t sleep** during a Blood Moon night.
- Hostile mobs are **stronger** (more damage and/or extra health).
- Typically **more mobs** around players, making the night riskier.

**Tips:**

- Announce it in chat with your own messages (via config).
- Good for **RPG servers**: combine with better mob drops or economy plugins.
- If nights are too brutal for your players, lower the chance or disable the event.

---

### Heat Wave

A scorching daytime event focused on **heat and armor**. :contentReference[oaicite:2]{index=2}  

**Effects (conceptual behaviour):**

- The sun becomes more dangerous; players are encouraged to **wear armor**.
- Being exposed outdoors can apply **debuffs or damage over time** if you’re not protected.
- Water, shade or underground areas are usually safer.

**Tips:**

- Works well in **Summer** or hot biomes.
- Pushes players to build **proper bases** instead of living always in the open.
- You can tune severity so it’s just a “warning” or a real threat.

---

### Cold Snap

A brutal **winter**-themed event about freezing and survival. :contentReference[oaicite:3]{index=3}  

**Effects (conceptual behaviour):**

- The world feels colder: more **snow, ice** and harsh conditions.
- Players without protection can get **slowness / freezing effects**.
- Staying near **light sources or indoors** usually helps mitigate the cold.

**Tips:**

- Great to make **Winter** feel dangerous and unique.
- Encourage players to craft **warm gear** and build enclosed bases.
- If players hate constant debuffs, shorten duration or make it rarer.

---

### Tornadoes

A high-impact weather event with roaming destructive storms. :contentReference[oaicite:4]{index=4}  

**Effects:**

- Spawns one or more **tornadoes** that move across the landscape.
- They can **damage terrain and structures**, depending on configuration.
- The system is designed as a **“Smart Tornado System”**:
  - Tornadoes move freely.
  - Players **fully protected indoors** take little or no damage.
  - Duration is configurable (roughly **5–10 real minutes** by default).

**Tips:**

- Consider lowering block damage on **build-heavy servers**.
- Make it a rare “server-wide event” to keep it special.
- For performance, avoid stacking many tornadoes at once in the config.

---

### Magical Storm

A mystical storm focused on **special mobs and enchanted loot**. :contentReference[oaicite:5]{index=5}  

**Effects (default concept):**

- The sky and weather turn more intense (thunder / stormy atmosphere).
- Special **“storm-touched” mobs** spawn with custom names and effects.
- These mobs have a higher chance to drop **enchanted or rare items**.

**Tips:**

- Amazing for **mid/late-game** gear progression.
- You can adjust:
  - Spawn rates of storm mobs.
  - Loot tables (in the Aeternum configs / related loot config).
- If too many mobs appear, reduce the event’s spawn budget or frequency.

---

### Seasonal Festivals

Villages come alive with **festive markets and special trades**. :contentReference[oaicite:6]{index=6}  

**Effects:**

- A **Festival** is usually tied to a village and activates when a player enters it.
- Villagers receive **temporary professions and trades** related to the festival.
- You can get **unique offers** not available during normal gameplay.

**Tips:**

- Ideal for **Roleplay** and **community events**.
- Combine with external shop systems or currency plugins.
- If you have many players, consider limiting **how often festivals trigger** to avoid continuous villager reshuffles.

---

### Fishing Festival

An event focusing on **fishing rewards and bonuses**. :contentReference[oaicite:7]{index=7}  

**Effects (typical behaviour):**

- Players get **better loot** from fishing during the event.
- Chance of **rare items, enchanted books, or extra experience** is increased.
- Pairs well with **rivers, lakes and ports** on your map.

**Tips:**

- Perfect for **peaceful servers** or to break combat monotony.
- Announce it clearly so players bring their fishing rods.
- You can use it as a “mini-event” on your server schedule.

---

### Miner’s Blessing

A mining-focused event with **buffed underground rewards**. :contentReference[oaicite:8]{index=8}  

**Effects (typical behaviour):**

- Players get bonuses while mining:
  - Higher chance of finding **ores** or special drops.
  - Possible **haste / luck**-style effects (depending on configuration).
- Encourages players to go caving or strip-mining during the event window.

**Tips:**

- Good to rotate with the **Fishing Festival** so both builders and miners are happy.
- Makes early- and mid-game progression feel more dynamic.
- If it feels too “OP”, reduce event duration or bonus multipliers.

---

### Restorative Sleep

A calmer, supportive event around **sleep and recovery**. :contentReference[oaicite:9]{index=9}  

**Effects:**

- Players who sleep properly during the event get:
  - **Extra temporary health** (absorptions hearts).
  - Possible regen or minor buffs for a short time after waking up.
- Encourages players to maintain a **safe base and bed**.

**Tips:**

- Nice for **casual servers** or between harder events like Blood Moon.
- Works as a “soft reward” for players who survive the dangerous nights.

---

## ⚙️ Balancing & Performance Tips

- Start with the **default config** and see how your players react.
- Use `/asevent start <event>` on a **test server** to understand each event.
- For large servers:
  - Lower the **frequency** of heavy events (Tornadoes, Magical Storm).
  - Limit **mob spawn budgets** and block updates.
- You can disable any individual event in `config.yml` if it doesn’t fit your server’s style.

---

For detailed technical values (exact durations, chances, and config keys), see:

- `config.yml` → `events` section.
- The **Changelog** for each version (some events get new options over time).
