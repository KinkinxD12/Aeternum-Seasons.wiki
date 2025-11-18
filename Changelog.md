# Changelog

This page summarizes the main changes between public versions of **Aeternum Seasons**.

For full technical details, you can always check the **Updates** tab on Spigot.

---

## 1.6 – Extreme optimization (Most stable version)

Focus: **performance and stability**, especially when many players are loading chunks. :contentReference[oaicite:0]{index=0}  

**Highlights**

- Optimized **BiomeSpoof** (seasonal biome colors):
  - Fewer chunks processed per tick.
  - Smaller and smarter radius around players.
  - Prioritizes nearby chunks and those in front of the player.
- ❄ Snow / ice system made lighter:
  - Melting now scans only the **surface layer**, not full world height.
  - Skips naturally snowy chunks to avoid unnecessary work.
- Autumn leaves and other visuals tuned to keep the same look with less CPU use.

---

## 1.5 – PlaceholderAPI + Portal Toggles

Focus: **integration** and **server control**. :contentReference[oaicite:1]{index=1}  

**Highlights**

- Added optional **PlaceholderAPI integration**:
  - `%aeternum_day%`, `%aeternum_year%`, `%aeternum_season%`, `%aeternum_realm%`, `%aeternum_world_name%`.
- New config options to **enable/disable portals** to Frost / Heat realms from `config.yml`.
- Small internal clean-ups based on early user feedback.

---

## 1.4 – Magic Storm Name Fixes

Focus: **polish** for the Magic Storm event. :contentReference[oaicite:2]{index=2}  

**Highlights**

- Fixed display names of **Magic Storm special mobs**:
  - They now always use the correct text from the language file  
    (e.g. `&bStorm-touched Creature` / `&bCriatura de la Tormenta`).
- Better consistency between **server language** and names shown in event mobs.

---

## 1.3 – Chunk performance patch

Focus: **lighter seasonal visuals** without changing how they look. :contentReference[oaicite:3]{index=3}  

**Highlights**

- Further optimization of **BiomeSpoof**:
  - Reduced chunks processed per tick.
  - Smarter prioritization of visible/nearby chunks.
- ❄ Snow / ice:
  - Melting and placement logic now skip naturally snowy biomes when possible.
  - Less work per tick, smoother transitions at season change.
- Minor tweaks to **autumn leaves** and related world effects to keep TPS stable.

---

## 1.2 – HUD bugfix + 1.21 compatibility

Focus: **stability and compatibility** with newer Minecraft. :contentReference[oaicite:4]{index=4}  

**Highlights**

- Fixed issues where the **season HUD (BossBar)** could disappear or fail to re-appear after reconnecting.
- Confirmed and adjusted compatibility for **Minecraft 1.21+**.
- Internal clean-ups to prepare for later performance work.

---

## 1.1 – Storms & Tornadoes hotfix + Frost World guide

Focus: **weather events and player clarity**. :contentReference[oaicite:5]{index=5}  

**Storms & Tornadoes hotfix**

- Magic Storm:
  - Ensures that while the event is active, overworld worlds stay in **thunderstorm**.
  - If players sleep and clear the weather, the event **forces the storm back**.
  - Restores weather correctly when the event ends.
- Tornado:
  - Stronger but fairer pull forces (you really feel it, but can still escape).
  - **Real shelter**: any entity under a roof or inside a closed structure is protected.
