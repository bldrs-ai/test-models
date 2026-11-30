# VoxCity

Voxel city models from [VoxCity](https://github.com/kunifujiwara/VoxCity)
(MIT), in its own HDF5 file (`.h5`, `voxcity_results.v3`). Fixtures for
Share's VoxCity loader (epic `open-310`,
[bldrs-ai/Share#2399](https://github.com/bldrs-ai/Share/issues/2399);
the file layout and class codes are in Share's `design/new/city-models.md`).

| File | Size | Grid | Classes present |
|---|---|---|---|
| `tokyo.h5` | 1.1 MB | 200 × 200 × 45 | building, tree, ground; land cover 2, 9, 11, 12, 13 |
| `chicago.h5` | 1.4 MB | 200 × 200 × 108, the tallest of the examples | building, tree, ground; land cover 1, 2, 9, 11, 12, 13 |

Each covers 1 km × 1 km at 5 m voxels (`meshsize`), unrotated, with corners
in `rectangle_vertices` (lon/lat, SW, NW, NE, SE). Neither carries
simulation results (`simulations/` groups).

## Source and licence

From the Hugging Face dataset
[`kunifujiwara/voxcity-example-cities`](https://huggingface.co/datasets/kunifujiwara/voxcity-example-cities),
`cities/<name>.h5`, downloaded 2026-11-30. Their sha256 match the catalog
that ships in voxcity 1.9.0 (`voxcity/examples_catalog.json`):

- `tokyo.h5` `f50aafb0ac15a2250ca045d00d16b5dd01c53c261466b976c302e97de6b8e6a8`
- `chicago.h5` `61329711ac02469091cd3aeb0cb3948f34542afea611b9edcb237a9448c37db5`

The example cities are ODbL 1.0, as derived databases of OpenStreetMap.
Attribution: © OpenStreetMap contributors; Microsoft Building Footprints
(ODbL); Meta/WRI CHMv2 canopy height (CC BY 4.0); terrain from GSI
(Tokyo) and USGS 3DEP (Chicago). These two were chosen because they are
free of FABDEM, whose terrain is CC BY-NC-SA: the dataset's other cities,
except New York and San Francisco, use it and stay out.

`*.h5` is LFS-tracked like the other model formats.

Still wanted: a small city written with a ground and a building-surface
simulation result, for Share#2401, since the example cities carry none.
