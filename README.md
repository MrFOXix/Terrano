# Terrano Documentation

**English** · [Русский](ru/README.md)

**Terrano** is an Overworld generator for Minecraft **1.21.1** based on TerraForged 0.2.16. It creates large continents, mountain ranges, valleys, rivers, lakes, wetlands and climate regions while keeping Minecraft's modern caves, structures and ores.

**Current version:** Terrano **1.6.0** with Nodalith **0.1.0-beta**.

This repository is the player documentation for Terrano. It explains installation, world creation, presets, preset files and datapacks, the node editor, biomes, rivers, structures, server setup and commands. You do not need programming knowledge to use it.

## Quick start

1. Minecraft 1.21.1 and Java 21.
2. NeoForge 21.1.235+ **or** Fabric Loader 0.16.14+.
3. Put Terrano and Nodalith for your loader in `mods`, plus Architectury API. Fabric also needs Fabric API.
4. Create a new world, choose world type **Terrano**, select a preset and press **Create**.

Full instructions: [Installation](INSTALLATION.md).

## File map

| File | What it explains |
|---|---|
| [WIKI.md](WIKI.md) | Main page: what Terrano does, how the world is built, quick links |
| [INSTALLATION.md](INSTALLATION.md) | Installing the mod, dependencies, first world, updating |
| [WORLD_AND_PRESETS.md](WORLD_AND_PRESETS.md) | World creation, built-in and custom presets, preset files |
| [GRAPH_EDITOR.md](GRAPH_EDITOR.md) | Node editor: controls, previews, terrain, biomes, vegetation and materials |
| [BIOMES.md](BIOMES.md) | Terrano biomes, modded biomes, Nature's Compass, biome editing |
| [RIVERS_AND_LAKES.md](RIVERS_AND_LAKES.md) | Rivers, lakes, wetlands, erosion and natural shores |
| [CAVES_AND_AQUIFERS.md](CAVES_AND_AQUIFERS.md) | Caves, aquifers and world height |
| [STRUCTURES.md](STRUCTURES.md) | Structures, foundations, river protection and placement |
| [SERVER.md](SERVER.md) | Dedicated server setup, config and preset selection |
| [COMPATIBILITY.md](COMPATIBILITY.md) | Biome mods, compasses, Streams Reflowing, Sable and other mods |
| [COMMANDS.md](COMMANDS.md) | `/terrano` commands and permissions |
| [PRESET_REFERENCE.md](PRESET_REFERENCE.md) | All preset and datapack settings, defaults, ranges and examples |

## Important

- World-generation settings are saved when the world is created. Editing a preset later does not change an existing world.
- A vanilla world cannot be converted to Terrano. Create a new world.
- Back up the world before updating Terrano, Nodalith or biome mods.
- A world with graph biomes keeps its biome data inside the save. Copy the whole save when moving it.
