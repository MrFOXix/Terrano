# Graph editor

[← Presets](WORLD_AND_PRESETS.md) · [Main](WIKI.md) · [Biomes →](BIOMES.md)

Terrano 1.6 uses **Nodalith**, the node editor included with the mod. Nodalith is a separate required companion mod. It adds the editor but does not change world generation by itself. Terrano supplies its own nodes, resources and previews.

If Nodalith is not installed, **Graph** cannot open the editor. Install `nodalith-neoforge-0.1.0-beta.jar` or `nodalith-fabric-0.1.0-beta.jar` for the same loader.

## Opening the editor

1. Create a new world.
2. Choose world type **Terrano**.
3. Press **Customize**.
4. Choose a starting preset.
5. Press **Graph**.

Applying a valid graph returns a custom recipe to the preset chooser. It remains a draft until you press **Apply** in the chooser and create the world.

## Interface

| Area | Purpose |
|---|---|
| Node catalog | Search, categories and adding nodes with schema defaults |
| Canvas | Nodes, connections, pan and zoom |
| Inspector | Parameters, resource choices and JSON objects |
| Preview dock | 2D/3D view of a field or the assembled world |
| Top bar | Validate, apply, undo/redo, search, project and library |
| Status | Node/connection counts, warnings, draft state |

## Ports and connections

- Only compatible port types connect.
- A node output connects to another node input.
- Cycles and incompatible connections are rejected.
- Right-click an input to disconnect it.
- Esc cancels a pending connection.
- Multiple connections into one input usually replace each other; use a combine node for several sources.

Only nodes upstream of the final **World** output contribute to the applied recipe. A disconnected experiment can remain in a draft without changing the world.

## The World node

This is the final output of the recipe. Its inputs cover:

- `world` — continents, oceans, coasts and spawn;
- `terrain` — terrain;
- `climate` — climate;
- `rivers` — rivers, lakes and wetlands;
- `vertical_profile` — heights, peaks and aquifers;
- `filters` — erosion and smoothing;
- `miscellaneous` — decorators and other behavior;
- `experimental` — generation modes;
- `biome_compatibility` — biome compatibility rules;
- `structures` — structures;
- `landforms` — optional terrain-layer set;
- `biomes` — optional biome list.

If an input is not connected, the source preset or Terrano default is used.

## Settings nodes

Settings nodes mirror preset subsystems:

- continents, coasts, oceans and spawn;
- terrain regions, weights, height and width;
- temperature, moisture, biome size and warping;
- rivers, lakes and wetlands;
- peaks and vertical profile;
- aquifers;
- erosion and smoothing;
- surface decorators;
- biome and structure rules.

For exact field names, ranges and defaults, use [PRESET_REFERENCE.md](PRESET_REFERENCE.md).

## Fields and terrain

Terrain is built from fields. Available operations include:

- noise, including OpenSimplex2;
- `remap`;
- `curve` (monotone curve);
- `smooth_min` / `smooth_max`;
- `mask_mix` and masked transforms;
- `warp`;
- `erosion_filter` with a field output and a separate ridge output.

### Terrain layers

1. Connect a field to **Terrain layer** (`terrain_layer`).
2. Optionally add **Terrain type** (`terrain_type`).
3. Combine layers with **Terrain merge** (`terrain_merge`).
4. Connect the result to **World → landforms**.

A terrain type inherits a supported base category (plains, hills, mountains, and so on). It does not create a biome by itself.

Custom terrain name rules:

- lowercase Latin letters, digits and `_`;
- 2 to 32 characters;
- not a built-in name;
- must not contain `torridonian` or `volcano`.

## Masks

There are two different mask types.

### Field masks

Used inside the terrain graph: restrict a transform, blend fields or control strength.

### Surface masks

Read real world data when choosing materials or tree density:

- height;
- slope;
- terrain type;
- temperature and moisture;
- river or coast proximity;
- erosion and sediment;
- noise.

Surface masks connect to material, surface-layer and tree-density nodes. Do not confuse them with field masks: their port types differ.

Available nodes include `mask_slope`, `mask_terrain`, `mask_climate`, `mask_noise`, `mask_combine` and `mask_invert`.

## Biomes

### Create a new biome

Use **Biome recipe** or **Copy biome**. The new biome gets a `terrano_user:*` ID.

You can configure:

