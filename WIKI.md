# Terrano Wiki

**English** · [Русский](ru/WIKI.md) · [Installation](INSTALLATION.md) · [Presets](WORLD_AND_PRESETS.md) · [Graph editor](GRAPH_EDITOR.md) · [Commands](COMMANDS.md)

Terrano **1.6.0** is an Overworld generator for Minecraft **1.21.1**. It replaces only the normal Overworld and leaves the Nether and End alone. It needs the separate **Nodalith 0.1.0-beta** companion mod, which provides the node editor.

## Quick navigation

| Topic | Page |
|---|---|
| Installation and first world | [INSTALLATION.md](INSTALLATION.md) |
| Presets and world creation | [WORLD_AND_PRESETS.md](WORLD_AND_PRESETS.md) |
| Node editor | [GRAPH_EDITOR.md](GRAPH_EDITOR.md) |
| Biomes and biome editing | [BIOMES.md](BIOMES.md) |
| Rivers, lakes and wetlands | [RIVERS_AND_LAKES.md](RIVERS_AND_LAKES.md) |
| Caves and aquifers | [CAVES_AND_AQUIFERS.md](CAVES_AND_AQUIFERS.md) |
| Structures | [STRUCTURES.md](STRUCTURES.md) |
| Dedicated server | [SERVER.md](SERVER.md) |
| Mod compatibility | [COMPATIBILITY.md](COMPATIBILITY.md) |
| Commands | [COMMANDS.md](COMMANDS.md) |
| Preset and datapack settings | [PRESET_REFERENCE.md](PRESET_REFERENCE.md) |

## What Terrano is

The surface starts from the terrain and climate model of TerraForged 0.2.16. Continents, oceans, mountain regions, valleys, rivers, lakes, wetlands and climate zones are planned on a scale much larger than a single chunk. The landscape keeps a recognizable direction instead of changing shape every few dozen blocks.

A Terrano world remains Minecraft:

- height range **Y=-64…319**, sea level **63**;
- modern caves, aquifers, deepslate, ores and structures from Minecraft 1.21.1;
- 17 native biomes, plus custom trees, shrubs and large mushrooms;
- optional biomes from other mods;
- a full node editor for world generation.

## How generation fits together

```mermaid
flowchart TD
    A[Terrano engine<br/>continents, climate, rivers, terrain] --> B[Minecraft 1.21.1<br/>caves, aquifers, ores]
    B --> C[Terrano surface<br/>heights, soil, strata]
    C --> D[Surface layers +<br/>erosion, snow, shores]
    D --> E[Biomes<br/>Terrano + vanilla + mods]
    E --> F[Vegetation and structures]
```

1. The Terrano engine calculates continents, climate, rivers, terrain type, erosion and intended surface height.
2. Minecraft 1.21.1 builds the underground base: deepslate, noise caves, aquifers and ores.
3. Terrano lays its surface profile over that base while preserving suitable underground cavities.
4. Terrano surface layers add soil, stone, erosion, sediment, snow and natural shores.
5. The biome selection chooses Terrano, vanilla and compatible external biomes according to terrain and climate.
6. Vegetation and structures continue through normal Minecraft generation.

The old TerraForged vertical profile is preserved through Y=255. Mountains, volcanoes and Torridonian terrain can continue smoothly above that height instead of ending at a flat ceiling.

## What Terrano changes and what it does not

| System | Behavior |
|---|---|
| Overworld | The surface generator is fully replaced |
| Nether and End | Unchanged |
| Caves, aquifers, ores | Created by Minecraft 1.21.1; Terrano configures only the groundwater profile |
| Structures | Normal Minecraft generation; Terrano adds foundations and river protection |
| Biomes | 17 native biomes plus compatible modded biomes |
| Gameplay rules, difficulty | Unchanged |
| Resource packs and shaders | Unchanged |

## Versions and requirements

| Component | Requirement |
|---|---|
| Minecraft | **1.21.1** |
| Java | **21** |
| NeoForge | **21.1.235** or newer in the 21.1 branch |
| Fabric | Loader **0.16.14** or newer + Fabric API |
| Architectury API | **13.0.11** or newer |
| Nodalith | **0.1.0-beta**, same loader |

Do not mix NeoForge and Fabric builds. The server and every client must use the same Terrano, Nodalith and biome-mod versions.

## Three core principles

### 1. Settings are a world snapshot

When a world is created, Terrano stores its settings inside the save. A preset file is only a starting point. Editing or deleting it later does not reshape an existing world or change generated chunks.

### 2. Datapacks load with the world

Terrano supports normal Minecraft datapacks for presets, biomes, features and terrain formulas. They are read when the world loads. Changing them can affect new chunks, and removing content that a save already uses can make the world unloadable. Back up the world first.

### 3. Graph biomes are stored in the save

If you create or edit a biome through the graph, Terrano writes the generated biome datapack inside the save. Copy it with the world. A standalone graph file does not replace that datapack.

## Where to start

- New installation: [INSTALLATION.md](INSTALLATION.md).
- Understanding presets: [WORLD_AND_PRESETS.md](WORLD_AND_PRESETS.md).
- Building a custom world in the node editor: [GRAPH_EDITOR.md](GRAPH_EDITOR.md).
- Running a server: [SERVER.md](SERVER.md).
- Looking up a setting or datapack field: [PRESET_REFERENCE.md](PRESET_REFERENCE.md).
