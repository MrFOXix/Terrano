# Commands

[← Compatibility](COMPATIBILITY.md) · [Main](WIKI.md) · [Preset reference →](PRESET_REFERENCE.md)

`/terrano` works only in a dimension using the Terrano generator.

| Command | Purpose | Permission |
|---|---|---|
| `/terrano query` | Shows terrain, climate, height, river, erosion and sediment at the current position | Any player |
| `/terrano locate <terrain> [radius]` | Searches asynchronously for a terrain type | Any player |
| `/terrano preset list` | Lists built-in and local preset IDs | Any player |
| `/terrano preset show <id>` | Shows a preset's name, description and read-only state | Any player |
| `/terrano data` | Reports loaded biomes, configured features and tree templates | Any player |
| `/terrano debug` | Shows collected generation-stage timings | Any player |
| `/terrano debug reset` | Clears timing summaries | Permission level 2 |
| `/terrano benchmark [samples]` | Runs a CPU-heavy asynchronous terrain sampling benchmark | Permission level 2 |
| `/terrano verify` | Generates and inspects diagnostic chunks | Permission level 2 |

## Examples

```text
/terrano query
```

Shows values at the current position. Useful for understanding why a spot is forest, river, mountain or wetland.

```text
/terrano locate mountains 2000
/terrano locate volcano 5000
/terrano locate river 1000
```

Searches for a Terrano terrain type within a radius. Suggestions include `mountains`, `mountain_chain`, `volcano`, `river`, `lake`, `coast`, `badlands` and other registered types.

```text
/terrano preset list
/terrano preset show terrano:beautiful
/terrano preset show local:my_server
```

Lists available presets and their state.

```text
/terrano data
```

Verifies that biomes, features and tree templates loaded.

```text
/terrano debug
/terrano debug reset
```

Shows and clears generation-stage timings. Useful for finding a bottleneck.

```text
/terrano benchmark 200
```

Runs an asynchronous terrain sampling benchmark. It can be heavy; do not use it on a live server without a reason.

```text
/terrano verify
```

Generates and inspects diagnostic chunks. It may take a long time and create terrain far from players. Prefer a test world.

## Locating biomes and structures

`/terrano locate` searches **Terrano terrain types**, not biome or structure registry entries.

For biomes and structures use:

```text
/locate biome minecraft:forest
/locate structure minecraft:village_plains
/locate structure minecraft:stronghold
```

Or a compatible compass: Nature's Compass, Explorer's Compass.

## Permissions

- `query`, `locate`, `preset list`, `preset show`, `data`, `debug` — any player.
- `debug reset`, `benchmark`, `verify` — permission level 2 (operator).

## If a command does not work

1. Make sure you are in a Terrano world.
2. Check that Terrano and Nodalith loaded.
3. Check your permission level.
4. Inspect `latest.log` for errors.

