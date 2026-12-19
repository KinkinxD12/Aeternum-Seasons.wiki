# Farming textures · 2.0

## Java Edition

The plugin sends a required resource pack on join. The client downloads the ZIP from Modrinth’s CDN and can reuse a cached copy. Minecraft controls the consent prompt. Declining a required pack prevents the player from staying connected. The plugin adds its pack to the stack so other server packs can coexist.

[Modrinth release](https://modrinth.com/resourcepack/aeternum-foods/version/2.0) · [Download Java ZIP](https://cdn.modrinth.com/data/4hkZZzlQ/versions/KEWNzv3r/AeternumSeasons-Farming.zip)

SHA-1 `2c67a8b2d8ce7b6dce59a69bc4ade077e02881b5`

The same ZIP targets Java 1.21 through 26.4. It contains a legacy overlay for resource formats 34–42 and namespaced item definitions for modern clients. If another pack replaces the same base item models on older clients, merge their CustomModelData overrides. Keep the default item IDs in farming.yml when using the published pack.

### Server settings

Edit `plugins/AeternumSeasons/resourcepack.yml`.

```yaml
resource_pack:
  auto_send: true
  required: true
  notify_admins: true
  install_geyser: true
```

- Set `required` to false to let Java players decline.
- Set `auto_send` to false if a network pack already contains these assets. Avoid sending the same pack twice.
- `notify_admins` logs unsuccessful Java pack statuses in the server console.
- Use `/season reload` for Java settings and reconnect to test. The plugin does not replace a pack mid-session.

## Bedrock Edition

Aeternum checks floodgate and Geyser before offering the Java ZIP. When Geyser-Spigot runs on the same server, the plugin installs two bundled files during startup.

| Destination inside Geyser-Spigot | Purpose |
| --- | --- |
| `packs/AeternumSeasons-Farming.mcpack` | Bedrock item atlas and textures |
| `custom_mappings/aeternumseasons-farming.json` | Geyser format 2 mappings for item models and legacy IDs |

For a standalone Geyser or a proxy, open the AeternumSeasons JAR as a ZIP. Copy the two files from its `geyser/` directory to the corresponding folders above on the Geyser host. Restart Geyser and reconnect. Install floodgate on the backend if needed to identify Bedrock players. Check that Geyser supports the server protocol.

Geyser controls Bedrock pack acceptance. Use its resource pack settings for that policy. The Java `required` switch only controls the Java request. Custom item icons are provided. Bedrock rendering of Java item display entities and hanging crops depends on Geyser support.

Existing files are preserved. If the console reports a conflict, compare them with the bundled files and back up your changes before replacing them. To manage the pack yourself, disable `install_geyser` and restart. This does not delete files installed earlier.

See [Geyser resource packs](https://geysermc.org/wiki/geyser/packs/) and [custom item mappings](https://geysermc.org/wiki/geyser/custom-items/).
