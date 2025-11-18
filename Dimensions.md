# Dimensions: Frost & Heat Realms

Aeternum Seasons can add **two extra adventure dimensions** on top of the Overworld:

- **Frost Realm** – a frozen, low-visibility, winter-focused world.  
- **Heat / Infernal Realm** – a scorching, hostile, lava-heavy world.

They are designed as **RPG-style extensions** of the seasonal system:  
harder environments, special mobs and stronger incentives to prepare before travelling.

> **Note:**  
> Depending on your server jar and plugin build, custom dimensions may be available
> only on **Paper** builds. The Spigot-friendly build may ship **without** extra worlds.
> Always check your jar name and the `features.portals` section in `config.yml`.

---

## 🌐 World Names & Basics

By default, the plugin creates separate worlds for each realm (exact names can vary per build, e.g. `aeternum_frost`, `aeternum_heat`):

- They are **normal Bukkit worlds**, managed by the plugin.
- Chunk generation is handled by **custom generators** tuned for each realm.
- The seasonal calendar still exists, but each realm is **thematically locked**:
  - Frost Realm feels like **eternal winter**.
  - Heat Realm feels like **eternal heat / late summer / hellscape**.

Worlds are created automatically once a player first enters the dimension via a portal.

---

## ❄ Frost Realm

The **Frost Realm** is the cold dimension: snowstorms, ice, and reduced visibility.

### Theme & Environment

Typical characteristics:

- Permanent **snow, ice and cold winds**.
- Frequent **snowstorms** with low visibility and strong atmosphere.
- Frozen rivers, lakes and cliffs.
- Biomes are biased towards **snowy, taiga, and ice**-like environments.

### Hazards & Gameplay

Common mechanics (exact details depend on your version):

- **Low visibility** during strong snow events.
- Icy variants of vanilla mobs that:
  - Apply **slowness**,
  - Cause **freezing** or extra knockback.
- Movement is more dangerous because of:
  - **Powder snow**, slippery ice, and steep terrain.
- Survival requires:
  - Light sources,
  - Warm armor,
  - Proper food supplies.

The Frost Realm is best for:

- **Mid-game and late-game exploration**.
- Collecting ice/snow-related resources.
- Building **frozen outposts** and thematic dungeons.

---

## 🔥 Heat / Infernal Realm

The **Heat Realm** (or Infernal Realm) is the opposite: hot, dry, and extremely hostile.

### Theme & Environment

Typical characteristics:

- Scorching **lava pools**, ravines and dangerous terrain.
- Burnt forests, charred landscapes and volcanic feeling.
- Fewer safe, green areas; it’s designed to feel like a **hostile inner hell**.

### Hazards & Gameplay

Common mechanics (concept):

- Being exposed in the open can cause **heat-related penalties**:
  - Fire damage over time,
  - Weakness or other debuffs if you stay unprotected.
- Fire-based and nether-style mobs hit **harder** and appear more often.
- Travelling without good gear is risky:
  - Fire resistance,
  - Protection gear,
  - Water or potions are strongly recommended.

The Heat Realm is best for:

- **High-risk, high-reward** exploration.
- Farming fire-related loot and rare materials.
- Building **fortresses, shrines and boss arenas**.

---

## 🧱 Frost Portal (Snowbound Realm)

The Frost Realm is accessed via a portal made of **Glowstone**.

### Building the Portal Frame

Build a rectangular frame (similar in shape to a Nether portal) entirely out of Glowstone Blocks.

Example layout (from the in-game guide):

```text
[G] [G] [G] [G]
[G] [ ] [ ] [G]
[G] [ ] [ ] [G]
[G] [ ] [ ] [G]
[G] [G] [G] [G]
```text

Where G = Glowstone Block, and the inside is empty air.

Activation

The activation method is defined in your lang/guide and config.yml under the Frost portal section.

Typically, you throw or use a snow-related item around the portal (e.g. a snowball) to ignite it, following what your in-game guide says.

Always treat your generated config.yml + Season Guide as the source of truth.
If you change the portal settings in the config, the wiki should be updated accordingly.

🔥 Heat Portal (Infernal Realm)

The Heat / Infernal Realm uses a different portal style, usually based on Nether Wart Blocks.

Building the Portal Frame

Build a rectangular frame (Nether-portal-like) using:

Nether Wart Blocks (or whatever block is configured as the Heat frame).

Again, the shape is similar to a Nether portal: a hollow rectangle at least 4 blocks high.

Activation

Activation rules are defined under the Heat portal section in config.yml.

They usually use a fire-themed item or interaction (e.g. fire-related item, flint and steel, etc.), depending on your chosen configuration.

If you switch the frame or activation item in your config, make sure your server’s documentation (signs, NPCs, wiki) says so.

⚙️ Configuration: Enabling / Disabling Portals

The main toggles usually live under something like:

features:
  portals:
    frost:
      enabled: true   # other options: world name, frame block, activation item, etc.
    heat:
      enabled: true   # other options for the Heat realm


With these you can:

Disable a realm completely (set enabled: false).

Change:

Frame block,

Activation item,

World names,

Or other portal behaviour (depending on your plugin version).

This is ideal if you want seasonal mechanics but don’t want extra worlds
on more casual or lightweight servers.

🔁 Travel & Return Behaviour

General travel rules (concept):

Players enter the realm through an Overworld portal.

The plugin tries to link the Frost/Heat world position to the source portal:

Re-entering the portal in the dimension usually sends you back near your original Overworld location.

If the Overworld portal is destroyed:

The plugin will fall back to a safe location (for example, the world spawn or another defined fallback).

Exact linking behaviour can change between versions; always test portal flow on your test server before going live.

🧪 Performance & Best Practices

Custom dimensions mean extra worlds, which can impact performance if misused.

Recommendations:

Pre-generate chunks
Use a world pre-generator for Frost/Heat worlds to avoid heavy on-the-fly generation with many players.

Limit player counts per dimension
On very busy servers, consider rules/gates so not everyone lives permanently in Frost/Heat.

Watch your timings
Use tools like spark to make sure:

World generators,

Weather effects,

And any custom structures
are not overloading the main thread.

Tune portal access
If dimensions cause too many issues on weaker hardware:

Disable one of the realms,

Or make them “event-only” via admin commands and server lore.

📚 Related Pages

Seasons & Calendar

Seasonal Events

Performance & Best-Practices

Season Guide (Book)
 (if you add a page for it)


Si al pegarlo en GitHub ves que se vuelve a desacomodar, me mandas captura o el pedazo roto y lo ajustamos; pero con estos fences ya no debería mezclarse nada.

¿Le seguimos con la página de **Placeholders (PlaceholderAPI)** para la wiki?
::contentReference[oaicite:0]{index=0}
