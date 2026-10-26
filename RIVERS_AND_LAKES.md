# Rivers, lakes and wetlands

[← Biomes](BIOMES.md) · [Main](WIKI.md) · [Caves →](CAVES_AND_AQUIFERS.md)

## River network

New worlds use the **plate-local** river network by default. Terrano selects sources on the pre-river terrain, routes downhill flow on a grid, joins tributaries at shared confluences and draws channels that follow the terrain.

This provides:

- shared confluences without gaps;
- gradually descending water levels;
- meanders that do not open seams at endpoints;
- lakes and wetlands tied to the actual terrain.

Setting `rivers.plateLocalNetwork` to `false` restores the legacy radial TerraForged 0.2 layout. That is a compatibility mode, not the main option.

## Main river settings

| Setting | Default | Purpose |
|---|---:|---|
| `rivers.plateLocalNetwork` | `true` in new worlds | Enable the plate-local network |
| `rivers.plateLocalGridSize` | `97` | Minimum drainage-grid detail, `25–193` |
| `rivers.plateLocalSourceSpacing` | `650` | Minimum distance between sources, `128–2000` |
| `rivers.plateLocalSourceHeight` | `12` | Minimum source height above sea level, `0–96` |
| `rivers.seedOffset` | `0` | Different river layout for the same seed |
| `rivers.riverCount` | `8` | Target main rivers per continent, `0–30` |

`mainRivers` and `branchRivers` share these fields:

| Field | Main | Branch | Purpose |
|---|---:|---:|---|
| `bedDepth` | `5` | `4` | Channel depth |
| `minBankHeight` | `2` | `1` | Minimum bank height |
| `maxBankHeight` | `6` | `4` | Maximum bank height |
| `bedWidth` | `8` | `5` | Channel width |
| `bankWidth` | `20` | `14` | Bank transition width |
| `fade` | `0.75` | `0.975` | Taper along the course |

Higher grid detail and more rivers increase the first build cost of an area. For weaker servers, start with **Lite** and lower `riverCount`.

Exact ranges and full descriptions: [PRESET_REFERENCE.md](PRESET_REFERENCE.md).

## Lakes

Lakes form on eligible river reaches.

| Setting | Default | Purpose |
|---|---:|---|
| `lakes.chance` | `0.3` | Lake probability |
| `lakes.minStartDistance` | `0.0` | Earliest position along a river |
| `lakes.maxStartDistance` | `0.03` | Latest position |
| `lakes.depth` | `10` | Maximum depth |
| `lakes.sizeMin` | `75` | Minimum size |
| `lakes.sizeMax` | `150` | Maximum size |
| `lakes.minBankHeight` | `2` | Minimum bank height |
| `lakes.maxBankHeight` | `10` | Maximum bank height |

Terrano checks the lake outlet. If there is no usable outlet, or connecting it would require a deep crater, the lake is omitted. Existing lakes are not rebuilt when settings change.

## Wetlands

Wetlands appear in humid low floodplains and at suitable river reaches.

| Setting | Default | Purpose |
|---|---:|---|
| `wetlands.chance` | `0.6` | Wetland probability |
| `wetlands.sizeMin` | `175` | Minimum size |
| `wetlands.sizeMax` | `225` | Maximum size |

Water fills depressions to the local level, hummocks stay dry and existing channels remain. Size and frequency settings apply; frequency `0` disables wetlands.

## Stream-power erosion

This is an **optional** regional mode. It is different from the graph's `erosion_filter` and from droplet erosion in `filters.erosion`.

It requires plate-local rivers:

```json
{
  "rivers": {
    "plateLocalNetwork": true,
    "plateLocalStreamPower": true
  }
}
```

| Setting | Default | Purpose |
|---|---:|---|
| `streamPowerStrength` | `0.75` | Fluvial incision strength, `0.0–1.0` |
| `streamPowerIterations` | `16` | Regional steps, `1–32` |
| `hillslopeDiffusion` | `0.08` | Hillslope diffusion, `0.0–1.0` |
| `streamPowerMaxDepth` | `48` | Maximum lowering, `0–96` blocks |

The mode is off by default. It increases the first build cost of a river area and is not intended for weak servers without a reason.

## Natural shores

`miscellaneous.naturalShoreDecorator` adds climate-aware materials to river and lake beds and low banks:

- sand;
- gravel;
- clay;
- mud.

The pattern is patchy and has no chunk-border seams. The decorator changes only surface blocks; it does not change terrain shape.

New built-in profiles enable it except **Vanilla-ish**. Older snapshots without the flag keep their previous surface treatment.

## Water levels and river protection

Terrano records `riverWaterLevel` for rivers, lakes and wetlands. It is used for:

- restoring the surface after decoration;
- bank protection;
- placing structures near water.

Surface structures receive protection against covering an active channel. More: [STRUCTURES.md](STRUCTURES.md).

## Updating old worlds

Rivers and lakes in existing chunks are not redrawn. A newer Terrano version may generate new chunks differently, so a visible transition can appear at the old/new boundary.

Back up the world before updating. If you used experimental river options that no longer exist, old JSON keys will not re-enable them.

## Common problems

| Problem | Check |
|---|---|
| Rivers are too rare | `riverCount`, `plateLocalSourceSpacing`, source height, preset |
| Rivers are too wide/deep | `bedWidth`, `bankWidth`, `bedDepth`, `bankHeight` |
| No lakes | `lakes.chance`, sizes, usable outlet |
| No wetlands | `wetlands.chance`, humidity and low floodplains |
| Water in unexpected places | Aquifers, not rivers; see [CAVES_AND_AQUIFERS.md](CAVES_AND_AQUIFERS.md) |
| A dry barrier at a lake | Update Terrano; old chunks are not redrawn |
| New chunks differ from old ones | World snapshot and algorithm changes; this is not a preset-file bug |

Exact fields and ranges: [PRESET_REFERENCE.md](PRESET_REFERENCE.md).
