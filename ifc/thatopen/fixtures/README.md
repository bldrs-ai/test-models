# web-ifc functional fixtures

Small IFC files, each built to exercise one entity type or one failure, copied unchanged from
[ThatOpen/engine_web-ifc](https://github.com/ThatOpen/engine_web-ifc)
`tests/functional/fixtures` at commit `e376471e28117523813f08ed1965eec1788bf39a` (2026-12-08).
They are licensed under MPL-2.0 ([LICENSE.md](LICENSE.md)), as upstream. The specs that use them
upstream are in `tests/functional/*.spec.*` there, one per directory name.

They are here for Conway's roadmap §4 ("Closing the gaps against web-ifc",
[design/roadmap.md](https://github.com/bldrs-ai/conway/blob/main/design/roadmap.md)), track
`ifc-t105`. In a run of published Conway 1.1683.849 against web-ifc 0.0.81 on 2026-12-08, Conway
returned no geometry for 20 of the 89 IFC files and refused to open 4.

| Directory | What it exercises | Roadmap epic |
|---|---|---|
| `primitives-and-voids`, `circular-seams-and-sphere`, `binary/ifc2x3-block.ifc` | `IfcCsgSolid`, `IfcBlock`, `IfcSphere`, `IfcRightCircularCone`, `IfcRightCircularCylinder`, `IfcRectangularPyramid`, `IfcFacetedBrepWithVoids`, circle and ellipse profiles | `ifc-122` |
| `fixed-reference-swept`, `surface-curve-swept`, `revolved-solids`, `tapered-extrusion`, `swept-disk`, `composite-curve-params`, `direction-normalization`, `derived-profile`, `hollow-rectangle`, `t-profile` | swept solids and their profiles | `ifc-121` |
| `sectioned-solid`, the `ifc4x3` files in other directories | IFC4X3-only entities | `ifc-111` |
| `face-surface`, `annotation-curve3d` | B-spline `IfcFaceSurface`, 3D annotation curves | `ifc-131` |
| `boolean-robustness`, `boolean-performance`, `intersection` | openings, difference chains, `IfcBooleanResult` with `INTERSECTION` | `ifc-140` |
| `malformed-input`, `binary`, `integers`, `step-text`, `schema-aliases` | parser limits, STEP binary and text encoding, integer range | `core-t100` |
| `issue65` | type-material colour | `ifc-170` |

`fixed-reference-swept`, `surface-curve-swept` and `boolean-performance` keep their upstream
READMEs, and `fixed-reference-swept` its IfcOpenShell reference values.
