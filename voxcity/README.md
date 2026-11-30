# VoxCity

Voxel city models from [VoxCity](https://github.com/kunifujiwara/VoxCity)
(MIT), in its own HDF5 file (`.h5`, `voxcity_results.v3`). Fixtures for
Share's VoxCity loader (epic `open-310`,
[bldrs-ai/Share#2399](https://github.com/bldrs-ai/Share/issues/2399);
the file layout and class codes are in Share's `design/new/city-models.md`).

**No files yet.** The intended ones, from the Hugging Face dataset
[`kunifujiwara/voxcity-example-cities`](https://huggingface.co/datasets/kunifujiwara/voxcity-example-cities)
(1 km × 1 km at 5 m, 200 × 200 cells, no simulation results):

| File | Size | sha256 | Grid |
|---|---|---|---|
| `tokyo.h5` | 1.10 MB | `f50aafb0ac15a2250ca045d00d16b5dd01c53c261466b976c302e97de6b8e6a8` | 200 × 200 × 45 |
| `chicago.h5` | 1.37 MB | not recorded | 200 × 200 × 108, the tallest |

Download each from
`https://huggingface.co/datasets/kunifujiwara/voxcity-example-cities/resolve/main/cities/<name>.h5`,
check the sha256 against the catalog that ships in the voxcity package
(`voxcity/examples_catalog.json`), and add it here. `*.h5` is LFS-tracked.

**Licence.** The example cities are ODbL 1.0, as derived databases of
OpenStreetMap, with attribution to OSM, Microsoft Building Footprints
(ODbL), Meta/WRI CHMv2 canopy (CC BY 4.0) and the terrain source. Only
Tokyo (GSI terrain), Chicago, New York and San Francisco (USGS 3DEP) are
free of FABDEM, whose terrain is CC BY-NC-SA; the other twelve cities are
non-commercial and stay out.

Also wanted: a small city written with a ground and a building-surface
simulation result (`simulations/` groups), for Share#2401, since the
example cities carry none.
