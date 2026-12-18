# Testing

Tests use [foamUT](https://github.com/FoamScience/foamUT) (Catch2) plus [rapidcheck](https://github.com/emil-e/rapidcheck) property tests.

## Setup

```sh
source /usr/lib/openfoam/openfoam2506/etc/bashrc   # your OpenFOAM
mkdir -p $FOAM_USER_LIBBIN
./Allwmake
tests/installRapidcheck          # installs to $FOAM_USER_LIBBIN/rapidcheck

export FOAM_FOAMUT=/tmp/foamUT
git clone https://github.com/FoamScience/foamUT $FOAM_FOAMUT
ln -s "$PWD"/tests/adaptiveFvMeshTests "$FOAM_FOAMUT/tests/adaptiveFvMeshTests"
rm -rf "$FOAM_FOAMUT/cases" "$FOAM_FOAMUT/tests/exampleTests"
cp -r tests/testCases "$FOAM_FOAMUT/cases"
```

## Run

```sh
cd $FOAM_FOAMUT
./foamut                                   # serial
./foamut --parallel --order decl           # parallel
```

- `--order decl`: every rank must run test cases in the same order. Catch2's default random order is seeded per rank and can deadlock.
- `CATCH_TIMEOUT` (seconds, foamUT default 60, CI uses 120): limit per test library and case.

## Property tests

- `RC_PARAMS` controls rapidcheck, e.g. `RC_PARAMS="max_success=200"`.
- Default: `max_success=20`, so a run fits the CI timeout.
- In parallel, the master picks the seed and shares it. Reproduce a failure with the `seed=` it prints.

## Test cases (`tests/testCases`)

| Case | Mesh |
|------|------|
| `hex2D`, `hex3D` | hexahedra |
| `poly2D` | 2D Voronoi polygons |
| `poly3D` | planar polyhedra |
| `tet2D`, `tet3D` | triangles / tetrahedra |
| `hexCoarse*`, `polyCoarse*`, `tetCoarse*` | coarse 1 m meshes for deep refinement |
| `polySliverCoarse3D` | polyhedra with sliver cells |
| `overset2D` | overset |

The generated `poly*` and `tet*` cases use `writePrecision 16`: at 6 digits, `decomposePar` moves points and decomposed results drift from serial ones.
