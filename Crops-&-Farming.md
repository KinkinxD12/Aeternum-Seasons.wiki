# Crops & Farming

Aeternum Seasons makes farming **season-aware**:  
each season has its own ideal crops and conditions. Planting smartly can make your farms much more efficient. :contentReference[oaicite:0]{index=0}  

---

## 🌱 Seasonal Crop Overview

By default, every season has “featured” crops that grow more naturally:

- **Spring**
  - Wheat
  - Carrots
  - Potatoes
  - Pumpkins :contentReference[oaicite:1]{index=1}  

- **Summer**
  - Melons
  - Sugarcane
  - Cactus :contentReference[oaicite:2]{index=2}  

- **Autumn**
  - Mushrooms
  - Sweet berries :contentReference[oaicite:3]{index=3}  

- **Winter**
  - Frozen soil
  - Very limited or no growth outdoors (survival and stockpiling matter more) :contentReference[oaicite:4]{index=4}  

> **Note:** Exact behaviour (tick chances, penalties, extra rules) is controlled in the config.  
> The defaults aim for “vanilla-friendly but meaningful” changes.

---

## 🌦️ How Seasonal Growth Works (Concept)

The core idea:

- Every crop has an internal **“preferred season” set**.
- When the world is in a good season for that crop:
  - Growth behaves **close to or slightly better than vanilla**.
- When the world is in a bad or neutral season:
  - Growth can be **slower, weaker, or completely disabled**, depending on the config.
- In **Winter**, most open-field farming is intentionally harsh, forcing players to rely on:
  - Storaged food,
  - Livestock,
  - Or special protected setups (greenhouses, underground farms, etc.).

This makes long-term survival feel more like a **yearly farming cycle** instead of infinite, seasonless food.

---

## 🧪 Configuration Basics

All farming logic lives in `config.yml`, in the farming / crops section (exact key names may change per version, always check your generated file). :contentReference[oaicite:5]{index=5}  

Typical options include (naming may vary slightly):

- **Per-crop seasonal rules**
  - Which seasons the crop prefers.
  - How strong the growth bonus/penalty is.
- **Global growth multipliers**
  - Overall boost or nerf to farming for a given season.
- **Random break / wither chances**
  - For extreme weather events (e.g. Magic Storm, Heat Wave, Cold Snap) that can affect plants around players.
- **Performance budgets**
  - Limits on how many crop checks or updates are processed per tick.

> **Recommendation:**  
> Start with default values for a full in-game year.  
> Then tweak multipliers and penalties based on your players’ feedback.

---

## 🧱 Greenhouses & Protected Farms (If Enabled)

Depending on your version/config, you may enable rules that treat some areas as **“protected farms”**, for example:

- Crops under **solid roofs**.
- Crops inside a defined **radius of glass blocks**.
- Crops in specific **biomes** or **dimensions**.

Protected farms can:

- Ignore some seasonal penalties,
- Avoid being destroyed by extreme events,
- Or simply receive a milder version of the debuffs.

> This is optional but highly recommended for servers that want  
> **hard winters** without completely killing farming.

---

## ❄️ Winter Farming Strategy

Winter is designed to feel like a real survival challenge:

- Outdoor soil may **freeze** and crops stop growing.
- Some plants can even **wither or break** if exposed during harsh events.
- Players are encouraged to:
  - Prepare **food stockpiles** during Spring, Summer and Autumn.
  - Build **greenhouses** or underground farms.
  - Rely more on **animals** for food (cows, pigs, chickens, etc.).

If your players find Winter too punishing:

- Reduce or disable destructive behaviour (crop breaking).
- Allow certain “winter crops” in the config.
- Make greenhouses easier to build / detect.

---

## ⚖️ Balancing Tips for Server Owners

To keep farming fun, not frustrating:

1. **Keep at least one “safe crop” per season**  
   So players are never completely soft-locked on food.

2. **Make Winter hard but survivable**  
   - Harsh outdoor debuffs are fine,  
   - But don’t disable *every* possible food source.

3. **Advertise the rules clearly**  
   - Use the in-game Season Guide.
   - Add a short explanation to your spawn / server tutorial.
   - Consider signs or NPCs in your main town.

4. **Use events to spice it up**  
   - Heat Wave can hurt crops if badly configured.  
   - Magic Storm can break plants or transform them.  
   - Miner’s Blessing or Fishing Festival give alternative income  
     when farming is weaker.

5. **Test with several day lengths**  
   If your server uses plugins that change day duration,  
   check that seasonal lengths still feel good for farming.

---

## 🧾 Example Scenarios

- **Casual / Semi-RP server**
  - Spring/Summer: normal or slightly buffed growth.
  - Autumn: a bit slower, but still usable.
  - Winter: big penalties, but greenhouses work fine.

- **Hardcore survival server**
  - Very strong seasonal penalties.
  - Winter outdoor crops are almost impossible.
  - Greenhouses or underground farms are required.

- **Builder-friendly server**
  - Keep growth close to vanilla.
  - Only small bonuses/penalties per season.
  - Farming changes are mostly “flavour”, not hard limits.

---

For exact, version-specific keys and default values, always refer to:

- The latest `config.yml` generated by your plugin.
- The **Changelog** section of this wiki / the Spigot “Updates” tab.
