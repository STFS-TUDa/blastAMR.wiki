# Overset Support

AMR/LB on overset meshes. Example tutorials: `oversetRotatingSquare`, `oversetHeatTransfer`.

## Mesh

```cpp
// constant/dynamicMeshDict
dynamicFvMesh   adaptiveOversetFvMesh;
adaptiveOversetFvMeshCoeffs
{
    // same options as adaptiveFvMesh, see Options Reference
}
```

Library: `libamrDynamicFvMesh`.

## Overset handler

Selected automatically on meshes with an overset patch. It remaps the overset `zoneID` on refinement and balancing.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `oversetHandler` | word | built-in | `none` disables it; custom handlers register by name |
| `protectZones` | wordRes | `()` | Cell zones never refined |

- Hole cells and `protectZones` cells are never refined.
- A buffer band (`nRefinementBufferLayers + maxRefinement - 1` layers) around them keeps the refiner's buffers away, from the first adaptation on.
- Cells moved by a motion solver must be in `protectZones`: OpenFOAM places new points as if the motion were a pure scaling, so refined moving cells tangle under rotation. Refine the background around the body instead.

## Load policy: `cellCountWithOverset`

Weights cells by overset type. Library: `libamrLoadPolicies`.

| Option | Default |
|--------|---------|
| `holeWeight` | `0.01` |
| `interpolatedWeight` | `1.0` |
| `porousWeight` | `1.0` |
| `specialWeight` | `1.0` |

Its imbalance reads much higher than `cellCount`'s: raise `allowableImbalance` when switching (tutorials use `0.05`) but this is at the moment unproved to provide any tangible speedup; experimental state at best.

## Limitations

- AMR through the `loadBalancedAMR` function object needs `adaptiveOversetFvMesh`; on a stock `dynamicOversetFvMesh` it balances only.
