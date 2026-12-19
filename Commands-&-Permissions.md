# Commands and permissions

| Permission | Default | Commands |
| --- | --- | --- |
| `aeternum.command.info` | Everyone | `/season`, `/season info [channel]` |
| `aeternum.hud.mode` | Everyone | `/seasonhud fixed`, `/seasonhud variable`, `/seasonhud off` |
| `aeternum.command.admin` | Operators | Calendar, farming administration, biome controls, snow inspection and reload |
| `aeternum.command.seasoncraft` | Operators | `/seasoncraft [on\|off\|reload]` |
| `aeternum.command.seasonevent` | Operators | `/seasonevent` subcommands |

The public player commands are `/season guide`, `/season guide book` and `/season farming guide`. HUD aliases depend on the selected language. Use tab completion to see available choices.

## Administration

| Command | Purpose |
| --- | --- |
| `/season set <period> [channel]` | Select a configured season or period |
| `/season month <period> [channel]` | Select a configured month |
| `/season day <number> [channel]` | Change the day within the period |
| `/season year <number> [channel]` | Change the calendar year |
| `/season biomes on`, `off`, `restore` | Control seasonal biome changes |
| `/season biomes backup on` or `off` | Change the biome backup setting |
| `/season snow inspect` | Inspect targeted snow as a player |
| `/season reload` | Reload plugin configuration |
| `/seasoncraft` | Open the recipe toggle menu |
| `/seasonevent list` | List registered event IDs |
| `/seasonevent status [channel]` | Show the active event and remaining days |
| `/seasonevent start <event> [channel] [days]` | Start an event |
| `/seasonevent stop [channel]` | End an event |

## Farming tools

Use these after `/season farming` with the admin permission.

- `stats` and `info <id>` inspect the module and species.
- `generate` and `spawn <id>` run generation or place a species.
- `give <player> <id> [amount]` gives a registered item.
- `stage <x> <y> <z> <stage>` and `mature <x> <y> <z>` change a plant.

Example: `/season farming give Alex banana_smoothie 1`. Use [[Crafting & Season Clock]] for special recipes.

[View this page for the previous plugin line](https://github.com/KinkinxD12/Aeternum-Seasons/wiki/Commands-%26-Permissions/12d5359154b813a7735f5b5cba80639fe693ae10)
