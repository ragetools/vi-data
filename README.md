# vi-data

GTA VI game data dumps for build `xboxsx-930` (Xbox Series 1.0.2.1).

Every top-level JSON file carries `"build": "xboxsx-930"` alongside its raw game data dump. Fields whose names have not yet been recovered appear as 32-bit hex hashes (`0xHHHHHHHH` or `hash_HHHHHHHH`).

## Files

| Path | Contents |
| --- | --- |
| [vehicles.json](vehicles.json) | 327 vehicles with in-game display names, manufacturers, descriptions, model definitions, handling entries, performance/ratings data, and archive parts. |
| [weapons.json](weapons.json) | 112 weapons with weapon name hash keys, in-game display names/specs, descriptions, primary model names, default parts, attachment slots/conditions/labels/materials, and weapon statistics. |
| [peds.json](peds.json) | 1,072 named character kits with character counts, tags, and per-slot drawables/variant counts. |
| [objects.json](objects.json) | 26,531 prop models with LOD variants and archetype bounds, distances, flags, and asset type. |
| [animations.json](animations.json) | 62,384 clip dictionaries with folder, archive, and clip count. |
| [clips/](clips) | 479,287 animation clips across 376 files mirrored by dictionary folder path (`clips/<folder>.json`). |
| [locations.json](locations.json) | 1,635 Leonida states, counties, districts, cities, neighborhoods, water bodies, streets, and POIs with English names, coordinates, and polygon bounds. |
| [interiors.json](interiors.json) | 1,359 MLO interiors with rooms, portals, entity counts, entity sets, bounding boxes, English names, and world coordinates. |
| [weather.json](weather.json) | 168 weather types (`AM_*` and base weathers) with cycle files, precipitation/wind/cloud/atmosphere parameters, and modular weather modifiers. |
| [timecycles.json](timecycles.json) | 4,564 timecycle modifiers across 41 area/lighting/weather/postfx groups with parameter counts, sample overrides, and submodifiers. |
| [explosions.json](explosions.json) | 68 explosion tags with centre/edge/frag damage, radius, speed, force, camera shake, VFX, and SFX metadata. |
| [ptfx.json](ptfx.json) | 226 particle FX assets with effect names, hashes, durations, loop counts, and evolutions. |
| [map_regions.json](map_regions.json) | 161 simplified Leonida region polygons (state, counties, district, cities, neighborhoods, water bodies) with exact world-space bounds. |
| [colors.json](colors.json) | 1,010 HUD colors (407 named) with RGBA/hex values, 459 colorblind-adaptive palettes, and shortcodes. |
| [blips.json](blips.json) | 1,101 blip styles/modifiers (352 named) and 1,609 icon linkages (1,210 named) with resolved colors, labels, and area styles. |
| [scenarios.json](scenarios.json) | 2,309 ambient ped scenarios (1,536 named) across 29 groups with decoded flags and resolved prop models. |
| [crimes.json](crimes.json) | 120 crime definitions (106 named `CRIME_*`) with wanted levels, severity, values, witness/dispatch flags, and triggers. |
| [radio.json](radio.json) | 143 radio stations (all 24 wheel stations named) with 731 titled tracks, artists, and exact durations. |
| [scanner.json](scanner.json) | 509 police scanner reports, dispatch labels, sentence templates, and speech event parameters. |
| [audio_banks.json](audio_banks.json) | All 103 `audio.rpf` packs resolved by 64-bit hash plus `core.metadata` inventory and 4,781 AudioConfig names. |
| [items.json](items.json) | 21,379 `catalog_sp` item database entries across 22 categories with English names, Cash `$` prices, descriptions, and RGB swatches. |
| [swatches.json](swatches.json) | 11,171 paint, clothing, cosmetic, and weapon RGB/specular color swatches from `shop_swatches`. |
| [scripts.json](scripts.json) | 746 compiled script programs (607 named) with hash, name, path, deciphered size, function count, and native call counts. |
| [unnamed.json](unnamed.json) | 137,507 unnamed archive entries grouped by folder (64-bit MurmurHash3 leaf hash and entry kind). |

