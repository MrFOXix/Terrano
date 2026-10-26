# Worlds and presets

[← Installation](INSTALLATION.md) · [Main](WIKI.md) · [Graph editor →](GRAPH_EDITOR.md)

## Creating a world

1. **Create New World**.
2. World type: **Terrano**.
3. Choose a built-in preset or press **Customize**.
4. Change the seed if needed.
5. Press **Create**.

Settings are copied into the world at creation. Editing or deleting the preset file later does not affect an existing world.

## Built-in presets

All five profiles use Terrano's balanced local aquifers. They differ in surface, climate, features and cost.

| Preset | Character | Cost | Best for |
|---|---|---|---|
| **Default** | Standard Terrano balance | Medium | Normal play and comparison |
| **Beautiful** | Stronger horizontal terrain, slightly higher vertical scale, more active rivers and erosion | High | Dramatic mountains, valleys and long views |
| **Huge Biomes** | Much larger climate regions and biomes | Medium/high | Long journeys through one environment |
| **Lite** | Smaller, softer terrain and fewer costly decorators | Low | Servers and lower-end computers |
| **Vanilla-ish** | Lite-like proportions with several Terrano surface decorators disabled | Low/medium | A feel closer to ordinary Minecraft |

**Default** is used automatically when no other preset is selected. Beautiful is applied only after manual selection or a server setting.

### What a preset changes

A preset can affect:

- continent, ocean and coast scale;
- terrain weights, height and width;
- climate region and biome size;
- rivers, lakes and wetlands;
- erosion and smoothing;
- surface decorators;
- aquifers and vertical profile;
- structure placement.

A preset **does not change** gameplay rules, difficulty, resource packs, the Nether or the End.

## Custom presets

### Through the graph

1. Choose the built-in preset closest to the desired result.
2. Press **Graph**.
3. Edit connected nodes while keeping the final **World** node and its required inputs.
4. Compare the **Node** and **World** previews on the same seed.
5. Press **Validate**, then **Apply** in the editor.
6. Press **Apply** in the preset chooser and create the world.
7. Export the recipe through **Project / library** if needed.

Full controls, ports, previews and biomes: [GRAPH_EDITOR.md](GRAPH_EDITOR.md).

### Through the legacy value editor

The value/JSON editor remains available for ordinary presets. Its pages are:

- **World** — continent type and scale, coast and ocean control points, spawn;
- **Terrain** — region size, global scales, terrain weights and mountains;
- **Climate** — temperature, moisture, biome size and warping;
- **Rivers** — main and branch rivers, lakes and wetlands;
- **Erosion and filters** — hydraulic erosion and smoothing;
- **Features and decorators** — surface treatment and miscellaneous Terrano behavior;
- **Complete settings snapshot** — the whole settings object.

The editor validates JSON syntax but cannot guarantee that an extreme combination will look good or generate safely. Change a few related values at a time and compare on the same seed.

Buttons:

- **New** — an empty object, meaning Terrano defaults;
- **Load** — reload the selected preset;
- **Delete** — local files only; built-in profiles are protected.

A graph preset cannot also be edited as a legacy settings object: that would be a second source of truth. The graph lives in `settings.nodalith_graph`.

## Fullscreen map

The preset chooser has an **Expand map** button. It opens a fullscreen overview with three modes:

- simple map;
- height map;
- climate map.

Left-click zooms through **98,304 → 32,768 → 8,192 → 2,048 → 512** blocks. Right-click returns to the exact previous center and scale.

Regional and closer levels use Terrano's filtered tile path with rivers and erosion, so they resemble generated terrain more closely. The modes do not generate chunks, structures or decorations.

## Preset files

Local presets live in:

```text
config/terrano/presets/*.json
```

Built-in IDs:

```text
terrano:default
terrano:beautiful
terrano:huge_biomes
terrano:lite
terrano:vanilla_ish
```

A file named `my_mountains.json` gets the ID `local:my_mountains`.

### File format

```json
{
  "format_version": 1,
  "display_name": "My preset",
  "description": "A short profile description.",
  "settings": {}
}
```

| Field | Required | Purpose |
|---|---:|---|
| `format_version` | Yes | Format version, currently `1` |
| `display_name` | No | Name shown in the chooser |
| `description` | No | Preset description |
| `settings` | Yes | JSON object with settings |

Missing groups use Terrano defaults. A partial `settings` object is valid.

If a graph is used, `settings` must contain **only** `nodalith_graph`. Parallel `world`, `terrain`, `rivers` and other legacy sections are rejected, not merged.

An exported `*.nodalith.json` file is a graph document, not a preset envelope. To distribute a preset, place its JSON object under `settings.nodalith_graph`.

## Importing a preset

The editor imports from a fixed path:

```text
config/terrano/import.json
```

Place a Terrano or old TerraForged preset there and press **Import**. The copy is written to `config/terrano/presets`. If the name is taken, Terrano creates an `-imported-N` name instead of overwriting the existing file.

## TerraForged 0.2.x migration

On first launch, Terrano checks:

```text
config/terraforged/presets/*.json
```

Compatible files are converted non-destructively. Source files remain. Old structure names are mapped to modern structure sets, and modern vertical and biome-transition defaults are added. Automatic migration runs once; manual import remains available.

Preset migration **does not make a Minecraft 1.16.5 world compatible**. Only the JSON settings can be transferred. Create a new Terrano world.

## Presets on a server

For a dedicated server:

```properties
level-type=terrano:default
generator-settings={"preset":"terrano:beautiful","settings":{}}
```

Selection priority:

1. a non-empty inline `settings` object;
2. the preset named by `preset`;
3. `defaultPreset` from the config;
4. `terrano:default`.

An empty `"settings": {}` does not override the selected preset. A non-empty inline object is a complete settings source, not a patch over `preset`.

Full details: [SERVER.md](SERVER.md).

## Settings snapshot

After a world is created, the generator is loaded from its stored snapshot. Changing `server.properties`, `defaultPreset` or the original preset file does not replace that snapshot. New values apply only to a new world or a new `level-name`.

Do not manually replace generator data inside an existing save: it is an unsupported migration and can create severe chunk borders or make the world unloadable.

## Common problems

| Problem | Fix |
|---|---|
| A local preset is not listed | Check UTF-8, `*.json`, `format_version: 1` and a `settings` object |
| The server used Default | Check the namespace, file presence and inline `settings` priority |
| The graph does not apply | Check the **World** node's required inputs, cycles and port types |
| The preview does not match the world | The preview shows shape and climate, not blocks, caves, trees or structures |
| An old world did not change | Settings are already in its snapshot; create a new world |
