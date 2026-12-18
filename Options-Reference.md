# AMR/LB Options Reference

This page documents all configuration options for the blastAMR library. These options apply to both the `adaptiveFvMesh` route (configured in `constant/dynamicMeshDict`) and the `loadBalancedAMR` function object route (configured in `system/controlDict`).

## AMR Settings

These options control the adaptive mesh refinement behavior:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `refiner` | word | `hexRefiner` (required on 1D meshes) | Refinement engine: `hexRefiner`, `polyRefiner` or `directionalRefiner` |
| `errorEstimator` | word | required | Cell selector: `delta`, `coded`, etc. See [ErrorEstimatorOptions](ErrorEstimatorOptions) |
| `maxRefinement` | label | required | Maximum refinement level |
| `maxCells` | label | `labelMax` | Maximum total cell count |
| `refine` | bool | `true` | Enable mesh refinement |
| `unrefine` | bool | `true` | Enable mesh unrefinement |
| `refineInterval` | label | `1` | Timesteps between refinement checks (≥ 1) |
| `unrefineInterval` | label | `refineInterval` | Timesteps between unrefinement checks (≥ 1) |
| `beginRefine` | scalar | `0` | Simulation time (s) to start refinement |
| `endRefine` | scalar | `GREAT` | Simulation time (s) to stop refinement |
| `beginUnrefine` | scalar | `0` | Simulation time (s) to start unrefinement |
| `endUnrefine` | scalar | `GREAT` | Simulation time (s) to stop unrefinement |

## Cell Selection (Error Estimator) Settings

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `lowerRefineLevel` | scalar | required | Lower bound for refinement |
| `upperRefineLevel` | scalar | `GREAT` | Upper bound for refinement |
| `unrefineLevel` | scalar | required | Lower bound for unrefinement |
| `upperUnrefineLevel` | scalar | `GREAT` | Upper bound for unrefinement |
| `nBufferLayers` | label | `0` | Buffer layers (used if specific ones not set). `polyRefiner` raises refinement layers to 3 (2D) and unrefinement layers to 2, with a warning |
| `nRefinementBufferLayers` | label | `nBufferLayers` | Buffer layers for refinement |
| `nUnrefinementBufferLayers` | label | `nBufferLayers` | Buffer layers for unrefinement |
| `protectedPatches` | wordList | `()` | Patches protected from refinement |
| `nPatchesBuffers` | label | `1` | Layers of cells protected next to protected patches. Protected patch cells stay unrefined under refiner buffers |

## Refiner-Specific Settings

| Option | Refiner | Default | Description |
|--------|---------|---------|-------------|
| `direction` | `directionalRefiner` | required (not 1D) | `x`, `y` or `z` |
| `useGeoCut` | `directionalRefiner` | `false` | Geometric cell cutting instead of hex cell loops |

- `directionalRefiner` in parallel needs an all-hex initial mesh (fatal error otherwise).
- `polyRefiner` skips 3D splits and merges that would invert a face pyramid; see [Common issues](Common-Issues).

## Load Balancing Settings

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `balance` | bool | `false` | Enable load balancing |
| `allowableImbalance` | scalar | `0.2` | Imbalance threshold (0.2 = 20%) |
| `balanceInterval` | label | `refineInterval` | Timesteps between balance checks (≥ 1) |
| `beginBalance` | scalar | `0` | Simulation time (s) to start balancing |
| `endBalance` | scalar | `GREAT` | Simulation time (s) to stop balancing |
| `loadPolicy` | word | `cellCount` | `cellCount`, `cpuLoad`, `cellCountWithOverset` ([Overset](Overset)) |
| `method` | word | from `decomposeParDict` | Decomposition method override; its `<method>Coeffs` can go here too. Same method as `decomposeParDict`: its coefficients are kept |

## Load Policies

The `loadPolicy` option controls how processor load is calculated for determining imbalance.

### cellCount (Default)

Simple cell-based load balancing. The load is the number of cells per processor.

When Lagrangian clouds are present, particle contribution can be included:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `particleCoeff` | scalar | `1.0` | Particle weight in load calculation |
| `minCellsPerProc` | label | `5` | Minimum cells per processor |

The load is calculated as: `load = cellCount + particleCoeff * particleCount`

See [Lagrangian Cloud Support](Lagrangian-Support) for more details.

### cpuLoad (Advanced)

CPU time-based load balancing. Measures actual computational time (excluding MPI communication) to determine processor load imbalance.

> [!CAUTION]
> The `cpuLoad` policy requires **LD_PRELOAD** to intercept MPI calls. Loading `libamrCPULoad.so` **overrides MPI calls even if you don't use cpuLoad** for load balancing! This is necessary for accurate timing but affects all MPI operations in your simulation.

#### Required PRELOAD Command

```sh
LD_PRELOAD="$FOAM_USER_LIBBIN/libamrLoadPolicies.so $FOAM_USER_LIBBIN/libamrCPULoad.so" yourSolver
```

**Library loading order matters** - `libamrCPULoad.so` must load before MPI libraries. If MPI call interception isn't working (null load), the solver will abort with an error after a few timesteps.

#### cpuLoad-Specific Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `maxLBCycleLength` | label | `50` | Timesteps over which load is measured before reset |
| `timeUnit` | word | `milli` | Reporting unit: `nano` (`ns`), `micro` (`us`), `milli` (`ms`); anything else is an error |

#### Example Configuration

```cpp
loadPolicy          cpuLoad;
maxLBCycleLength    50;      // Measure load over 50 timesteps, should be a multiplier of balanceInterval
timeUnit            milli;   // Report in milliseconds
```

#### How cpuLoad Works

1. MPI calls (Send, Recv, Allreduce, Barrier, etc.) are intercepted to measure communication time
2. Computational load = wall-clock time − MPI communication time
3. Imbalance is calculated as deviation from ideal average load across processors
4. Load statistics are reset every `maxLBCycleLength` timesteps
5. Cell weights for the decomposition = this rank's cost per cell / average cost per cell, so cells move away from slow ranks

## Advanced Settings

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `correctFluxes` | List | `()` | Flux correction mappings |
| `expireSampledSurfacesOnLB` | bool | `false` | Expire sampled surfaces after LB |
| `dumpLevel` | bool | `false` | Write cellLevel/pointLevel fields |
| `protectRefinementHistory` | bool | `false` | Protect refinement history |
| `refineProbes` | bool | `true` | Always refine cells containing `probes` function object locations |

### Flux Correction

To specify how fluxes should be reconstructed on new faces:

```cpp
correctFluxes
(
    ( phi none )        // Don't correct phi
    ( phi U )           // Reconstruct phi from velocity U
);
```

## Route-Specific Differences

| Feature | adaptiveFvMesh | loadBalancedAMR FO |
|---------|----------------|-------------------|
| Configuration file | `constant/dynamicMeshDict` | `system/controlDict` |
| Mesh type | Built-in (replaces dynamicFvMesh) | Works with any dynamicFvMesh |
| Mesh motion support | No | Yes |
| Default `balance` | `false` | `false` |
| Execution timing | First `mesh.update()` call | Function object execution |
