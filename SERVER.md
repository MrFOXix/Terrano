# Dedicated server

[← Structures](STRUCTURES.md) · [Main](WIKI.md) · [Compatibility →](COMPATIBILITY.md)

## Server requirements

- Minecraft **1.21.1**;
- Java **21**;
- NeoForge **21.1.235+** or Fabric Loader **0.16.14+**;
- Terrano **1.6.0**;
- Nodalith **0.1.0-beta** for the same loader;
- Architectury API **13.0.11+**;
- Fabric API for a Fabric server;
- the same biome and worldgen mods as the clients.

Clients must use the same Terrano, Nodalith and dependency versions. Otherwise you may see missing mods, biome mismatch or connection failures.

## New server

1. Install a NeoForge or Fabric server.
2. Put Terrano, Nodalith and dependencies into `mods`.
3. Accept the EULA: `eula=true` in `eula.txt`.
4. Configure `server.properties`:

```properties
level-type=terrano:default
generator-settings={"preset":"terrano:default","settings":{}}
```

5. Start the server.
6. Check the log for missing dependencies or an unknown world type.

### Other presets

```properties
level-type=terrano:default
generator-settings={"preset":"terrano:beautiful","settings":{}}
```

```properties
level-type=terrano:default
generator-settings={"preset":"terrano:huge_biomes","settings":{}}
```

```properties
level-type=terrano:default
generator-settings={"preset":"terrano:lite","settings":{}}
```

```properties
level-type=terrano:default
generator-settings={"preset":"terrano:vanilla_ish","settings":{}}
```

### Local preset

```properties
level-type=terrano:default
generator-settings={"preset":"local:my_server","settings":{}}
```

The file `config/terrano/presets/my_server.json` must exist when the world is first created.

## Selection priority

Terrano resolves settings in this order:

1. a non-empty inline `settings` object;
2. the preset named by `preset`;
3. `defaultPreset` from the config;
4. `terrano:default`.

An empty `"settings": {}` does not override `preset`. A non-empty inline object is a complete settings source, not a patch over the selected profile.

If you need to change one Beautiful value while keeping the rest, save a local copy of Beautiful and select that copy on the server.

An invalid name or unreadable file produces a log warning, and Terrano falls back to the next option. Check the first-start log before allowing players in.

## Existing server worlds

After a world is created, the generator is loaded from the snapshot inside the save. Changing `server.properties`, `defaultPreset` or the source preset file **does not replace** that snapshot.

Use new values with a different `level-name` or a new world. Manually replacing generator data inside a save is unsupported.

## Config

### NeoForge

```text
config/terrano-common.toml
```

### Fabric

```text
config/terrano/common.json
```

If Fabric starts without `common.json`, it can import values once from an existing NeoForge TOML. The original TOML is not modified.

Main options:

| Option | Purpose |
|---|---|
| `defaultPreset` | Fallback preset when `generator-settings` does not select a valid one |
| `profiler.enabled` | Collect bounded generation-stage timings |
| `profiler.watchdogSeconds` | Warn about a long stage; the server is not stopped |
| `profiler.sampleLimit` | Maximum timing samples per stage |

Restart the server after changing the config.

## Datapacks

Terrano discovers datapacks in:

```text
config/terrano/datapacks/
```

Each folder or ZIP needs a valid `pack.mcmeta` and a normal `data/<namespace>/...` layout.

Install datapacks before creating a world. Changing or removing content that an existing save uses can make it unloadable.

## Worlds with graph biomes

If the world uses biomes created or edited through the graph:

1. Create and verify the world on a client.
2. Confirm the biomes work and the world saves.
3. Transfer the **complete save**, including the generated biome datapack inside it.
4. Keep the mods that provide the used biomes and features.

A standalone graph file does not replace the biome datapack. Transferring the complete save is the supported path for a dedicated server.

## Performance

Terrano generates terrain and decorations on first chunk creation. This can be noticeable on a weak server.

Recommendations:

- start with the **Lite** preset;
- lower `view-distance` and `simulation-distance`;
- do not enable stream-power erosion without a reason;
- lower `rivers.riverCount` or grid detail if rivers are too expensive;
- use `/terrano debug` to identify the slow stage;
- avoid heavy pre-generation at the same time as active players on weak hardware.

The profiler and watchdog are diagnostic tools, not a performance guarantee.

## Updating the server

1. Stop the server.
2. Back up the world and `config`.
3. Keep the old JARs.
4. Update Terrano, Nodalith and biome mods.
5. Update clients to the same versions.
6. Start the server and check the log.
7. Inspect new chunks.

When updating from 1.5.x, install Nodalith. Older snapshots do not enable the new flags automatically.

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| `Unknown world type terrano:default` | Terrano is not installed on the server | Install Terrano, Nodalith and Architectury |
| The server uses Default | Invalid `generator-settings` or priority | Check JSON, namespace and the log |
| Clients cannot connect | Missing Nodalith or version mismatch | Install the same versions |
| The world fails after removing a mod | Missing biome data | Restore the mod or a backup |
| `Missing registry` | A biome mod or datapack is missing | Restore the mod and datapack set |
| A new preset has no effect | The world already exists | Create a new world or use a new `level-name` |
| Long generation | Terrain, structures, biomes | Lite, lower distances, profiler |

## Data safety

- Do not edit `level.dat` manually.
- Do not delete datapacks from a save.
- Do not change the biome-mod set without a backup.
- Do not mix Terrano versions between server and clients.
- Keep world and config backups separate from the server directory.

