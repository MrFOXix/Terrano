# Biomes

[← Graph](GRAPH_EDITOR.md) · [Main](WIKI.md) · [Rivers →](RIVERS_AND_LAKES.md)

## Native Terrano biomes

Terrano ships 17 biomes and uses them together with suitable vanilla biomes. Each biome's surface is determined by climate, terrain, moisture and height. Custom trees, shrubs and large mushrooms are placed through tree templates supplied with the mod.

Native biomes do not replace every vanilla biome: Terrano chooses between its own result, a vanilla biome and compatible biomes from other mods.

## Modded biomes

Terrano can use Overworld biomes from other mods if they are available through standard biome tags or a supported compatibility layer.

Supported paths:

- standard Overworld biome tags;
- **TerraBlender**;
- **Lithostitched**.

Examples: Biomes O' Plenty, Regions Unexplored and other packs using these systems. None of them is a required Terrano dependency.

### How an external biome is selected

Terrano classifies external biomes by tags, ID, temperature and moisture, then chooses them only for compatible terrain:

- an ocean biome stays in an ocean;
- a river biome follows river terrain;
- a land climate is matched to a suitable land region.

If no eligible external biome exists, the native Terrano result is kept.

## Biome compatibility screen

When external biomes are detected, the screen is available from the preset chooser and the full editor. For each biome you can:

- keep automatic classification;
- assign a Terrano terrain and climate category;
- disable the biome.

The choice belongs to the preset and is stored in the new world's settings snapshot. It does not change biomes in other worlds.

The same screen has global multipliers:

| Control | Effect |
|---|---|
| **Mod size** (`moddedBiomeSize`) | Horizontal size of compatible external land biomes, `1.0–4.0` |
| **Mod frequency** (`moddedBiomeFrequency`) | Global selection frequency of external land biomes, `0.0–4.0` |

`1.00` is neutral. Placement also depends on the selection algorithm. These multipliers do not resize vanilla or Terrano biomes. Individual biome frequency still chooses between compatible candidates.

## Balanced modded-biome selection

New built-in presets enable `miscellaneous.balancedModdedBiomes`. It gives compatible modded biomes a fair chance instead of letting a few dominate or disappear from the selection.

The option affects:

- how often a compatible biome is chosen across a region;
- how stable that choice is for the same seed;
- how many eligible biomes take part in the selection.

It does not force every biome into every climate. Snapshots without the option keep the older selection behavior.

**The option applies to new worlds only.** Editing a preset file does not enable it in an existing world.

## Nature's Compass

Nature's Compass and Explorer's Compass have optional Terrano integration.

- Searches include compatible external biomes.
- Large searches do not require generating one uninterrupted area of full chunks.
- Nature's Compass filters known unreachable and disabled choices across the server's dimensions.
- Valid Nether and End choices are retained.
- Impossible targets are rejected before the expensive search.

Search radius is finite: a biome can be possible without occurring near the player. A rare or distant biome may not be found within the chosen radius.

No compass mod is required to run Terrano.

## Creating or editing a biome through the graph

### New biome

Use **Biome recipe** or **Copy biome**. The new biome gets a `terrano_user:*` ID and is written into the world-local datapack.

### Editing an existing biome

1. Add **Edit existing biome** (`terrano:edit_biome`).
2. Choose an existing ID, such as `minecraft:forest`.
3. Edit climate, colors or features.
4. Optionally connect vegetation, material or masked surface-layer nodes.
5. Feed the recipe through **World biome list** into **World → biomes**.
6. Apply both screens and create the world.

The ID is preserved. The change exists only in the new world and does not change other saves. A visual/material-only edit does not reroute a native biome by itself.

More: [GRAPH_EDITOR.md](GRAPH_EDITOR.md).

## Biome datapack

A world with graph biomes keeps its generated datapack inside the save. Do not delete it.

When moving the world:

1. Copy the whole save directory, including datapacks.
2. Keep the mods that provide the used biomes and features.
3. Do not replace the world with only a graph file.

For a dedicated server, create and verify the world on a client, then transfer the complete save.

## Adding and removing biome mods

- Adding a biome mod affects new chunks, not terrain already stored on disk.
- Removing a mod after its biomes were saved can cause missing biome data and prevent the world from loading.
- Back up the world before changing the biome mods.
- Keep the same biome mods on the server and clients.

## Disabling a biome

A biome can be disabled on the **Biome compatibility** screen. For native Terrano biomes, use the appropriate preset or graph rules.

Disabling a biome does not delete existing chunks generated with it. It affects new chunks and the list of available search targets.

## Common problems

| Problem | Check |
|---|---|
| A modded biome does not appear | The mod is installed on server and clients; it registers biomes through tags, TerraBlender or Lithostitched |
| A biome is too rare or small | `moddedBiomeSize`, `moddedBiomeFrequency`, individual frequency, climate compatibility |
| Nature's Compass cannot find a biome | Search radius, whether the biome is disabled, whether it is reachable in this dimension |
| The world fails to load after removing a mod | Restore the exact mod version or a backup |
| Biome edits are not visible | The world was created before the edit; the settings snapshot and generated datapack already exist |
| A biome is listed but does not generate | It may be unreachable in the current climate or terrain; check compatibility rules |
