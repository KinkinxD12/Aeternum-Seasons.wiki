# Performance & Best Practices

Aeternum Seasons is designed to be **lightweight and spread over time** so it doesn’t tank your TPS even on survival servers with multiple players. 

A lot of its work (seasons, weather, world painting, events) is:

- Broken into **small batches**,
- Processed with **per-tick budgets**,
- And heavily configurable so you can tune it for your own hardware.

This page explains how to keep it smooth.

---

## 🧠 General Philosophy

Key design goals:

- **No big spikes** – avoid huge single-tick tasks (world changes are spread over many ticks).
- **Configurable budgets** – many systems accept “blocks per tick” or similar limits.
- **Graceful degradation** – on weaker hardware you can reduce visual features before disabling seasons.

If your server is generally healthy but lags **only when seasons or events do something big**, you usually just need to:

1. Lower some **per-tick budgets**, or  
2. Disable a few **heavy features** you don’t need.

---

## ⚙️ Important Systems to Watch

### 1. World Painting & Biome Effects

Things like:

- Seasonal **snow layering**,
- **Leaf recoloring** in Autumn,
- Frost / heat environmental effects,
- Small terrain tweaks in events (storms, tornadoes, etc.),

are all handled in **chunk+block batches**.

In `config.yml`, you will typically find options like:

- `..._tick_period_ticks` – how often a system runs (bigger = less frequent).
- `..._budget_blocks_per_tick` – how many blocks/chunks it may touch per tick.

> **Rule of thumb:**  
> If players feel *micro-freezes* while exploring or when season changes,  
> **lower these budgets** instead of disabling the whole feature.

---

### 2. Snow & Melt Systems

Winter and post-winter melt are visually nice but can touch many blocks over time:

- Snow placement / layering,
- Snow melting back to grass,
- Ice generation/melt near water.

Typical config knobs:

- `melt.enabled` (or similar) – turn melt on/off.
- `melt.tick_period_ticks` – how often melt logic runs.
- `melt.budget_blocks_per_tick` – how many blocks it can process per tick.

**Recommendations:**

- For **small servers** (≤ 10 players):
  - Keep melt on.
  - Use moderate budgets (e.g. 50–100 blocks/tick).
- For **large servers** (20–50+ players):
  - Increase `tick_period_ticks` (less frequent).
  - Reduce `budget_blocks_per_tick` if you see spikes.
  - If still too heavy, disable optional visuals (autumn recolor, extra frosting, etc.).

---

### 3. Events & Weather

Some events are mostly **logical** (buffs/debuffs, mob tweaks).  
Others are **world-heavy**:

- Tornadoes (block changes, entity checks),
- Magic Storm (extra mobs, lightning or effects),
- Extreme snow/heat effects in dimensions. 

Best practices:

- Don’t stack many heavy events at once.
- For weaker servers:
  - Make Tornadoes **rarer** and **shorter**.
  - Reduce any “block destruction” settings.
- For big servers:
  - Run them, but tune duration so players don’t live under constant heavy weather.

---

### 4. Dimensions (Frost / Heat)

Custom worlds are **normal Bukkit worlds**, but each extra world adds overhead. 

**Tips:**

1. **Pre-generate** Frost/Heat worlds with a world pre-generator.
2. Avoid sending your whole playerbase there at once.
3. If your hardware is weak:
   - You can disable one of the realms (or both) in `features.portals`.
   - Or keep dimensions but make access “special event only”.

---

## 🧪 Using Tools like spark

To see what’s going on, use a profiler like `spark` (or your timing tool of choice):

1. Run your server with the usual player count.
2. Trigger:
   - A season change (or skip days with `/season skipday`),
   - Some events (`/asevent start ...`),
   - Travel to Frost/Heat worlds.
3. Open the spark report and check:
   - Which Aeternum classes / tasks show up with high CPU on the **main thread**.
   - Whether spikes correlate with:
     - Snow/leaf updates,
     - Tornadoes,
     - Dimension chunk generation,
     - Or something else.

Then:

- Reduce budgets for the relevant system,
- Or temporarily disable that feature to confirm it’s the source.

---

## 🔧 Recommended Starting Configs

### Small / Private Server (up to ~10 players)

Goal: Nice visuals, less worry about micro-optimizing.

- Keep **most features enabled**.
- Use **default budgets** or slightly lower them.
- Pre-generate at least the **Overworld** and major play areas of Frost/Heat worlds.
- Only disable heavy stuff (Tornado block destruction, etc.) if you see problems.

### Medium / Community Server (~10–30 players)

Goal: Good balance between immersion and stability.

- Keep seasons, crops, migrations, and key events.
- Tune:
  - World painting budgets,
  - Snow/melt budgets.
- Make heavy events:
  - **Less frequent**,
  - **Shorter** (5–8 min instead of very long).
- Pre-generate Frost/Heat up to the expected play radius.

### Large / Network Server (30+ players)

Goal: Stability and TPS first, then eye candy.

- Disable non-essential visuals:
  - Very aggressive snow layering,
  - Very detailed terrain destruction.
- Make big events:
  - Quite rare,
  - Carefully tuned.
- Limit dimensions via rank / progression or pure lore.
- Consider making Aeternum focus on:
  - Season calendar,
  - Weather,
  - Light events,
  - PlaceholderAPI integration,
  more than huge terrain changes.

---

## 🛟 When Things Go Wrong

If players report:

- **TPS drops** mainly when seasons change:
  - Lower all world painting budgets.
  - Increase tick periods for snow/melt.
- **Lag spikes** when storms/tornadoes run:
  - Disable or heavily nerf Tornado block destruction.
  - Reduce extra lightning / mob spawns in storms.
- **Dimension-related lag**:
  - Pre-generate those worlds.
  - Temporarily close the portals and see if TPS returns to normal.

---

## ✅ Summary Checklist

Before going live on a new server:

- [ ] Test a **full day-night cycle** in each season.
- [ ] Trigger each **event** at least once with `/asevent start <event>`.
- [ ] Visit **Frost & Heat** dimensions and walk around generated terrain.
- [ ] Check a **spark** (or timings) report under load.
- [ ] Adjust:
  - Per-tick budgets,
  - Event frequency/duration,
  - And dimension access rules.

If you do that once at the start, Aeternum Seasons should stay **smooth and predictable** for your players.

---

## 🔗 Related Pages

- [Seasons & Calendar](./Seasons-&-Calendar)
- [Seasonal Events](./Seasonal-Events)
- [Crops & Farming](./Crops-&-Farming)
- [Dimensions (Frost / Heat)](./Dimensions)
