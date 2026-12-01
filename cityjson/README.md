# CityJSON

City models in [CityJSON](https://www.cityjson.org/), the JSON encoding of
CityGML, and CityJSONSeq (one feature per line). Fixtures for Share's
CityJSON loader (epic `open-320`,
[bldrs-ai/Share#2402](https://github.com/bldrs-ai/Share/issues/2402);
design in Share's `design/new/city-models.md`). Every file here keeps its
upstream licence, listed below, not this repository's CC BY-SA.

| File | Size | Version | What it exercises |
|---|---|---|---|
| `cjio/multi_lod.json` | 29 KB | 2.0 | 10 buildings, each at LOD 1.2, 1.3 and 2.2 (the 3DBAG scheme), with semantic surfaces |
| `cjio/DH_01_subs.city.json` | 27 KB | 1.1 | 4 buildings with 8 `BuildingPart`s (parent/child objects), LOD2, semantics, materials; the 1.1 path |
| `cjio/delft.json` | 1.4 MB | 2.0 | 570 objects of mixed types: `Building`, `Bridge`, `Road`, `LandUse`, `PlantCover`, `WaterBody`, `GenericCityObject`; LOD1, EPSG:7415 |
| `citygml4j/lod2_buildings_v2.json` | 132 KB | 2.0 | 100 LOD2 buildings with semantics, EPSG:3068 |
| `citygml4j/lod2_buildings_as_CityJSON_features.jsonl` | 137 KB | 2.0 (Seq) | The same 100 buildings as CityJSONSeq: a header line, then one `CityJSONFeature` per line |

## Sources and licences

- **`cjio/`:** test data of [cityjson/cjio](https://github.com/cityjson/cjio/tree/35728539127f71b1d5ae458169ff84050e5e20ad/tests/data)
  at `3572853`, MIT (© 2022 3D geoinformation group at TU Delft).
- **`citygml4j/`:** sample datasets of [citygml4j/citygml4j](https://github.com/citygml4j/citygml4j/tree/22e4d95842f407ff685d9ae591d00b055b0f38e4/citygml4j-samples/input/datasets)
  at `22e4d95`, Apache-2.0.

`.json` files under `cityjson/` and every `*.jsonl` are LFS-tracked. The
`.json` rule is scoped to this directory because `package.json` and tool
configs share the extension.

Not here yet: a textured CityJSON (Rotterdam, or the Railway scene) and a
3DBAG tile, from [cityjson.org/datasets](https://www.cityjson.org/datasets/).