- climate;
- colors;
- features by decoration stage;
- vegetation;
- surface materials;
- tree density by mask.

### Edit an existing biome

1. Add **Edit existing biome** (`terrano:edit_biome`).
2. Choose a registered ID, such as `minecraft:forest`.
3. Edit climate, colors or features.
4. Optionally connect vegetation, material or masked surface-layer nodes.
5. Feed the recipe through **World biome list** into **World → biomes**.
6. Apply both screens and create the world.

The ID is preserved. The override is written into the new world's datapack and does not change other saves.

**Copy biome** instead creates a new `terrano_user:*` ID. A visual/material-only edit does not by itself reroute a native biome.

### Vegetation and materials

- Vegetation mixtures select weighted resources. A 70/30 setting is a selection weight, not a guarantee that exactly 70% of visible trees will grow.
- Materials target natural surface blocks.
- Height, slope, climate and other masks control surface layers and tree density.
- Surface layers apply in connection order; verify in a real chunk, not only in the preview.

### Biome datapack

A world with graph biomes keeps its generated datapack inside the save. Copy it with the world. For a dedicated server, create and verify the world on a client, then transfer the complete save including datapacks.

A standalone exported graph file **does not contain** the generated biome data stored in the save.

## Previews

The dock offers:

- **3D**;
- **Relief**;
- **Height**;
- **Slope**;
- **A/B**.

Source **Node** shows the selected field or layer. Source **World** samples the assembled Terrano terrain. Node thumbnails help compare fields quickly.

3D controls:

- drag to orbit;
- right-drag to pan;
- wheel to zoom;
- Shift+wheel to change the sampled extent;
- double-click to reset the view.

Seed and extent controls allow repeatable comparisons. The dock can be collapsed or resized.

**Preview colors** (`preview_colors`) changes only palette, snow and water display. The height field passes through unchanged. Real biome colors are edited in a biome recipe.

Even the **World** preview is an illustration, not a simulation of exact surface blocks, caves, trees or structures.

## Controls

| Action | Control |
|---|---|
| Move a node | Drag |
| Pan the canvas | Empty space, middle or right mouse button |
| Zoom the canvas | Wheel around the pointer |
| Select multiple nodes | Ctrl+click |
| Connect | Click an output, then a compatible input |
| Disconnect | Right-click an input |
| Cancel a connection | Esc |
| Search nodes | Ctrl+F |
| Undo | Ctrl+Z |
| Redo | Ctrl+Y or Ctrl+Shift+Z |
| Delete a node | Delete |

## Groups, library and drafts

**Project / library** allows you to:

- group nodes;
- select a whole group;
- import and export a complete recipe;
- save a selected subgraph;
- insert an independent subgraph copy;
- restore a disk draft;
- open the library folder.

An inserted subgraph is an independent copy, not a live link to a file. Undo history is bounded, so save important variants as named files.

Terrano workspace:

```text
config/nodalith/terrano/
├── library/*.nodalith.json
└── drafts/*.nodalith.json
```

These are graph documents, not complete Terrano presets.

## Validate and apply

1. Press **Validate**. It checks required inputs, port types, cycles and known parameters.
2. Fix any errors.
3. Press **Apply** in the editor.
4. Press **Apply** in the preset chooser.
5. Create the world.

Terrano also validates the complete world recipe before it can be applied.

## Files and safety

- A graph preset contains only `settings.nodalith_graph`.
- Parallel legacy `world`, `terrain`, `rivers` sections beside the graph are rejected.
- Exporting the library does not change an existing world.
- Importing replaces the editor draft after confirmation.
- World-generation settings are captured when the world is created.
- Drafts and library files are not a world backup. Back up the save normally.

## Common mistakes

| Problem | Cause | Fix |
|---|---|---|
| Graph does not open | Nodalith is not installed | Install Nodalith for the same loader |
| Graph does not apply | A required **World** input is missing | Check inputs and press Validate |
| A connection is rejected | Incompatible port types | Use the correct port or a converter node |
| A node has no effect | It is not connected to the final output | Connect it through to **World** |
| Preview differs from a chunk | The preview does not simulate blocks, caves or decorations | Verify in a new world |
| A biome does not appear | **World biome list** is not connected or the save's biome data is missing | Check the connection and keep the save's generated datapack |
| World colors did not change | Preview colors were used | Edit colors in the biome recipe |
