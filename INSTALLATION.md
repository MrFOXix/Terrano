# Installing Terrano

[← Main](WIKI.md) · [Presets →](WORLD_AND_PRESETS.md)

## Requirements

| Component | Requirement |
|---|---|
| Minecraft | **1.21.1** |
| Java | **21** |
| NeoForge | **21.1.235** or newer in the 21.1 branch |
| Fabric | Loader **0.16.14** or newer |
| Architectury API | **13.0.11** or newer |
| Fabric API | Fabric version only |
| Nodalith | **0.1.0-beta**, exactly for your loader |

Terrano and Nodalith are two separate mods. Nodalith is not embedded in Terrano; install it separately.

## Files to download

### NeoForge

```text
terrano-neoforge-1.6.0.jar
nodalith-neoforge-0.1.0-beta.jar
architectury-neoforge-13.0.11.jar (or newer)
```

### Fabric

```text
terrano-fabric-1.6.0.jar
nodalith-fabric-0.1.0-beta.jar
architectury-fabric-13.0.11.jar (or newer)
fabric-api-0.116.15+1.21.1.jar (or newer)
```

Do not install NeoForge and Fabric builds together. Install only the Nodalith JAR for your loader.

## Client installation

1. Install a clean Minecraft 1.21.1 and one loader: NeoForge or Fabric.
2. Open `.minecraft/mods`.
3. Copy Terrano, Nodalith and your loader's dependencies.
4. Start the game.
5. Check the mod list for **Terrano 1.6.0** and **Nodalith 0.1.0-beta**.

## First world

1. Click **Create New World**.
2. Open the world-type list and choose **Terrano**.
3. Leave **Default** or press **Customize** to choose another preset.
4. Set a seed if desired and press **Create**.

The preset screen shows five built-in profiles and a preview for the current seed. The preview shows large-scale surface shape and climate; it is not a screenshot of final chunks and does not include exact trees, caves, structures or individual blocks.

## Verify the installation

In a Terrano world:

```text
/terrano query
/terrano data
```

`query` shows terrain, climate, height, river, erosion and sediment at the current position. `data` reports loaded biomes, configured features and tree templates.

If `/terrano` is unavailable, you are not in a Terrano world or the mod did not load.

## Server installation

The server needs the same Terrano, Nodalith and dependencies as the clients. For a new world, set:

```properties
level-type=terrano:default
generator-settings={"preset":"terrano:default","settings":{}}
```

Full instructions, preset priority, config and datapacks: [SERVER.md](SERVER.md).

## Updating

Before updating:

1. Stop the game or server.
2. Copy the whole world directory and relevant `config` files.
3. Keep the old Terrano and Nodalith JARs.
4. Update the server and all clients together.
5. Load the world and inspect new chunks.

When updating from Terrano 1.5.x, install **Nodalith 0.1.0-beta**. Older settings snapshots do not automatically enable the new features: balanced modded-biome selection, natural shores or stream-power erosion.

The removal of the old ocean-island elevation overlay is an algorithm change and can affect new ocean chunks even in an old world. Existing chunks are not regenerated.

If the world uses graph biomes, do not delete the generated datapack inside the save.

## Common installation problems

| Symptom | Cause | Fix |
|---|---|---|
| Terrano is missing from the world-type list | Wrong loader, Minecraft version or missing dependency | Check 1.21.1, Java 21, Terrano and Nodalith for one loader |
| The game crashes on startup | Mixed NeoForge/Fabric JARs, missing Nodalith or Architectury, Java 17 | Keep one loader's JARs, install dependencies, use Java 21 |
| Customize does not open Terrano presets | The selected world type is not Terrano | Select **Terrano** first |
| Server does not know `terrano:default` | Terrano is not installed on the server | Install Terrano and Nodalith on the server |
| Modded biomes do not appear | The biome mod is client-only or incompatible | Install it on the server and clients; see [BIOMES.md](BIOMES.md) |
| An old world did not change | The generator is stored in `level.dat` | Create a new Terrano world |

If a problem is not listed, check that every mod matches your loader and Minecraft version.
