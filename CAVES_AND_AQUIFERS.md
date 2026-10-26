# Caves, aquifers and heights

[← Rivers](RIVERS_AND_LAKES.md) · [Main](WIKI.md) · [Structures →](STRUCTURES.md)

## Caves remain vanilla

Terrano **does not replace** the cave generator. Minecraft 1.21.1 still controls:

- noise cave shape and density;
- deepslate and ore distribution;
- the deep lava layer;
- aquifer pressure boundaries;
- fluid updates.

Terrano provides the surface and groundwater profile, but does not carve its own cave geometry. Modern caves, Ancient Cities and underground structures remain compatible.

## Balanced aquifers

The default is `terrano_balanced`. It creates bounded local water-bearing layers and avoids excessively large connected flooded spaces.

| Setting | Value | Purpose |
|---|---:|---|
| `vertical_profile.cave_mode` | `terrano_balanced` | Main aquifer mode |
| `vertical_profile.upper_aquifer_frequency` | `0.5` | Water-bearing region availability, `0.0–1.0` |

`upper_aquifer_frequency` is **not a percentage of flooded caves**. In balanced mode, a higher value permits more local basins; a lower value reduces their availability.

For compatibility with older presets, `vanilla_1_21` is available. It keeps Terrano 1.0–1.2 behavior and is not a "more correct" default.

## Vertical profile

| Field | Value | Status |
|---|---:|---|
| `min_y` | `-64` | Fixed metadata |
| `max_y` | `319` | Fixed metadata |
| `sea_level` | `63` | Fixed metadata |
| `preserve_legacy_profile` | `true` | Fixed metadata |
| `peak_extension` | `64` | Active, `0–64` |
| `cave_mode` | `terrano_balanced` | Active |
| `upper_aquifer_frequency` | `0.5` | Active, `0.0–1.0` |

A preset cannot change the minimum/maximum world height or sea level. These values are recorded for snapshot clarity.

### Peak extension

The historical TerraForged profile ends at Y=255. `peak_extension` lets mountains, volcanoes and Torridonian terrain continue smoothly above that height:

- `0` — no added height;
- `64` — peaks can reach Y=319.

Exact height depends on the seed, continental uplift, erosion and the terrain type. Values above `64` are unsupported.

## Surface and underground cavities

Terrano lays its surface profile over the vanilla underground base and tries to preserve suitable cavities. This does not mean every cave stays untouched: surface layers, erosion and structures can modify the upper part of the column.

If you are looking for water or voids, identify the level first:

- **river or lake** — Terrano hydrology, see [RIVERS_AND_LAKES.md](RIVERS_AND_LAKES.md);
- **underground water** — Minecraft aquifers and the Terrano profile;
- **surface opening** — a cave, structure or erosion.

## Changing settings in an existing world

`vertical_profile` is part of the world's settings snapshot. Editing a preset file or `server.properties` does not update an existing world. New values apply only to a new world.

Do not manually edit generator data in `level.dat`: it is an unsupported migration.

## FAQ

### Does Terrano replace caves?

No. Minecraft 1.21.1 creates cave shapes. Terrano changes the surface and groundwater availability.

### Why is there so much water underground?

That is aquifers. Lower `upper_aquifer_frequency` in a new world, or check whether the old `vanilla_1_21` mode is selected. Not every water-bearing region is visible from the surface.

### Can the world go above Y=319?

No. The range is fixed for Minecraft 1.21.1. `peak_extension` only uses the available height up to Y=319.

### Why do mountains stop at Y=255?

Check `peak_extension`. At `0`, extra extension is disabled. At `64`, high terrain types can rise above the historical profile.

### There are voids under the surface

They may be vanilla caves, carvers or structures. Terrano preserves underground cavities and does not guarantee solid rock under every surface block.

Exact fields: [PRESET_REFERENCE.md](PRESET_REFERENCE.md).
