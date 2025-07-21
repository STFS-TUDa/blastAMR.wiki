# Common/known current issues

## General issues

- The library is not thoroughly tested against all decomposition methods yet. So, if you encounter problems related to load-balancing, try a different decomposition method (`scotch` and `hierarchical` are preferred).
- There are verified issues of the Load-balancer with some specific boundary conditions. These usually must be fixed on the BC side.

## Post-processing related issues

### Reconstruction fails


### Issues with surface sampling

## Pre-processing related issues

### Support for refinement from `snappyHexMesh` and friends
