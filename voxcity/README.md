# VoxCity

Voxel city models from [VoxCity](https://github.com/kunifujiwara/VoxCity)
(MIT), in its own HDF5 file (`.h5`, `voxcity_results.v3`). Fixtures for
Share's VoxCity loader (epic `open-310`,
[bldrs-ai/Share#2399](https://github.com/bldrs-ai/Share/issues/2399);
the file layout and class codes are in Share's `design/new/city-models.md`).

All sixteen of VoxCity's example cities, smallest first. Each covers
1 km × 1 km at 5 m voxels (`meshsize`), unrotated, with corners in
`rectangle_vertices` (lon/lat, SW, NW, NE, SE). None carries simulation
results (`simulations/` groups).

| File | Place | Size | Grid | Buildings | Terrain | Terrain terms |
|---|---|---|---|---|---|---|
| `dubai.h5` | Dubai, Marina | 1.0 MB | 200 × 200 × 55 | 84 | FABDEM | CC BY-NC-SA terrain |
| `mumbai.h5` | Mumbai, Fort | 1.1 MB | 200 × 200 × 19 | 373 | FABDEM | CC BY-NC-SA terrain |
| `tokyo.h5` | Tokyo, Marunouchi | 1.1 MB | 200 × 200 × 45 | 192 | GSI DEM Japan | no NC terms |
| `seoul.h5` | Seoul, Jongno | 1.1 MB | 200 × 200 × 35 | 648 | FABDEM | CC BY-NC-SA terrain |
| `singapore.h5` | Singapore, Downtown Core | 1.3 MB | 200 × 200 × 60 | 683 | FABDEM | CC BY-NC-SA terrain |
| `berlin.h5` | Berlin, Mitte | 1.3 MB | 200 × 200 × 23 | 422 | FABDEM | CC BY-NC-SA terrain |
| `hong_kong.h5` | Hong Kong, Central | 1.3 MB | 200 × 200 × 88 | 504 | FABDEM | CC BY-NC-SA terrain |
| `chicago.h5` | Chicago, The Loop | 1.4 MB | 200 × 200 × 108 | 439 | USGS 3DEP 10m | no NC terms |
| `sydney.h5` | Sydney, Central Business District | 1.4 MB | 200 × 200 × 70 | 551 | FABDEM | CC BY-NC-SA terrain |
| `san_francisco.h5` | San Francisco, Financial District | 1.4 MB | 200 × 200 × 68 | 620 | USGS 3DEP 10m | no NC terms |
| `sao_paulo.h5` | São Paulo, Avenida Paulista | 1.6 MB | 200 × 200 × 35 | 1374 | FABDEM | CC BY-NC-SA terrain |
| `paris.h5` | Paris, Louvre and Palais-Royal | 1.6 MB | 200 × 200 × 15 | 1103 | FABDEM | CC BY-NC-SA terrain |
| `amsterdam.h5` | Amsterdam, Centrum | 1.7 MB | 200 × 200 × 16 | 2907 | FABDEM | CC BY-NC-SA terrain |
| `new_york.h5` | New York, Midtown Manhattan | 1.7 MB | 200 × 200 × 76 | 774 | USGS 3DEP 10m | no NC terms |
| `london.h5` | London, City of London | 1.7 MB | 200 × 200 × 62 | 703 | FABDEM | CC BY-NC-SA terrain |
| `barcelona.h5` | Barcelona, Eixample | 1.9 MB | 200 × 200 × 14 | 1141 | FABDEM | CC BY-NC-SA terrain |

Good first picks: `tokyo.h5` (small, no NC terms), `chicago.h5` (the
tallest grid, 108 voxels), `paris.h5` and `barcelona.h5` (low and dense,
over a thousand buildings), `amsterdam.h5` (the most buildings).

## Source and licence

From the Hugging Face dataset
[`kunifujiwara/voxcity-example-cities`](https://huggingface.co/datasets/kunifujiwara/voxcity-example-cities),
`cities/<name>.h5`, downloaded 2026-11-30. Every sha256 below matches the
catalog that ships in voxcity 1.9.0 (`voxcity/examples_catalog.json`):

- `dubai.h5` `8ac5fa93dbf639cd781a9bb8ae24eec00384981320531c32a6701693ea0db32e`
- `mumbai.h5` `1653f720c45ce2c7900f52551b4f8251749a0a18908865ef5702101e4399846e`
- `tokyo.h5` `f50aafb0ac15a2250ca045d00d16b5dd01c53c261466b976c302e97de6b8e6a8`
- `seoul.h5` `e054640e9aae57eaef5fccafb51db46a9ab07f6af9697807ff95c7a47f6896e9`
- `singapore.h5` `5986954ce794b6168e0d35f95ee305e5eab7ef255acdeb7d880ffde5c4a251f0`
- `berlin.h5` `a6e4604d2208ccb74cfc9d0c783bf06852cdb28e626c8c26a661f96d7fd7ce8b`
- `hong_kong.h5` `afd7fd1d684db03fbecd187ca65713a6abf637ee612056531d77425b7b0afd85`
- `chicago.h5` `61329711ac02469091cd3aeb0cb3948f34542afea611b9edcb237a9448c37db5`
- `sydney.h5` `a3d76a167bcb8ad64e23d07974ca72860ac2a5f2f01fa43fe12f15601127098a`
- `san_francisco.h5` `6595e6d6f46f4896e4a64197d0de9bd90e2bcc6297a4d866d8a1901b7ed2998a`
- `sao_paulo.h5` `251731e01e2124f04caccee8a728ad7b509bdc9db97dac9a50f6abd0a4d19288`
- `paris.h5` `d3f71c3ed964e79d68c15e5fbb5b9f42a1b8f78a849ba65694bf888df84abb97`
- `amsterdam.h5` `4eb9894286ee397f260d7d14940a7a417541bec208bc4a0e5bc9245cb7fb68b4`
- `new_york.h5` `b4855c3ddbfc7581dd193e58325388d55c0b7fce089b12ca8cbbc3e55995a9f2`
- `london.h5` `ae10dc3e274bfec6818e8cfa707963bd5d3b85184f74eae92bc6b79e83dcafd6`
- `barcelona.h5` `02d95a6eef222c4a0a2fa9477e1e310f5a1507f3457d8524de98c580698d0f1a`

The models are ODbL 1.0, as derived databases of OpenStreetMap.
Attribution: © OpenStreetMap contributors; Microsoft Building Footprints
(ODbL) where listed as a complementary source; Meta/WRI High Resolution
Global Canopy Height Maps v2 (CC BY 4.0); and the terrain source in the
table. **FABDEM** (Hawker et al., University of Bristol), the terrain
for twelve of the cities, is CC BY-NC-SA 4.0: those files are for
non-commercial use, which is how this repository uses them (open test
fixtures, not resold). GSI (Tokyo) and USGS 3DEP (the US cities) carry no
such terms.

`*.h5` is LFS-tracked like the other model formats.

Still wanted: a small city written with a ground and a building-surface
simulation result, for Share#2401, since the example cities carry none.
