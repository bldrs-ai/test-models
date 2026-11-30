# CityGML

City models in [CityGML](https://www.ogc.org/standard/citygml/), the OGC
standard for semantic 3D city models. Fixtures for Share's CityGML loader
(epic `open-320`,
[bldrs-ai/Share#2402](https://github.com/bldrs-ai/Share/issues/2402);
design in Share's `design/new/city-models.md`). Every file here keeps its
upstream licence, listed below, not this repository's CC BY-SA.

| File | Size | What it exercises |
|---|---|---|
| `ogc/Building_LOD1-EPSG25832.gml` | 9 KB | The canonical tiny CityGML 2.0 building at LOD1, EPSG:25832 + 5783 |
| `ogc/Building_LOD2-EPSG25832.gml` | 12 KB | The same building at LOD2 (wall and roof surfaces) |
| `plateau-yokosuka/52397519_bldg_6697_op.gml` | 670 KB | PLATEAU CityGML 2.0 with the i-UR extension (`uro:` attributes): 13 buildings at LOD0, LOD1 and LOD2, LOD2 textured (`ParameterizedTexture`), EPSG:6697 (lat/lon + JGD2011 height). A cropped subset of mesh tile 52397519 |
| `plateau-yokosuka/52397519_bldg_6697_appearance/*.jpg` | 540 KB | The three textures the buildings reference, at the relative path the file names |
| `plateau-yokosuka/523965_dem_6697_05_op.gml` | 436 KB | PLATEAU terrain as a `TINRelief` (two relief features), EPSG:6697. Cropped |
| `plateau-numazu/52385628_veg_6697_op.gml` | 2.5 MB | A full PLATEAU vegetation tile (2023): 19 `SolitaryVegetationObject`s and 9 `PlantCover`s at LOD3, with class and height attributes |
| `plateau-numazu/52384698_brid_6697_op.gml` | 23 KB | A full PLATEAU bridge tile (2023): 2 `Bridge`s at LOD1 (solid) and LOD2 (`OuterFloorSurface`) |
| `plateau-yokosuka-full/14201_yokosuka-shi_city_2020_citygml_7_op.zip` | 388 MB (6.0 GB unzipped) | The whole city as PLATEAU publishes it (CityGML v4 release): 399 entries, 307 of them `.gml` across buildings (131 tiles, with textures), roads, terrain, flood and landslide risk, land use and urban planning, plus schemas, codelists and the spec. Exercises a zip with many models (Share's entry chooser lists the first 50) and entries past Share's 512 MiB per-entry ceiling (two terrain files are 580 and 726 MB) |

## Sources and licences

- **`ogc/`:** [opengeospatial/CityGML-3.0Encodings](https://github.com/opengeospatial/CityGML-3.0Encodings/tree/910208e67abe98bcbb8cada4f90de233c451977e/Moved_to_CITYGML-3.0Encoding_CityGML/Examples/Examples-from-CityGML-2.0/building/CityGMLv2)
  at `910208e`, MIT (© 2013 3DXScape).
- **`plateau-yokosuka/`:** from the test data of
  [Project-PLATEAU/PLATEAU-GIS-Converter](https://github.com/Project-PLATEAU/PLATEAU-GIS-Converter/tree/e1c8feff7d8ff3e132230d6c21eaed4879e4a235/nusamai-plateau/tests/data/yokosuka-shi/udx)
  at `e1c8fef`, itself cropped from
  [3D都市モデル（Project PLATEAU）横須賀市（2020年度）](https://www.geospatial.jp/ckan/dataset/plateau-14201-yokosuka-shi-2020).
  Under the [PLATEAU site policy](https://www.mlit.go.jp/plateau/site-policy/)
  anyone may copy, transmit and adapt the data, commercial use included,
  with the source credited: 出典：3D都市モデル（Project PLATEAU）横須賀市（2020年度）, 国土交通省.
- **`plateau-yokosuka-full/`:** the CityGML (v4) resource of the same
  dataset, downloaded whole on 2026-11-30 from
  `https://assets.cms.plateau.reearth.io/assets/08/70e768-0ad0-4164-8db4-046878adfc7f/14201_yokosuka-shi_city_2020_citygml_7_op.zip`.
  Same terms and credit.
- **`plateau-numazu/`:** two tiles taken out of the CityGML (v4) resource of
  [3D都市モデル（Project PLATEAU）沼津市（2023年度）](https://www.geospatial.jp/ckan/dataset/plateau-22203-numazu-shi-2023)
  (`udx/veg/` and `udx/brid/`), unmodified. The whole city is 42 GB
  zipped, so only these are here. Same terms; credit
  出典：3D都市モデル（Project PLATEAU）沼津市（2023年度）, 国土交通省.

`*.gml`, `*.jpg` and (through `citygml/.gitattributes`) `*.zip` are
LFS-tracked like the other model formats.

Not here: 3DCityDB's Railway scene (bridge, tunnel, vegetation templates,
textures) until its data licence is confirmed, and TUM Munich from
3DCityDB, which is CC BY-NC-ND.
