# Lagrangian Cloud Support

Comprehensive support for Lagrangian particle clouds during adaptive mesh refinement (AMR) and load balancing (LB) operations was implemented in STFS-TUDa/blastAMR#29. This includes automatic particle remapping, particle-aware load balancing, and support for various cloud types.

## Supported Cloud Types

Since the clouds APIs are divergent, the library provides built-in support for the following OpenFOAM cloud types:

- `passiveParticleCloud` - Basic tracking particles
- `basicKinematicCloud` - Kinematic particles with forces
- `basicKinematicCollidingCloud` - Particles with DEM collisions
- `basicKinematicMPPICCloud` - MPPIC method particles
- `basicThermoCloud` - Heat transfer particles
- `basicReactingCloud` - Evaporating/reacting particles
- `basicReactingMultiphaseCloud` - Multiphase reaction particles

With the option for users to implement their own cloud type's LB support through specifying
how parcel data should be communicated. Even though this is a little bit inefficient (may
involve copying per-particle data), it's still better than no load-balancing.

## How It Works

During mesh topology changes, particles need special handling:

1. **Before refinement/coarsening**: Particle global positions are stored
2. **After refinement**: Particles are remapped to new cells from the stored positions (`cloudSupport::autoMapClouds`, using the cloud handler)
3. **Before load balancing**: Particles are distributed to target processors
4. **After redistribution**: Particles are relocated to their new cells

- Refinement and unrefinement in the same mesh update are both remapped.
- `cloudSupport: Skipping autoMapClouds: no positions stored since the last remap`: a topology change happened without stored positions; particles are not remapped.
- A cloud type without a handler gets a warning only; its particles are not remapped. Load a custom `cloudHandler` library for it.
- `cloudHandler` is read from `constant/dynamicMeshDict` only, on both routes. Optional: handlers are picked by cloud type.

This is handled automatically by the `cloudSupport` library.

## Particle-Aware Load Balancing

The `cellCount` load policy now accounts for particles when calculating processor load:

```cpp
// In dynamicMeshDict or function object configuration
loadPolicy           cellCount;

// Coefficient for particle contribution to load
// load = cellCount + particleCoeff * particleCount
particleCoeff        1.0;

// Minimum cells per processor (prevents degenerate distributions)
minCellsPerProc      5;
```


## Required Libraries

To use Lagrangian cloud support, load the following libraries in your `system/controlDict`:

```cpp
libs
(
    libamrDynamicMesh
    libamrIndicators
    libamrLoadPolicies
    libamrLagrangian        // For Lagrangian support
);
```

## Example Case

- `tutorials/particleInjection2D` showcases a simple setup of lagrangian particle clouds with AMR and LB through `adaptiveFvMesh`.
- `tutorials/MPPICcolumn` showcases MPPIC particles with load balancing (no AMR) on a moving mesh, through the function object route.
