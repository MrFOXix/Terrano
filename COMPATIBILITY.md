# Mod compatibility

[← Server](SERVER.md) · [Main](WIKI.md) · [Commands →](COMMANDS.md)

## General rule

Only one Overworld generator can control a dimension. Terrano cannot run at the same time as another mod that fully replaces the Overworld generator or the Overworld world preset.

Mods that use normal Minecraft biomes, features and structure placement have the best compatibility.

## Biome mods

Terrano discovers external Overworld biomes through standard biome tags. It also supports:

- **TerraBlender**;
- **Lithostitched**.

Examples: Biomes O' Plenty, Regions Unexplored and other packs based on these systems. None of them is a required Terrano dependency.

External biomes are classified by their tags, ID, temperature and moisture, then selected only for compatible terrain. If no suitable biome exists, the native Terrano result is used.

The **Biome compatibility** screen allows you to:

- keep automatic classification;
- assign a terrain and climate category;
- disable a biome;
- configure global modded-biome size and frequency.

More: [BIOMES.md](BIOMES.md).

Important:

- adding a biome mod to an existing world affects new chunks only;
- removing a biome mod after its biomes were saved can make the world unloadable;
- back up the world before changing the biome set.

## Feature and structure mods

Mods that use normal Minecraft feature and structure placement work best. Terrano adds foundations and roads for surface structures that provide terrain-adaptation data. A mod with custom placement may behave differently.

More: [STRUCTURES.md](STRUCTURES.md).

## Compass mods

Nature's Compass and Explorer's Compass have optional Terrano integration.

- Searches include compatible external biomes.
- Large searches do not require generating one uninterrupted area of full chunks.
- Nature's Compass filters known unreachable and disabled choices across the server's dimensions.
- Valid Nether and End choices are retained.
- Impossible targets are rejected before the expensive search.

Search radius is finite. A rare or distant biome may not be found. That is not necessarily a generation bug.

## Streams Reflowing

Terrano includes an optional Streams Reflowing bridge. Streams is not a required dependency.

The bridge lets Terrano and Streams share river flow data instead of fighting over the same channels. Complex packs with several river mods should still be tested: another mod may run its own river generation in parallel. Watch generation time and the log.

## Sable

Terrano includes defensive checks for Sable that skip normal Terrano terrain handling in Sable plot areas.

A long-running Sable physics crash **was not reproduced**, so these checks are not a confirmed fix for every crash. If it repeats, provide:

- a fresh `crash-reports/*.txt` or `hs_err_pid*.log`;
- exact Sable, Terrano, Nodalith and other mod versions;
- reproduction steps;
- `latest.log` from the affected session.

## Other worldgen mods

- Another Overworld generator conflicts with Terrano.
- Datapacks and mods that add biomes, structures and features usually work if they do not replace the whole generator.
- Mods that edit `level.dat` or the world preset can make a world unloadable.

## Resource packs and shaders

Resource packs and shaders do not change world generation. They affect appearance, not terrain shape, biomes or structures.

## Compatibility checklist

1. Server and clients use the same Terrano, Nodalith and dependency versions.
2. The biome and worldgen mod set matches.
3. The world and configs are backed up.
4. A new test world has been created.
5. The log has no missing-mod or missing-biome errors.
6. `/terrano query` and `/terrano data` work.
7. `/locate biome` and a compass find the expected biomes.
8. New chunks look correct.

## Limits

This documentation covers known integrations, not a complete matrix of every modpack. Custom generators, private river engines and unusual world presets may behave differently. Test a new world before updating a large pack.
