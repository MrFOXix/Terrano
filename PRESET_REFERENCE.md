# Terrano Preset and Datapack Reference

**English** · [Русский](ru/PRESET_REFERENCE.md) · [Main wiki](WIKI.md)

This reference covers Terrano 1.6.0: node-graph recipes, immutable
per-world **preset settings** and reloadable **datapack worldgen resources**.
Each group is collapsible: select its arrow to open only the part you are
editing.

## Quick navigation

- [Preset or datapack?](#choose-format)
- [Preset file format](#file-format)
- [Nodalith graph settings](#graph-settings)
- [Datapack format and installation](#datapack-format)
- [World and continents](#world-settings)
- [Climate and biome regions](#climate-settings)
- [Terrain](#terrain-settings)
- [Rivers, lakes, and wetlands](#river-settings)
- [Erosion and smoothing](#filter-settings)
- [Modern vertical profile and aquifers](#vertical-settings)
- [Features and decorators](#misc-settings)
- [Per-biome selection and compatibility](#biome-compatibility-settings)
- [Structures](#structure-settings)
- [Experimental mode switches](#experimental-settings)
- [Datapack terrain formulas](#datapack-terrain-formulas)
- [Datapack biomes and tags](#datapack-biomes)
- [Datapack features and NBT templates](#datapack-features)
- [Datapack structures and placement overrides](#datapack-structures)
- [Loading order and world safety](#datapack-safety)
- [Legacy compatibility fields](#legacy-settings)
- [Complete examples](#examples)

## Before editing

- For generator values, begin with a copy of the built-in preset closest to the
  intended result. For registry content, begin with a small datapack that uses
  its own namespace.
- Change a few related values at a time and compare them with the same preview
  seed. A preview shows the broad surface and climate, not exact caves,
  structures, trees, or blocks.
- Keep a backup of the last good JSON. The editor validates JSON syntax but
  cannot prove that an extreme combination will look good or generate safely.
- Paths and names are case-sensitive. Enum values shown in uppercase should
  remain uppercase.
- A missing field uses Terrano's default. A partial `settings` object is valid.
- Ranges below are the intended ranges declared by the terrain engine. Direct
  JSON editing can bypass some UI limits; values outside them are unsupported.
- Settings are copied into the world when it is created. Editing the source
  file later affects neither saved chunks nor future chunks in that world.
- Datapacks are different: their registries, tags, features, and terrain
  formulas are loaded again with the world. Changing one can alter newly
  generated chunks, and removing registry entries can prevent a save from
  loading.

<a id="choose-format"></a>
<details>
<summary><strong>Preset or datapack?</strong></summary>

| Goal | Use | Why |
|---|---|---|
| Change continent size, climate, river width, erosion, aquifers, decorators, biome weights, or structure spacing for one world | Preset | These are saved into the Terrano generator snapshot when the world is created. |
| Add or reshape a terrain variant | Nodalith terrain layers, or a datapack terrain formula | Graph layers belong to the world recipe; datapack formulas are entries in `terrano:terrain_formula`. |
| Edit an existing biome only in a new world | Graph **Edit existing biome** recipe | World creation writes the change into that save without changing other worlds. |
| Add a biome or make a datapack/mod biome available to Terrano | Datapack tags, then optionally preset `biome_compatibility` | The datapack supplies the biome; the preset controls how that biome is selected in one world. |
| Add ores, trees, plants, spawns, or stone formations | Datapack configured/placed features and NeoForge biome modifiers | These belong to Minecraft's normal world generation data. |
| Add or replace an NBT tree/mushroom model | Datapack structure NBT plus a configured/placed feature | Terrano loads these templates automatically. |
| Add a structure or change its global definition | Datapack structure/template-pool/structure-set data | The structure definition must exist before a preset can change its placement. |
| Enable/disable a structure set or change its spacing only in this Terrano world | Preset `structures` | The preset changes placement only in this world without changing other worlds. |

A datapack **cannot add a button to Terrano's preset chooser**. Distributable
presets remain normal files in `config/terrano/presets/`; a server pack and its
matching preset therefore need to be distributed as two files when both are
required. Files placed at `data/<namespace>/presets/` are not runtime presets.

</details>

<a id="file-format"></a>
<details>
<summary><strong>Preset file format</strong></summary>

Local presets belong in `config/terrano/presets/*.json` and use this envelope:

```json
{
  "format_version": 1,
  "display_name": "My preset",
  "description": "A short explanation of the profile.",
  "settings": {}
}
```

| Field | Required | Meaning |
|---|---:|---|
| `format_version` | Yes | Preset format. Terrano 1.x.x expects `1`. |
| `display_name` | No | Name displayed in the chooser. The file name is used as a fallback. |
| `description` | No | Player-facing explanation displayed with the preset. |
| `settings` | Yes | JSON object containing all world-generation options below. |

A file called `my_mountains.json` receives the ID `local:my_mountains`.
`settings` is a complete source of settings, not a patch over the preset named
elsewhere in dedicated-server `generator-settings`.

</details>

<a id="graph-settings"></a>
<details>
<summary><strong><code>nodalith_graph</code> — node-based world recipes</strong></summary>

The outer preset envelope still uses `format_version: 1`. Its `settings`
object must contain **only** `nodalith_graph` when a graph is used.
Parallel `world`, `terrain`, `rivers` or other legacy settings are rejected
rather than merged into a second source of truth.

Export a complete recipe through **Project / library**. The exported
`*.nodalith.json` file is the graph document itself, not a preset envelope:
place its JSON object under `settings.nodalith_graph` when preparing a
distributable preset. Do not put a graph document directly in the
`config/terrano/presets` directory without the outer envelope.

| Graph field | Meaning |
|---|---|
| `format` | Graph document version, currently `1`; distinct from the outer preset format. |
| `output` | Local ID of the final node. Terrano requires this node to be `terrano:world`. |
| `nodes` | Nodes with `id`, `type`, `version`, deterministic `salt`, `parameters` and canvas `position` (`x`, `y`). |
| `connections` | Edges with `source`, `output`, `target` and `input` port names. |
| `groups` | Optional editor groups with `id`, `name` and member node IDs. |

The graph is bounded to 2,048 nodes, 8,192 connections and 4,194,304 JSON
characters. The editor rejects duplicate keys, malformed document fields and
invalid known parameter values. Incomplete drafts can be saved, but an applied
world recipe must pass validation and apply successfully. Only the final output's
upstream nodes affect the result; node positions and inactive nodes do not.

The editor imports ordinary preset settings and keeps unsupported data when
you open an older recipe. The tables below describe the same settings used by
the world recipe; do not add them as a second object beside `nodalith_graph`.

Important node families:

| Family | Purpose |
|---|---|
| Geography, climate, rivers, vertical profile, filters, decorators and rules | Connected subsystem settings feeding the World node. |
| Noise, remap, curve, smooth min/max, masked transforms | Deterministic relief fields. |
| `terrano:erosion_filter` | Local field erosion with a separate ridge output; not the regional stream-power solver. |
| Terrain layer / merge, `terrano:terrain_type` | Weighted landform fields and custom terrain categories based on supported native categories. |
| Biome recipe / copy / `terrano:edit_biome` | New `terrano_user:*` biomes or world-local overrides of registered IDs. |
| Vegetation and surface materials | Weighted resource choices and natural surface block treatment. |
| Surface masks / surface layer / tree density | Height, slope, terrain, climate and noise masks evaluated for surface routing. These are not relief-field mask ports. |
| `terrano:preview_colors` | Preview-only palette, snow line and water display; does not change its input field or real biome colors. |

For custom or edited biomes, the create-world UI materializes registry data in
a world-local datapack. Keep the pack with the save; for a dedicated server,
transfer the complete created world. Merely selecting the graph JSON does not
replace missing registry resources.

See the [node editor workflow](GRAPH_EDITOR.md).

</details>

<a id="datapack-format"></a>
<details>
<summary><strong>Datapack format and installation</strong></summary>

Terrano accepts ordinary Minecraft 1.21.1 server-data packs. For this exact
Minecraft version, use `pack_format: 48`:

```json
{
  "pack": {
    "pack_format": 48,
    "description": "My Terrano worldgen additions"
  }
}
```

A folder or ZIP can be installed in either location:

| Location | Scope |
|---|---|
| `<world>/datapacks/` | Only that save. This is the safest choice for a world-specific pack and lets Minecraft record it in the save's enabled-pack list. |
| `config/terrano/datapacks/` | Discovered by Terrano as a global server-data pack source for every world in that game/server installation. Useful for modpacks and dedicated servers. |

Terrano creates `config/terrano/datapacks/` on first start. Each direct child
must itself be a datapack folder or ZIP containing `pack.mcmeta`; do not put an
extra wrapper directory around it.

```text
config/terrano/datapacks/my_terrano_pack/
├── pack.mcmeta
└── data/
    ├── mypack/
    │   ├── terrano/terrain_formula/
    │   ├── worldgen/biome/
    │   ├── worldgen/configured_feature/
    │   ├── worldgen/placed_feature/
    │   ├── neoforge/biome_modifier/
    │   ├── tags/worldgen/biome/
    │   └── structure/
    └── terrano/
        └── tags/worldgen/biome/
```

Use a lowercase namespace such as `mypack` for new entries. Write into the
`terrano` namespace only when intentionally extending a Terrano tag or
overriding an existing Terrano resource. Standard datapack priority rules
apply when two packs define the same resource ID.

After installation, check `/datapack list` and `latest.log`. A normal `/reload`
is useful for JSON development, but worldgen registries and generator contexts
are safest after a complete game/server restart. Create a new test world for
terrain, biome, noise-settings, or structure-registry changes.

</details>

<a id="world-settings"></a>
<details>
<summary><strong><code>world</code> — continents, coast bands, and spawn</strong></summary>

### `world.continent`

| Field | Default | Intended range / values | Effect |
|---|---:|---|---|
| `continentType` | `CELLULAR` with the 1.4 terrain system | `CELLULAR`, `MULTI`, `SINGLE`, `MULTI_IMPROVED`, `EXPERIMENTAL` | Chooses the continent algorithm when the modern terrain switch is off. `CELLULAR` is the TerraForged 0.3-style land-plate layout; `SINGLE`, `MULTI`, and `MULTI_IMPROVED` are the classic 0.2 layouts. `EXPERIMENTAL` is inherited and is not recommended. While `experimental.terrain_overhaul` is `true`, Terrano deliberately forces `CELLULAR`. |
| `continentShape` | `EUCLIDEAN` | `EUCLIDEAN`, `MANHATTAN`, `NATURAL` | Changes the distance formula used to form classic continent cells. It is most relevant to `MULTI` and `SINGLE`. |
| `continentScale` | `3000` | `100`–`10000` | Approximate scale of classic continent layouts. It is not the cell size of the modern `CELLULAR` layout. |
| `continentCellScale` | `400` | `100`–`2000` | Base cell scale of the `CELLULAR` layout. Higher values make the underlying land plates and their coast arcs broader. |
| `continentLandThreshold` | `0.525` | `0.35`–`0.7` | Cellular land/ocean cutoff. Lower values admit more land cells; higher values leave more ocean. |
| `continentCellFalloff` | `1.0` | `0.25`–`2.5` | Width/curve of the blend between neighboring cellular land and ocean cells. Extreme values can make coasts abrupt or overly soft. |
| `continentBaseHeight` | `64` | `0`–`128` | Maximum inland uplift, in legacy-profile blocks, applied across cellular continents before local terrain formulas. |
| `continentJitter` | `0.7` | `0.5`–`1.0` | Offsets continent centers away from a regular underlying grid. Higher values make placement less uniform. |
| `continentSkipping` | `0.25` | `0.0`–`1.0` | `MULTI_IMPROVED` only. Skips more candidate continents as the value rises, leaving larger open oceans. |
| `continentSizeVariance` | `0.25` | `0.0`–`0.75` | `MULTI_IMPROVED` only. Increases the difference between small and large continents. |
| `continentNoiseOctaves` | `5` | `1`–`5` | `MULTI_IMPROVED` only. Number of detail layers used to distort continent edges. More layers add detail and cost. |
| `continentNoiseGain` | `0.26` | `0.0`–`0.5` | `MULTI_IMPROVED` only. Contribution retained by each added continent-noise layer. |
| `continentNoiseLacunarity` | `4.33` | `1.0`–`10.0` | `MULTI_IMPROVED` only. Frequency multiplier between continent-noise layers. |

The four `continentCell...` fields are the active continent controls in the
default 1.4 mode. The classic `continentScale`, skipping, variance, and noise
fields remain useful when `experimental.terrain_overhaul` is disabled.

### `world.controlPoints`

These values are ordered markers in Terrano's normalized continent signal.
Keep them in this order:

```text
deepOcean ≤ shallowOcean ≤ beach ≤ coast ≤ inland
```

Every marker has an intended range of `0.0`–`1.0`. The space between adjacent
markers controls how broad or gradual that transition is.

| Field | Default | Effect |
|---|---:|---|
| `deepOcean` | `0.1` | Point above which deep ocean begins transitioning toward shallow ocean. |
| `shallowOcean` | `0.25` | Point above which shallow ocean begins transitioning into coastal terrain. |
| `beach` | `0.327` | Controls how much of the coastal band can be assigned to beach biomes. |
| `coast` | `0.448` | Defines the main coastal region and the ocean-to-land boundary used by several terrain and biome rules. |
| `inland` | `0.502` | End of the broad coast-to-inland transition. |

Very narrow gaps can produce abrupt shores. Reordering the markers can create
broken or inverted ocean bands.

### `world.properties`

| Field | Default | Values | Effect in Terrano 1.x.x |
|---|---:|---|---|
| `spawnType` | `CONTINENT_CENTER` | `CONTINENT_CENTER`, `WORLD_ORIGIN` | Chooses whether safe-spawn searching begins near the closest continent center or near X=0, Z=0. Unsafe water, coast, wetland, and steep candidates are still rejected. |
| `worldHeight` | `256` | Compatibility field | The legacy engine profile is deliberately forced to 256. Changing this JSON value has no effect. |
| `seaLevel` | `63` | Compatibility field | Terrano's modern sea level is deliberately fixed at Y=63. Changing this JSON value has no effect. |

</details>

<a id="climate-settings"></a>
<details>
<summary><strong><code>climate</code> — temperature, moisture, and biome shape</strong></summary>

### `climate.temperature` and `climate.moisture`

Both objects use the same fields, but their defaults differ.

| Field | Temperature default | Moisture default | Intended range | Effect |
|---|---:|---:|---|---|
| `seedOffset` | `0` | `0` | Any integer | Moves only this climate layer to a different deterministic pattern without changing the world seed. |
| `scale` | `6` | `6` | `1`–`20` | Horizontal size of climate regions. Larger values generally create broader temperature or moisture zones. |
| `falloff` | `2` | `1` | `1`–`10` | Shapes the transition away from climate extremes. Higher values emphasize middle values and make the extreme bands narrower. |
| `min` | `0.0` | `0.0` | `0.0`–`1.0` | Lowest climate value allowed after generation. Raising it removes the coldest or driest results. |
| `max` | `0.98` | `1.0` | `0.0`–`1.0` | Highest climate value allowed. Lowering it removes the hottest or wettest results. Keep `min ≤ max`. |
| `bias` | `0.05` | `0.0` | `-1.0`–`1.0` | Shifts the distribution. Positive values favor warmer/wetter climates; negative values favor colder/drier climates. |

### `climate.biomeShape`

| Field | Default | Intended range | Effect |
|---|---:|---|---|
| `biomeSize` | `225` | `50`–`2000` | Approximate size of an individual biome region. Larger values make each biome continue farther. |
| `macroNoiseSize` | `8` | `1`–`20` | Groups neighboring biome regions into broad climate families, such as extended dry areas. |
| `biomeWarpScale` | `150` | `1`–`500` | Horizontal scale of the noise that bends biome borders. Larger values create broader bends. |
| `biomeWarpStrength` | `80` | `1`–`500` | Distance by which the biome-region layout can be distorted. High values make borders less regular but can produce thin fragments. |

### `climate.biomeEdgeShape`

This object controls the secondary noise used near biome-region edges.

| Field | Default | Intended range / values | Effect |
|---|---:|---|---|
| `type` | `SIMPLEX` | Noise type | Algorithm used for edge distortion. Built-in presets use `SIMPLEX` or `PERLIN2`, which are the safest choices. Accepted engine names are `BILLOW`, `CELL`, `CELL_EDGE`, `CONST`, `CUBIC`, `PERLIN`, `PERLIN2`, `RIDGE`, `SIMPLEX`, `SIMPLEX2`, `SIMPLEX_RIDGE`, `SIN`, and `RAND`. |
| `scale` | `24` | `1`–`500` | Horizontal size of edge-noise details. |
| `octaves` | `2` | `1`–`5` | Number of edge-noise detail layers. |
| `gain` | `0.5` | `0.0`–`5.5` | Strength retained by each later octave. |
| `lacunarity` | `2.65` | `0.0`–`10.5` | Frequency multiplier between octaves. |
| `strength` | `14` | `1`–`500` | Maximum offset applied near a biome boundary. |

Unusual noise types can produce harsh or nearly uniform edges. Test them on a
copy rather than an established server preset.

</details>

<a id="terrain-settings"></a>
<details>
<summary><strong><code>terrain</code> — region layout and landform geometry</strong></summary>

### `terrain.general`

| Field | Default | Intended range | Effect |
|---|---:|---|---|
| `terrainSeedOffset` | `0` | Any integer | Selects another deterministic distribution of terrain types without changing the main world seed. |
| `terrainRegionSize` | `1200` | `125`–`5000` | Size of regions in which Terrano chooses and blends landform types. Larger values make a terrain style continue farther. |
| `terrainRegionJitter` | `0.8` | `0.0`–`1.0` | Offsets Terrain Blender region centers away from a visible regular grid. `0` is regular; higher values make region placement more organic. |
| `terrainRegionBlend` | `0.4` | `0.05`–`1.0` | Width of the transition between neighboring datapack terrain formulas. Higher values mix forms across broader bands. |
| `naturalTerrainTransitions` | `true` for new presets | Boolean | Broader foothill transitions with smooth shoulders and a seam-safe neighborhood. Keeps distinct terrain interiors. Only affects the modern Terrain Blender. Missing in a saved world snapshot means `false`. |
| `globalVerticalScale` | `0.98` | `0.01`–`1.0` | Vertical multiplier used by most classic TerraForged landforms, including plains, hills, plateaus, mountains, and Dolomites. It does not automatically scale a formula built entirely from raw noise; use that formula's `vertical_scale` for such terrain. |
| `globalHorizontalScale` | `1.0` | `0.01`–`5.0` | Overall horizontal stretch. Higher values broaden landforms; lower values compress them. |
| `fancyMountains` | `true` | Boolean | Adds extra ridge and erosion processing to mountain shapes. Disabling it is faster and produces simpler mountains. |

Terrano has ten configurable terrain groups. Their default weights are:

| Object | Default `weight` | General character |
|---|---:|---|
| `terrain.steppe` | `1.0` | Low, open, gently broken land. |
| `terrain.plains` | `2.0` | Broad rolling plains. |
| `terrain.hills` | `2.0` | Rounded and rough hill regions. |
| `terrain.dales` | `1.5` | Valleys and softly divided uplands. |
| `terrain.plateau` | `1.5` | Elevated, stepped tablelands. |
| `terrain.badlands` | `1.0` | Eroded and terraced badlands geometry. |
| `terrain.torridonian` | `2.0` | Layered, rugged highland terrain. |
| `terrain.mountains` | `2.5` | Mountain ranges and high peaks. |
| `terrain.islands` | `0.65` (legacy) | Inactive since 1.6.0. Retained data does not restore the removed ocean-island elevation overlay. |
| `terrain.volcano` | `5.0` | Isolated volcanic landforms. |

Every one of those objects accepts the same four fields:

| Field | Default | Intended range | Effect |
|---|---:|---|---|
| `weight` | See table above | `0.0`–`10.0` | Relative chance for this landform. `0` is the safe way to remove it; weights are compared with one another rather than acting as percentages. |
| `baseScale` | `1.0` | `0.0`–`2.0` | Scales that landform's base elevation above the common ground level. |
| `verticalScale` | `1.0` | `0.0`–`10.0` | Stretches or compresses the landform vertically. Very high values can reach the world ceiling. |
| `horizontalScale` | `1.0` | `0.0`–`10.0` | Stretches or compresses its internal shapes horizontally. Prefer a positive value; use `weight: 0` instead of a zero scale when disabling a type. |

Weights control frequency, while scales control geometry. Increasing mountain
weight does not by itself make each mountain taller; use its `verticalScale`
for height and `horizontalScale` for width.

There are two important modes:

- With `experimental.terrain_overhaul: true` (the default), non-volcanic
  terrain variants start with the datapack terrain-formula registry. Preset
  terrain-group weights and base/vertical/horizontal scales are then applied
  to the matching formulas; `1.0` scales leave their geometry unchanged.
  Global horizontal scale, region size/jitter/blend and `terrain.volcano` remain relevant.
  `globalVerticalScale` still affects formula nodes that reuse classic landforms;
  raw-noise formulas are controlled by their own `vertical_scale`.
- With it set to `false`, Terrano uses the classic 0.2 selector and the nine
  continental landform objects above directly.

Connected graph landform layers supply their own terrain set. To alter one
specific datapack variant rather than its whole group, override its formula.
Terrano's former ocean-island overlay is removed in both settings paths;
continent profiles control ocean geometry, and island features from other
mods are unaffected.

</details>

<a id="river-settings"></a>
<details>
<summary><strong><code>rivers</code> — river networks, lakes, and wetlands</strong></summary>

### River network

| Field | Default | Intended range | Effect |
|---|---:|---|---|
| `rivers.plateLocalNetwork` | `true` | `true` / `false` | Routes sources and confluences over Terrano's pre-river terrain. Set to `false` to restore the TerraForged 0.2 radial river layout. |
| `rivers.plateLocalGridSize` | `97` | `25`–`193` | Minimum drainage-grid detail. Automatic sizing targets 128-block spacing with a 193-point cap. Very large plates can exceed the target spacing. Higher detail increases first-generation cost. |
| `rivers.plateLocalSourceSpacing` | `650` | `128`–`2000` | Minimum block distance between selected headwaters; grid resolution sets a lower bound. |
| `rivers.plateLocalSourceHeight` | `12` | `0`–`96` | Minimum elevation above sea level for selected sources. |
| `rivers.plateLocalStreamPower` | `false` | Boolean | Enables regional stream-power incision and hillslope diffusion; requires plate-local rivers. Missing flags preserve the previous terrain path. |
| `rivers.streamPowerStrength` | `0.75` | `0.0`–`1.0` | Fluvial incision strength; `0` disables incision, not separately enabled diffusion. |
| `rivers.streamPowerIterations` | `16` | `1`–`32` | Number of regional incision/diffusion steps, not per-chunk droplet passes. |
| `rivers.hillslopeDiffusion` | `0.08` | `0.0`–`1.0` | Hillslope diffusivity; `0` disables diffusion. |
| `rivers.streamPowerMaxDepth` | `48` | `0`–`96` blocks | Maximum macro-erosion lowering before normal river/lake carving; `0` disables its terrain correction. |
| `rivers.seedOffset` | `0` | Any integer | Selects another deterministic river layout for the same world seed. |
| `rivers.riverCount` | `8` | `0`–`30` | Target number of main rivers per continent. `0` disables generated river networks. |

The experimental `plateLocalTributaries` and `tributaryHierarchy` options
have been removed and no longer affect generation, even if an older snapshot
still contains them. The original river algorithm is used. Existing chunks
are not rewritten, so boundaries with chunks generated by the experimental
version may be visible. Lake-bed and outlet repairs remain enabled for
plate-local generation, including new chunks in old worlds.

`rivers.mainRivers` and `rivers.branchRivers` use the same fields:

| Field | Main default | Branch default | Intended range | Effect |
|---|---:|---:|---|---|
| `bedDepth` | `5` | `4` | `1`–`10` | Depth cut into the river bed. |
| `minBankHeight` | `2` | `1` | `0`–`10` | Minimum bank height used along the river. |
| `maxBankHeight` | `6` | `4` | `1`–`10` | Maximum bank height. Keep it at or above `minBankHeight`. |
| `bedWidth` | `8` | `5` | `1`–`20` | Width of the central river bed. |
| `bankWidth` | `20` | `14` | `1`–`50` | Width of the surrounding bank transition. |
| `fade` | `0.75` | `0.975` | `0.0`–`1.0` | Amount by which a river tapers along its course. |

Stream-power controls are dormant until enabled. They operate on the regional
river grid and can increase the first build cost for a plate. They are separate
from `filters.erosion` and the graph's local `erosion_filter` node.

### `rivers.lakes`

| Field | Default | Intended range | Effect |
|---|---:|---|---|
| `chance` | `0.3` | `0.0`–`1.0` | Chance that an eligible river segment forms a lake. |
| `minStartDistance` | `0.0` | `0.0`–`1.0` | Earliest normalized position along a river at which a lake may begin. |
| `maxStartDistance` | `0.03` | `0.0`–`1.0` | Latest normalized starting position. Keep it at or above `minStartDistance`. |
| `depth` | `10` | `1`–`20` | Maximum lake depth. |
| `sizeMin` | `75` | `10`–`100` | Minimum lake size. |
| `sizeMax` | `150` | `50`–`500` | Maximum lake size. Keep it at or above `sizeMin`. |
| `minBankHeight` | `2` | `1`–`10` | Minimum height of land around the lake. |
| `maxBankHeight` | `10` | `1`–`10` | Maximum bank height. Keep it at or above `minBankHeight`. |

### `rivers.wetlands`

| Field | Default | Intended range | Effect |
|---|---:|---|---|
| `chance` | `0.6` | `0.0`–`1.0` | Chance that an eligible part of a river system becomes wetland terrain. |
| `sizeMin` | `175` | `50`–`500` | Minimum wetland size. |
| `sizeMax` | `225` | `50`–`500` | Maximum wetland size. Keep it at or above `sizeMin`. |

</details>

<a id="filter-settings"></a>
<details>
<summary><strong><code>filters</code> — hydraulic erosion and smoothing</strong></summary>

### `filters.erosion`

| Field | Default | Intended range | Effect |
|---|---:|---|---|
| `dropletsPerChunk` | `135` | `10`–`250` | Average simulated erosion droplets per chunk. This is the strongest erosion-quality and generation-cost control. |
| `dropletLifetime` | `12` | `1`–`32` | Maximum simulation steps for one droplet. Higher values let erosion travel farther and cost more. |
| `dropletVolume` | `0.7` | `0.0`–`1.0` | Initial water volume carried by each simulated droplet. |
| `dropletVelocity` | `0.7` | `0.1`–`1.0` | Initial droplet speed. |
| `erosionRate` | `0.5` | `0.0`–`1.0` | Rate at which terrain material is removed. |
| `depositeRate` | `0.5` | `0.0`–`1.0` | Rate at which carried material is deposited. The spelling `depositeRate` is intentional and must not be corrected in JSON. |

### `filters.smoothing`

| Field | Default | Intended range | Effect |
|---|---:|---|---|
| `iterations` | `1` | `0`–`5` | Number of smoothing passes. `0` disables the optional smoothing pass. |
| `smoothingRadius` | `1.8` | `0.0`–`5.0` | Radius sampled by each pass. |
| `smoothingRate` | `0.9` | `0.0`–`1.0` | Strength with which the smoothed result replaces the original. |

Erosion and smoothing affect neighboring columns, so they should be compared
on a fixed seed and over more than one preview region.

</details>

<a id="vertical-settings"></a>
<details>
<summary><strong><code>vertical_profile</code> — modern height limits, peaks, caves, and aquifers</strong></summary>

Terrano adds this object automatically when loading or importing a preset.
Some fields describe the fixed 1.21.1 profile and are retained for snapshot
clarity; three fields are currently adjustable.

| Field | Default | Status | Effect |
|---|---:|---|---|
| `min_y` | `-64` | Fixed metadata | Records the modern minimum build height. Terrano 1.x.x does not allow a preset to change it. |
| `max_y` | `319` | Fixed metadata | Records the modern maximum block Y. It is not adjustable by preset. |
| `sea_level` | `63` | Fixed metadata | Records the fixed sea level. It is not adjustable by preset. |
| `preserve_legacy_profile` | `true` | Fixed metadata | Records that the original TerraForged 0…255 height profile is preserved before high-peak extension. Other values are currently ignored. |
| `peak_extension` | `64` | Active, clamped `0`–`64` | Extends the upper part of mountain, volcano, and Torridonian terrain above the historical profile. `0` disables the added height; `64` permits peaks up to Y=319. |
| `cave_mode` | `terrano_balanced` | `terrano_balanced` or `vanilla_1_21` | Selects the aquifer source profile. `terrano_balanced` creates bounded local water-bearing layers and is the 1.3 default. `vanilla_1_21` retains the earlier Terrano 1.0–1.2 behavior for an explicitly compatible preset. |
| `upper_aquifer_frequency` | `0.5` | Active, clamped `0.0`–`1.0` | Controls the availability of water-bearing regions. In the balanced mode, higher values permit more local basins; in the legacy mode, it controls upper-underground availability. It is not the percentage of all caves that will be flooded. |

Both modes leave Minecraft 1.21.1 responsible for cave density, cave geometry,
aquifer pressure barriers, and fluid updates. The balanced profile changes the
candidate groundwater tables rather than carving new caves, and preserves the
deep lava layer.

</details>

<a id="misc-settings"></a>
<details>
<summary><strong><code>miscellaneous</code> — biome blending, features, and surface decorators</strong></summary>

### Active fields

| Field | Default | Values | Effect |
|---|---:|---|---|
| `biomeBlendRadius` | `20` | Integer, clamped `0`–`64` | Sampling distance used by Terrano's narrow transition band between neighboring land biomes. `0` disables Terrano's biome-holder transition. This is separate from Minecraft's client-side Biome Blend video setting. |
| `moddedBiomeSize` | `1.0` | Decimal, clamped `1.0`–`4.0` | Horizontal size multiplier for compatible surface biomes supplied by other mods. It scales only external biome-routing coordinates, including the tag fallback; vanilla and Terrano biomes are unchanged. |
| `moddedBiomeFrequency` | `1.0` | Decimal, clamped `0.0`–`4.0` | Global selection-frequency multiplier for compatible external surface biomes. `0` suppresses them; `1` is neutral within the selected legacy/balanced routing algorithm. |
| `balancedModdedBiomes` | `true` in new built-ins; `false` when absent | Boolean | Weighted region selection with stable 64-bit ID salts and actual eligible native-slot populations. Prevents candidate starvation without forcing incompatible climates. Older snapshots retain the legacy path. |
| `strataDecorator` | `true` | Boolean | Enables Terrano's underground strata pass near the surface. |
| `erosionDecorator` | `true` | Boolean | Enables block-level eroded stone, coarse dirt, gravel, and sediment treatment after surface rules. This is separate from the heightmap erosion simulation in `filters.erosion`. |
| `naturalSnowDecorator` | `true` | Boolean | Enables Terrano's extra natural snow treatment on cold high terrain. |
| `naturalShoreDecorator` | `true` in new built-ins except Vanilla-ish; `false` when absent | Boolean | Adds climate-aware sand, gravel, clay and mud deposits on natural river/lake beds and low banks. Does not enable regional erosion. |
| `customBiomeFeatures` | `true` | Boolean | Allows Terrano contextual features, including its custom vegetation, in eligible biomes. Set to `false` to keep the terrain while disabling that feature layer. |
| `structureTerrainAdaptation` | `true` | Boolean | Shapes foundations and graded connecting paths for surface structures using standard terrain-adaptation metadata, jigsaw projections, junctions, and piece geometry. This supports compatible modded structures without an ID list. Underground and ocean structures are excluded. |
| `riverStructureProtection` | `true` | Boolean | Keeps active river channels open during surface-structure generation. Compact rigid jigsaw buildings that substantially overlap a river are replaced by another pool candidate when possible; terrain-matching roads, narrow bridge-like pieces, and underground structures remain eligible. |

### Preserved TerraForged fields that are not active in Terrano 1.x.x

The following names may appear in imported or built-in full snapshots. They
are preserved so old JSON can round-trip, but changing them has no effect in
the current generator:

| Field | Former purpose / modern behavior |
|---|---|
| `smoothLayerDecorator` | Former layer-decorator switch; modern surface processing does not read it. |
| `strataRegionSize` | Former strata-region scale; current strata uses its modern fixed implementation. |
| `oreCompatibleStoneOnly` | Former ore replacement rule; modern Minecraft ore tags and placed features decide compatibility. |
| `plainStoneErosion` | Former surface erosion material option; current erosion decorator does not read it. |
| `vanillaLakes` | Former vanilla lake switch; modern configured/placed features and biome modifiers control lakes. |
| `vanillaSprings` | Former spring switch; modern feature data controls springs. |
| `vanillaLavaLakes` | Former lava-lake switch; modern feature data controls lava lakes. |
| `vanillaLavaSprings` | Former lava-spring switch; modern feature data controls lava springs. |
| `mountainBiomeUsage` | Former biome weighting value; modern Terrano biome selection does not read it. |
| `volcanoBiomeUsage` | Former biome weighting value; modern Terrano biome selection does not read it. |

</details>

<a id="biome-compatibility-settings"></a>
<details>
<summary><strong><code>biome_compatibility</code> — per-biome selection rules</strong></summary>

This optional object is normally managed by the **Biome compatibility** screen
in the preset chooser or full editor. Each key is a complete vanilla, Terrano,
mod, or datapack biome ID. A string keeps the compact legacy form; an object can
also override climate and selection weight. Every rule is stored in the
world's immutable settings snapshot.

The same screen also exposes global **Mod size** and **Mod frequency** controls,
backed by `miscellaneous.moddedBiomeSize` and
`miscellaneous.moddedBiomeFrequency`. The sliders are shown only while a biome
from an external namespace is selected, but remain global preset controls.
They affect only compatible external surface biomes. Per-biome `weight` still
decides which compatible external candidate wins.

| Value | Effect |
|---|---|
| `auto` | Uses automatic tags, ID hints, temperature, and moisture. The editor normally removes an entry instead of writing `auto`. |
| `disabled` | Prevents Terrano from selecting this biome without removing its registry entry or the pack/mod that supplies it. |
| `deep_ocean`, `shallow_ocean`, `river`, `lake`, `beach`, `wetland` | Restricts the biome to the matching water or shoreline terrain. |
| `volcano`, `mountain` | Restricts the biome to the matching high-relief terrain. |
| `tropical_rainforest`, `savanna`, `desert`, `temperate_rainforest`, `temperate_forest`, `grassland`, `cold_steppe`, `steppe`, `taiga`, `tundra` | Assigns a land climate and vegetation category. |
| `cave` | Treats the entry as an underground cave biome. |

Unknown values safely fall back to `auto`. Rules only affect biomes that are
actually present in the current registry.

The advanced object form accepts:

| Field | Default | Range / values | Effect |
|---|---:|---|---|
| `category` | `auto` | Any string category listed above | Changes which Terrano terrain/climate slot may select the biome. Omit it to retain automatic classification. |
| `temperature` | Biome's detected value | `-2.0`–`2.0` | Climate temperature used for Terrano matching. This does not rewrite the biome JSON's precipitation, colors, or snow behavior. |
| `moisture` | Biome's detected downfall | `0.0`–`1.0` | Moisture used for Terrano matching. |
| `weight` | `1.0` | `0.0`–`4.0` | Relative chance among compatible candidates. `0` disables selection without removing the registry entry. |

Example using both forms:

```json
{
  "biome_compatibility": {
    "minecraft:plains": {
      "category": "grassland",
      "temperature": 0.62,
      "moisture": 0.45,
      "weight": 0.7
    },
    "terrano:stone_forest": "volcano",
    "mypack:misty_woods": {
      "category": "temperate_rainforest",
      "temperature": 0.52,
      "moisture": 0.9,
      "weight": 1.4
    },
    "examplemod:test_biome": "disabled"
  }
}
```

</details>

<a id="structure-settings"></a>
<details>
<summary><strong><code>structures</code> — world-local structure-set placement overrides</strong></summary>

Structure settings alter the local placement view used by this Terrano world;
they do not modify global registries. Keys must be **structure-set IDs**, not
individual structure IDs.

### `structures.stronghold`

| Field | Default | Accepted values | Effect |
|---|---:|---|---|
| `enabled` | `true` | Boolean | Enables or removes the stronghold structure set for this world. |
| `distance` | Registry value (`32` in vanilla) | Integer ≥ `1` | Base distance between concentric stronghold rings. |
| `spread` | Registry value (`3` in vanilla) | Integer ≥ `1` | Number spread around an early ring; internally limited so it cannot exceed a usable count. |
| `count` | Registry value (`128` in vanilla) | Integer ≥ `0` | Total number of stronghold positions. |

### `structures.structures.<namespace:structure_set>`

Any registered structure set can be assigned a boolean:

```json
{
  "structures": {
    "structures": {
      "minecraft:trial_chambers": false
    }
  }
}
```

`false` disables the set and `true` leaves its registry placement unchanged.
An object provides more control:

| Field | Default | Accepted values | Effect |
|---|---:|---|---|
| `enabled` | `true` | Boolean | Enables or disables this structure set. This also works for modded placement types. |
| `spacing` | Registry value | Integer ≥ `1` | Average grid spacing for a random-spread structure set. |
| `separation` | Registry value | Integer `0`…`spacing - 1` | Minimum separation between candidate regions. Values are clamped below `spacing`. |
| `salt` | Registry value | Any integer | Changes the deterministic positions without changing the world seed. |
| `spread_type` | Registry value | `LINEAR` or `TRIANGULAR` | Random-spread distribution inside a placement region. Case is accepted, but uppercase is clearest. |

For non-random modded placement types, `enabled` is honored and unknown
placement-specific fields are left untouched. Unknown structure-set IDs are
ignored until a matching registry entry exists.

Imported TerraForged singular IDs are automatically mapped to current vanilla
structure sets, including `village` → `villages`, `mansion` →
`woodland_mansions`, `monument` → `ocean_monuments`, `mineshaft` →
`mineshafts`, and the equivalent plural mappings for temples, huts, ruins,
portals, shipwrecks, outposts, igloos, and buried treasure.

</details>

<a id="experimental-settings"></a>
<details>
<summary><strong><code>experimental</code> — generator mode switches</strong></summary>

The name is retained for snapshot compatibility; both options are enabled by
default in Terrano 1.4 presets.

| Field | Default | Effect |
|---|---:|---|
| `terrain_overhaul` | `true` | Enables `CELLULAR` continents, Terrain Blender, and the datapack terrain-formula registry. `false` restores the classic TerraForged 0.2 continent/terrain selector and makes the old per-landform preset weights active again. This changes the terrain layout and should be chosen before creating a world. |
| `vegetation_v3` | `true` | Enables climate fitness, deterministic patch distribution, slope fitness, and water affinity in Terrano's contextual vegetation. `false` retains the simpler height/climate/range checks. It does not disable features; use `miscellaneous.customBiomeFeatures: false` for that. |

```json
{
  "experimental": {
    "terrain_overhaul": true,
    "vegetation_v3": true
  }
}
```

</details>

<a id="datapack-terrain-formulas"></a>
<details>
<summary><strong>Datapack terrain formulas</strong></summary>

Terrain formulas are entries in Terrano's dynamic registry
`terrano:terrain_formula`. They are active only while
`experimental.terrain_overhaul` is `true`.

New entry:

```text
data/mypack/terrano/terrain_formula/crags.json
```

Override a built-in entry, for example `terrano:mountains_1`:

```text
data/terrano/terrano/terrain_formula/mountains_1.json
```

Using your own namespace adds another weighted terrain variant. Reusing the
exact `terrano` namespace and path replaces the built-in registry entry and is
more likely to produce incompatibilities after a Terrano update.

### Entry fields

| Field | Default | Range / values | Effect |
|---|---:|---|---|
| `terrain` | Required | Existing or new lowercase terrain name | Type written into generated cells. A new name inherits behavior from `parent`. |
| `parent` | `flats` | Existing terrain name | Classification inherited by a new type. Prefer a stable parent: `flats`, `hills`, `plateau`, `badlands`, or `mountains`. |
| `weight` | `1.0` | `0.0`–`20.0` | Relative frequency in Terrain Blender. Zero removes the entry from selection. |
| `base_scale` | `1.0` | `0.0`–`4.0` | Scales the common land-base contribution for this variant. |
| `vertical_scale` | `1.0` | `0.0`–`12.0` | Scales the formula's vertical contribution. |
| `seed_offset` | `0` | Any integer | Gives this formula a deterministic noise stream without changing the world seed. |
| `formula` | Required | Formula node | Root operation that produces the terrain signal. Nesting is limited to 48 levels. |

### Formula operations

| Type | Main fields | Purpose |
|---|---|---|
| `constant` | `value` | Constant signal. |
| `legacy` | `name` | Reuses `steppe`, `plains`, `hills_1`, `hills_2`, `dales`, `plateau`, `badlands`, `torridonian`, `mountains_1`, `mountains_2`, `mountains_3`, `mountains_ridge_1`, or `mountains_ridge_2`. |
| `perlin`, `simplex`, `ridge`, `simplex_ridge`, `billow`, `cubic` | `scale` ≥ 1, `octaves` 1–12, `gain` 0–2, positive `lacunarity` | Seeded base noise sources. |
| `cell_edge` | `scale`, `edge` | Cellular edge signal. `edge` accepts `DISTANCE_2`, `DISTANCE_2_ADD`, `DISTANCE_2_SUB`, `DISTANCE_2_MUL`, or `DISTANCE_2_DIV`. |
| `dolomites` | Specialized shape, slope, and peak fields | Terrano's sharp Dolomite profile. Copy the bundled `dolomites.json` before tuning it. |
| `mountain_massif` | `scale`, `octaves`, `warp_scale`, `warp_strength`, `minimum`, `maximum`, `power`, `strength`, `asymmetry_scale`, `asymmetry_strength` | Broad warped mountain body with optional asymmetric slopes. |
| `add`, `subtract`, `multiply`, `min`, `max` | Formula objects `left`, `right` | Combines two signals. |
| `scale`, `bias`, `power`, `power_curve`, `alpha` | Formula object `input`, numeric `value` | Transforms one signal. `power` values must be positive and `alpha` is 0–1. |
| `clamp`, `map` | `input`, `min`, `max` with `min < max` | Restricts or remaps a signal. |
| `invert` | `input` | Inverts a signal. |
| `boost` | `input`, `iterations` 1–64 | Repeatedly emphasizes stronger portions. |
| `warp` | `input`, `scale`, `octaves`, `strength` | Spatially bends another signal. |
| `blend` | `selector`, `lower`, `upper`, `midpoint`, positive `range` | Blends two formulas using a third signal. |
| `steps` | `input`, `steps` 1–128, `slope_min`, `slope_max` | Produces stepped terrain. |
| `legacy_terrace` | `input`, `lower_curve`, `upper_curve`, `steps`, `blend_range` | Applies the TerraForged terrace curve. |

All numbers must be finite. Keep the final terrain signal near `0.0`–`1.0`
and explicitly use `clamp` after aggressive arithmetic; valid JSON can still
produce ceiling-high cliffs or nearly flat worlds.

Example additive mountain variant:

```json
{
  "terrain": "crags",
  "parent": "mountains",
  "weight": 0.8,
  "base_scale": 1.0,
  "vertical_scale": 1.1,
  "seed_offset": 9201,
  "formula": {
    "type": "max",
    "left": { "type": "legacy", "name": "mountains_2" },
    "right": {
      "type": "mountain_massif",
      "scale": 760,
      "warp_scale": 380,
      "warp_strength": 170,
      "power": 1.55,
      "strength": 0.27,
      "asymmetry_scale": 1350,
      "asymmetry_strength": 0.3
    }
  }
}
```

Terrano logs the number of loaded formulas. A malformed entry fails registry
loading rather than silently falling back. Formula changes affect newly
generated terrain and can create seams against old chunks.

</details>

<a id="datapack-biomes"></a>
<details>
<summary><strong>Datapack biomes and Terrano tags</strong></summary>

A custom biome remains a standard Minecraft 1.21.1 worldgen biome at:

```text
data/mypack/worldgen/biome/misty_woods.json
```

Terrano can select it only after it becomes an external Overworld candidate.
The direct public hook is:

```text
data/terrano/tags/worldgen/biome/external_overworld.json
```

```json
{
  "replace": false,
  "values": [
    "mypack:misty_woods"
  ]
}
```

Alternatively add the biome to standard `#minecraft:is_overworld` or
`#c:is_overworld`; Terrano's built-in external tag includes both. Use
`replace: false` so another pack's candidates are not erased.

Terrano classifies candidates by biome ID, temperature, downfall, and standard
Minecraft/NeoForge tags for oceans, deep oceans, rivers, beaches, mountains,
jungles, savannas, badlands, taigas, forests, caves, snow, and rarity. Accurate
tags give better automatic placement. Any detected biome can then be refined
per world with the preset's `biome_compatibility` category, temperature,
moisture, and weight.

Terrano-specific biome tags:

| Tag | Purpose |
|---|---|
| `terrano:external_overworld` | Public candidate list for external mod/datapack biomes. Terrano filters its own and vanilla entries out of this external list at runtime. |
| `terrano:has_nbt_templates` | Receives all built-in Terrano NBT tree/mushroom biome modifiers. Add a biome here only if that whole contextual vegetation family should be eligible. |
| `terrano:vanilla_has_nbt_templates` | Component of the previous tag containing supported vanilla land biomes. Extend it when a pack intentionally wants the same behavior as those vanilla biomes. |

The contextual placement filters still check temperature, moisture, height,
slope, and river distance, so membership in `has_nbt_templates` does not place
every tree everywhere. To add only one feature family, use your own biome tag
and biome modifier instead of adding the biome to the broad Terrano tag.

Do not use a datapack to remove required `minecraft:*` or `terrano:*` biomes
from a world that already references them. A missing dynamic-registry entry can
make the save fail to load.

</details>

<a id="datapack-features"></a>
<details>
<summary><strong>Datapack features, placement filters, and NBT templates</strong></summary>

Terrano supports ordinary configured/placed features and NeoForge biome
modifiers. This is the preferred way to add ores, plants, trees, disks,
springs, or spawns without replacing a complete biome JSON. Carver lists are
part of biome data and require an appropriate biome override.

```text
data/mypack/worldgen/configured_feature/...
data/mypack/worldgen/placed_feature/...
data/mypack/neoforge/biome_modifier/...
```

Example biome modifier:

```json
{
  "type": "neoforge:add_features",
  "biomes": "#mypack:ancient_oak_biomes",
  "features": "mypack:ancient_oak_placed",
  "step": "vegetal_decoration"
}
```

### Terrano placement modifiers

`terrano:fast_poisson_surface` creates deterministic, well-separated surface
points instead of clustered random attempts:

| Field | Default | Range | Effect |
|---|---:|---:|---|
| `radius` | `5` | `1`–`64` | Minimum spacing profile between candidate points. |
| `scale` | `0.12` | `0.005`–`0.5` | Sampling scale used by the Fast Poisson field. |
| `jitter` | `0.8` | `0.0`–`1.0` | Irregularity of points inside the underlying grid. |
| `salt` | `234523` | Any integer | Gives this feature an independent deterministic pattern. |

`terrano:context_filter` reads the Terrano terrain sample at each candidate:

| Fields | Defaults / range | Effect |
|---|---|---|
| `min_height`, `max_height` | `0`, `319`; each `-64`–`319` | Allowed surface-height interval. |
| `min_temperature`, `max_temperature` | `0`, `1`; range `0`–`1` | Terrano climate-temperature interval. |
| `min_moisture`, `max_moisture` | `0`, `1`; range `0`–`1` | Terrano moisture interval. |
| `min_gradient`, `max_gradient` | `0`, `1`; range `0`–`1` | Allowed slope interval. |
| `min_river_mask` | `0`; range `0`–`1` | Minimum distance mask away from the active channel: near `0` is the river core and `1` is dry land. |
| `chance` | `1`; range `0`–`1` | Final base placement chance. |
| `profile` | Empty string | Enables the vegetation-v3 fitness profile when non-empty; use a stable unique name for a custom family. |
| `patch_scale` | `192`; `32`–`1024` | Horizontal scale of deterministic vegetation patches. |
| `patch_threshold` | `0.42`; `0`–`1` | Amount of the patch noise that is favored. |
| `patch_falloff` | `0.22`; `0.01`–`1` | Softness around a patch edge. |
| `water_affinity` | `0`; `-1`–`1` | Positive values favor water-adjacent ground; negative values favor drier ground. |

The filter places nothing outside a `TerranoChunkGenerator`, and
`miscellaneous.customBiomeFeatures: false` disables it.

### Custom NBT trees and mushrooms

Store ordinary modern structure templates under a path prefix:

```text
data/mypack/structure/trees/ancient_oak/variant_1.nbt
data/mypack/structure/trees/ancient_oak/variant_2.nbt
```

Configured feature `data/mypack/worldgen/configured_feature/ancient_oak.json`:

```json
{
  "type": "terrano:nbt_template",
  "config": {
    "paths": ["mypack:trees/ancient_oak"],
    "extend_base": 3,
    "check_bounds": true
  }
}
```

`paths` accepts one or more exact IDs or directory prefixes. Terrano chooses a
matching template deterministically, rotates it, checks grounded support,
ignores structure-air blocks, and can extend support blocks downward by
`extend_base` (`0`–`16`).

Placed feature `data/mypack/worldgen/placed_feature/ancient_oak_placed.json`:

```json
{
  "feature": "mypack:ancient_oak",
  "placement": [
    {
      "type": "terrano:fast_poisson_surface",
      "radius": 8,
      "scale": 0.12,
      "jitter": 0.8,
      "salt": 18731
    },
    {
      "type": "terrano:context_filter",
      "min_height": 63,
      "max_height": 220,
      "min_temperature": 0.25,
      "max_temperature": 0.75,
      "min_moisture": 0.45,
      "max_gradient": 0.55,
      "min_river_mask": 0.32,
      "chance": 0.65,
      "profile": "mypack_ancient_oak",
      "patch_scale": 260,
      "patch_threshold": 0.45,
      "patch_falloff": 0.2,
      "water_affinity": 0.15
    },
    { "type": "minecraft:biome" }
  ]
}
```

Terrano also exposes `terrano:stone_formation`. Its configured-feature fields
are `palette` (non-empty block-state list), `min_height`/`max_height` (`2`–`24`),
`min_radius`/`max_radius` (`1`–`6`), `sharp_chance` (`0`–`1`), and
`curve_strength` (`0`–`0.35`).

The files under `data/terrano/templates/trees/` in the mod JAR are Terrano's
**build-time datagen inputs**, not a runtime datapack registry. Override the
generated configured/placed feature or define a new one as shown above.

</details>

<a id="datapack-structures"></a>
<details>
<summary><strong>Datapack structures and placement overrides</strong></summary>

Terrano keeps Minecraft 1.21.1's normal structure pipeline, so datapacks can
use the standard paths:

```text
data/mypack/worldgen/structure/
data/mypack/worldgen/structure_set/
data/mypack/worldgen/template_pool/
data/mypack/worldgen/processor_list/
data/mypack/structure/
```

Surface structures that expose normal terrain-adaptation metadata, jigsaw
projection, junctions, and piece geometry can participate in Terrano's generic
foundation blending. Rigid jigsaw buildings are also checked against active
river channels when the preset enables `riverStructureProtection`; narrow
bridge-like pieces, terrain-matching roads, and underground pieces remain
eligible.

Registry data is loaded first. The preset's `structures` object then creates a
world-local overlay for a matching structure-set ID. Therefore a datapack can
define `mypack:ruins`, while a preset can separately disable it or change its
random-spread spacing, separation, salt, and spread type.

Other standard worldgen overrides are possible but have different risk:

| Resource | What it can change in Terrano | Risk |
|---|---|---|
| `worldgen/biome` | Effects, spawns, carvers, and feature lists of a biome | Replacing a full biome JSON can discard features from other packs; prefer biome modifiers for additions. |
| `worldgen/configured_feature`, `placed_feature` | Ores, vegetation, sediments, springs, and other decoration | Usually safe for new chunks when IDs remain present. |
| `worldgen/noise_settings`, `density_function` | Vanilla underground density, caves, aquifers, and base noise evaluated before Terrano's surface shaping | Advanced and high-risk. Preserve Y=-64…319 and sea level 63 assumptions. |
| `worldgen/world_preset` | Dimension stems and the serialized generator definition | Expert-only. Overriding `terrano:default` is not the same as creating a Terrano preset and can bypass the editor. |

When replacing a built-in resource, copy the complete JSON from the same
Terrano/Minecraft version first. Partial registry JSON is not merged field by
field; the higher-priority resource replaces the whole entry.

</details>

<a id="datapack-safety"></a>
<details>
<summary><strong>Datapack loading order, testing, and world safety</strong></summary>

| Data | When it is captured | What later edits do |
|---|---|---|
| Preset `settings` | Copied into the world's generator settings at world creation | Nothing to that world's future chunks; create a new world to use the edited preset. |
| Datapack tags and content | Loaded from the world's enabled packs on startup/reload | Can change new chunks and available content in the same save. |
| Terrain formulas | Loaded into `terrano:terrain_formula`, then compiled against the world seed when Terrano creates its world context | Formula additions/removals/edits can change new terrain and produce chunk-border seams. |
| Existing chunks | Stored in region files | Never regenerated automatically by either method. |

Recommended workflow:

1. Keep the datapack and matching preset under version control and give each
   released pack version a new description.
2. Validate every JSON file and keep `replace: false` in additive tags.
3. Start the game/server fully, check `/datapack list`, and inspect `latest.log`
   for errors about missing content or invalid settings.
4. Create a disposable world with a fixed seed. Test terrain in multiple
   regions and use `/locate biome`, `/locate structure`, and `/place feature`.
5. Only then create the permanent world. Back it up before changing the active
   datapack list.

Do not remove a pack that supplied biomes, dimensions, structures, blocks or
other content already used by the save. For servers, install the datapack on
the server; clients do not need a separate copy, but they must have every mod
that provides the blocks, biomes or other content used by the pack.

</details>

<a id="legacy-settings"></a>
<details>
<summary><strong>Legacy compatibility fields and unknown keys</strong></summary>

Older TerraForged JSON commonly contains this `dimensions` object:

| Path | Former purpose | Terrano 1.x.x behavior |
|---|---|---|
| `dimensions.bedrockLayer.material` | Bedrock block ID | Preserved but ignored; Minecraft 1.21.1 noise settings create the base layers. |
| `dimensions.bedrockLayer.minDepth` | Minimum bedrock depth | Preserved but ignored. |
| `dimensions.bedrockLayer.variance` | Random bedrock-depth variance | Preserved but ignored. |
| `dimensions.dimensions.nether` | Nether generator choice | Preserved but ignored; Terrano uses the selected base world preset's Nether. |
| `dimensions.dimensions.end` | End generator choice | Preserved but ignored; Terrano uses the selected base world preset's End. |
| `dimensions.dimensions.includeExtraDimensions` | Copy additional dimensions | Preserved but ignored in a preset settings object; modern `LevelStem` data comes from registries and the base world preset. |

`settings["#description"]` is an old inline comment found in some full
TerraForged snapshots. The Terrano envelope's top-level `description` is the
player-facing field; `#description` inside `settings` has no generation effect.

Unknown JSON keys are normally preserved in the immutable snapshot but are not
executed. Do not assume that adding a field from another port enables a feature
in Terrano.

</details>

<a id="examples"></a>
<details>
<summary><strong>Complete examples</strong></summary>

### A restrained custom profile

This partial preset keeps normal defaults, slightly lowers vertical relief,
widens biomes, reduces upper aquifer availability, and disables terrain fitting
around surface structures:

```json
{
  "format_version": 1,
  "display_name": "Restrained terrain",
  "description": "Broader biomes and gentler relief with fewer upper aquifers.",
  "settings": {
    "terrain": {
      "general": {
        "globalVerticalScale": 0.85
      }
    },
    "climate": {
      "biomeShape": {
        "biomeSize": 320
      }
    },
    "vertical_profile": {
      "cave_mode": "terrano_balanced",
      "upper_aquifer_frequency": 0.4
    },
    "miscellaneous": {
      "structureTerrainAdaptation": false
    }
  }
}
```

### Disable custom vegetation and one structure set

```json
{
  "format_version": 1,
  "display_name": "Vanilla vegetation",
  "description": "Terrano terrain without contextual custom features or trial chambers.",
  "settings": {
    "miscellaneous": {
      "customBiomeFeatures": false
    },
    "structures": {
      "structures": {
        "minecraft:trial_chambers": false
      }
    }
  }
}
```

When editing a built-in preset, let the in-game editor create a local copy
instead of replacing files under the mod JAR. After saving, reopen the preset
chooser and verify the selected `local:` ID before creating the world.

</details>
