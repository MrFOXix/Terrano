# Structures

[← Caves](CAVES_AND_AQUIFERS.md) · [Main](WIKI.md) · [Server →](SERVER.md)

## Normal Minecraft structures

Terrano does not replace Minecraft's structure system. Villages, strongholds, trial chambers and modded structures generate normally. Terrano adds:

- foundations and path grading for surface structures;
- protection of active river channels;
- structure placement settings for this world.

## Foundations and paths

`miscellaneous.structureTerrainAdaptation` is enabled by default. It uses the structure's own terrain-adaptation data to:

- build bounded foundations under buildings;
- smooth road connections;
- account for projections and piece geometry;
- work without a separate structure-ID list.

Underground and ocean structures are excluded. If a mod does not provide this data, its own placement behavior is kept.

Foundations do not fill the entire underground: this is bounded support, not a replacement cave or structure generator.

## River protection

`miscellaneous.riverStructureProtection` is enabled by default. It helps keep active river channels open.

Rules:

- a compact rigid building that substantially overlaps a river is replaced by another candidate when possible;
- terrain-matching roads, narrow bridge-like pieces and underground structures remain eligible;
- protection is not absolute: a structure may touch a bank without covering water.

If a structure sits directly in a river, check whether protection is disabled in the preset and whether the structure is non-standard.

## Structure placement settings

The preset's `structures` section changes placement only in this world and does not change other worlds.

Keys are **structure-set IDs**, not individual structure IDs. A structure set is the group Minecraft uses to place related structures.

### Stronghold

| Field | Default | Purpose |
|---|---:|---|
| `enabled` | `true` | Enable or remove the stronghold set |
| `distance` | vanilla value (`32`) | Base distance between rings |
| `spread` | vanilla value (`3`) | Spread around an early ring |
| `count` | vanilla value (`128`) | Total number of positions |

### Any structure set

```json
{
  "structures": {
    "structures": {
      "minecraft:trial_chambers": false
    }
  }
}
```

`false` disables the set; `true` leaves its normal placement unchanged.

An object provides more control:

| Field | Default | Purpose |
|---|---:|---|
| `enabled` | `true` | Enable or disable the set |
| `spacing` | vanilla value | Average grid spacing for random-spread structures |
| `separation` | vanilla value | Minimum separation between regions |
| `salt` | vanilla value | Changes deterministic positions without changing the seed |
| `spread_type` | vanilla value | `LINEAR` or `TRIANGULAR` |

For modded structure sets with custom placement, `enabled` is honored and other fields may be ignored. Unknown IDs are ignored.

Imported TerraForged singular IDs are automatically mapped to modern structure sets: `village` → `villages`, `mansion` → `woodland_mansions`, `monument` → `ocean_monuments`, `mineshaft` → `mineshafts`, and equivalent plural mappings.

## Strongholds and locating

Standard search:

```text
/locate structure minecraft:stronghold
```

`structures.stronghold` settings apply only to a new world. An existing world uses its settings snapshot.

If a stronghold is not found, check:

- whether the set is disabled;
- whether `count` and `distance` are too small;
- the search radius;
- whether Terrano is installed in that dimension.

## Modded structures

The best compatibility comes from mods that use normal Minecraft structure placement and terrain adaptation.

Another mod that fully replaces the Overworld generator cannot control the same dimension at the same time. A mod with custom structure placement may ignore Terrano's foundation preparation.

## Performance

Structures and their templates can be expensive during first chunk generation. This is normal for large villages, Ancient Cities and complex structure sets.

For diagnostics:

```text
/terrano debug
/terrano debug reset
```

The profiler shows generation stages. The watchdog logs a warning for a long stage but does not stop the server.

## Common problems

| Problem | Check |
|---|---|
| A structure does not appear | Set disabled, wrong seed/radius, structure mod missing |
| A structure floats | Non-standard structure without terrain adaptation; check the log |
| A road ends abruptly | Conflict with a river, cave or custom placement |
| Water inside a village | River or aquifer; check `riverStructureProtection` and coordinates |
| A structure set cannot be disabled | The key must be a set ID, not a structure ID |
| Changes do not apply | The world was created earlier; `structures` is part of the snapshot |

Exact fields: [PRESET_REFERENCE.md](PRESET_REFERENCE.md).