## Schemas

### `vehicles.json`

```json
{
  "build": "xboxsx-930",
  "vehicles": [
    {
      "name": "216cstreamer",
      "displayName": "Streamer 216-C",
      "make": "Lapwing",
      "archive": "levels.rpf",
      "kind": "fragment",
      "parts": ["callsign_body_01"],
      "model": { "modelName": "216cstreamer", "vehicleClass": "VC_PLANE" },
      "handling": { "fMass": 4000 },
      "performance": { "estimatesRoad.fTopSpeed": 0 }
    }
  ]
}
```

`kind` and `performance` are `null` when not present in the build.

### `weapons.json`

```json
{
  "build": "xboxsx-930",
  "weapons": [
    {
      "name": "WEAPON_AUTORIFLE_BATTLE",
      "hash": "0x2DC278D6",
      "displayName": "AdB FRA",
      "model": "w_ar_adb_01",
      "group": "longarm",
      "archive": "data.rpf",
      "kind": "drawable",
      "loadouts": 13,
      "parts": ["w_ar_adb_01_sight_r_01"],
      "slots": {
        "Root": [
          { "model": "w_ar_adb_01", "condition": null, "material_id": "0x..." }
        ]
      },
      "stats": { "ClipInfos.Size": 20 }
    }
  ]
}
```

`name` is the weapon's scripting hash key (`joaat(name) == hash`). `model` and `kind` are `null` when absent.

### `peds.json`

```json
{
  "build": "xboxsx-930",
  "kits": [
    {
      "name": "a_f_x_aa_activewear_casual_mixed_low_00",
      "archive": "packs.rpf",
      "characters": 40,
      "tags": { "age": ["young"], "kitType": ["character"], "PedType": ["female"] },
      "slots": {
        "brows": { "variants": 1, "parts": ["browsangle_fr1_000_medium_n_full"] }
      }
    }
  ]
}
```

### `objects.json`

```json
{
  "build": "xboxsx-930",
  "objects": [
    {
      "name": "a_td_dcdoor_double_frame",
      "group": "interior/am_int_dc",
      "archive": "pack/shared_minigame000/shared_minigame000.rpf",
      "kind": "drawable",
      "lods": [],
      "archetype": {
        "lod_dist": 60,
        "hd_texture_dist": 5,
        "bb_min": [-2.151, -0.174, 0],
        "bb_max": [2.149, 0.176, 2.65],
        "bs_radius": 2.531,
        "flags": 16777216,
        "asset_type": "drawable"
      }
    }
  ]
}
```

`archetype` is `null` when no archetype record exists for the model.

### `animations.json` and `clips/<folder>.json`

`animations.json` lists every clip dictionary; its clips live in `clips/<folder>.json` keyed by dictionary name:

```json
{
  "build": "xboxsx-930",
  "dictionaries": [
    {
      "name": "am_aircon_clip",
      "folder": "levels/americas/props/building/am_aircon",
      "archive": "levels.rpf",
      "clips": 53
    }
  ]
}
```

```json
{
  "cin@air_beach_ext_p1_t05": [
    { "name": "rs_camera_74", "duration": 2.267 }
  ]
}
```

`frames` is included on a clip object when stated by the dump.

### `scripts.json`

```json
{
  "build": "xboxsx-930",
  "programs": [
    {
      "hash": "0x1F209FEF",
      "name": "abandonedresearchoutpost",
      "path": "pack/story000/story000_script.rpf/hash_6f50e302767e8a04/abandonedresearchoutpost",
      "size": 36816,
      "functions": 118,
      "natives": { "0x9410969FAAADA3CB": 45 }
    }
  ]
}
```

`name` is `null` when unknown; `natives` maps each called native hash to its call-site count.

### `unnamed.json`

```json
{
  "build": "xboxsx-930",
  "total_entries": 1243331,
  "named_entries": 1105824,
  "unnamed_entries": 137507,
  "folders": {
    "": [
      { "hash": "0x00CCCEC3697E9802", "kind": "file" }
    ]
  }
}
```
