# Common/known current issues

## General issues

- Tests balance with `hierarchical`; tutorials also use `scotch` and `simple`. Try another method if balancing misbehaves.
- `Decomposition method <m> assigned cells to no valid processor; skipping this balance.`: the balance is skipped, the run goes on. With `hierarchical`, one deeply refined cell kept whole can empty a slab; use `scotch`.
- There are verified issues of the Load-balancer with some specific boundary conditions, e.g. custom BCs reading case files in their constructors ([#14](https://github.com/STFS-TUDa/blastAMR/issues/14)). These usually must be fixed on the BC side. `codedFixedValue` and `codedMixed` are handled by the library ([#37](https://github.com/STFS-TUDa/blastAMR/issues/37), fixed).

## Runtime messages

- `Left N cells unrefined: splitting them would invert a face pyramid`: `polyRefiner` skips 3D splits that would make invalid cells (sliver or badly shaped polyhedra). Expected on poor meshes.
- `Left N split points refined: merging their cells would invert a face pyramid`: same for unrefinement.
- `directionalRefiner runs in parallel on hex meshes only`: use `hexRefiner`/`polyRefiner`, or run in serial.
- `Illegal refineInterval 0` (also unrefine/balance): intervals must be ≥ 1.

## Restarts

Refinement data (cell and point levels, refinement history, `baseCellLevel`, `basePointLevel`) is written with the mesh at each write time, so restarts from any time directory keep the levels.

## Post-processing related issues

### Reconstruction fails

See Issue [#7](https://github.com/STFS-TUDa/blastAMR/issues/7)

### Issues with surface sampling

The crash after load balancing reported in Issue [#10](https://github.com/STFS-TUDa/blastAMR/issues/10) is fixed. If `surfaceFieldValue` function objects still use stale faces after LB, set `expireSampledSurfacesOnLB true;`.

## Pre-processing related issues

### Support for refinement from `snappyHexMesh` and friends

`blastAMR` has thin support for refinement history produced by other tools. Due to the differences in the way these histories are generated, full support is difficult to achieve so:
- Use `hexRefiner` when you process your base mesh with `snappyHexMesh` if you want the refinements to count.
- Delete `cellLevel` and `pointLevel` files from the `polyMesh` folder for `blastAMR` to consider all initial cells to be at level 0.

See PR [#22](https://github.com/STFS-TUDa/blastAMR/pull/22)

### Unrefinement floor: `baseCellLevel` / `basePointLevel`

To prevent the runtime AMR from undoing refinements that were baked into the base mesh (typically by `snappyHexMesh`), both refiners enforce an unrefinement *floor* per cell. A cell is protected from unrefinement when `cellLevel[cell] <= baseCellLevel[cell]`. The floor is read from `constant/polyMesh/baseCellLevel` (and `basePointLevel`) when present, and defaults to all zeros when absent.

The files are auto-written with the mesh they belong to (the time directory's `polyMesh` once the mesh has changed, `constant/polyMesh` with `updateMesh -overwrite`), so once they exist they are honored on every subsequent run, restarts included.

**SHM workflow:** if you want to protect SHM-produced refinement, write `baseCellLevel` and `basePointLevel` to `constant/polyMesh` once after meshing — for example by copying the current `cellLevel` / `pointLevel`:
```sh
cp constant/polyMesh/cellLevel  constant/polyMesh/baseCellLevel
cp constant/polyMesh/pointLevel constant/polyMesh/basePointLevel
```
After that, the runtime AMR is allowed to refine further but can never unrefine below the recorded SHM levels.

**Pre-AMR refinement loop workflow:** the typical `Allrun` pattern for blastAMR tutorials runs `updateMesh` several times before the parallel solver starts, to wrap the interface in fine cells. These cells **must remain unrefinable** so that AMR can release them once the interface moves away. Do **not** write `baseCellLevel` / `basePointLevel` for this workflow — the default zero floor is what you want. If a stale `baseCellLevel` / `basePointLevel` is sitting in `constant/polyMesh` from an earlier run, delete it before the pre-AMR loop, or run `Allclean`, which removes `constant/polyMesh` entirely (via `cleanCase0`) when it holds no `blockMeshDict`.

> **Historical note (≤ commit `aabbcfe`):** earlier versions of the library auto-captured the *current* cell levels as the floor when no `baseCellLevel` file was found on disk. Combined with the pre-AMR loop, this silently locked every pre-refined cell, so AMR could never unrefine them once the interface moved. The default is now an all-zero floor; SHM users must write the file explicitly as shown above.

### Turbulence models using `wallDist` (e.g. `kOmegaSST`) are incompatible with load balancing for now

See Issue [#5](https://github.com/STFS-TUDa/blastAMR/issues/5)
