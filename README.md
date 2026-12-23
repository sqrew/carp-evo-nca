# `carp-evo-nca` — Topological Assembly DAGs, Developmental `GraphNca` & Prior-Anchored Neuroevolution

Domain-agnostic developmental graph-NCA, topological DAG, and neuroevolution library built on `carp-nn` for modular robotics, 3D truss/frame CAD assemblies, fluid/conduit networks, and artificial developmental systems, with Dawn/Tint-strict WebGPU (`WGSL`) compute shader generators.

## Modules

- **`topo_dag.carp` (`TopoNode`, `TopoDag`)**: Lossless 18-bit `pack-topo(parent:7, kind:4, partner:7)` integer & float codec, generic structural node-kind tags (`kind-root`, `kind-link`, `kind-hinge`, `kind-effector`, `kind-sensor`, `kind-surface`, `kind-conduit`, `kind-anchor`, plus arbitrary user `0..15` kind IDs), parent cycle/bounds sanitizer, reclaiming free-slot allocators, transitive $O(N)$ subtree cascade-severing (returning a `Uint64` severed node mask), and low-utilization leaf pruning (`prune-underutilized-leaves!`).
- **`hox_nca.carp` (`BudRule`, `BudProposal`, `GraphNca`)**: Parameterized $F \times C$ developmental graph-NCA regulator taking arbitrary `n-channels` local node signals + spatial/harmonic wave features (`eval-positional-features`) and mapping arbitrary `n-fates` via configurable `BudRule` production templates, with configurable symmetry operators (`sym-none`, `sym-anti-phase`, `sym-in-phase`) and complexity-regularized structural expansion gates (`accept-expansion?`).
- **`evo_pop.carp` (`ScalePrior`, `EvoMember`, `EvoPop`)**: Steady-state tournament & elite-replacement population manager, prior-anchored Baldwin/Lamarckian weight inheritance (`inherit-prior-anchored!`), configurable log-scale priors (`ScalePrior`), and an arbitrary-dimension **Active/Quiescent Contrast Probe Calibrator** (`calibrate-net-probes!`).
- **`evo_wgsl.carp` (`EvoWGSL`)**: Composable Dawn/Tint-strict WGSL functions and parameterized compute kernels (`graph-nca-topo-compute-wgsl-cfg`, `inheritance-calibrator-compute-wgsl-cfg`).

## Running Tests

```bash
CARP_DIR=/home/sqrew/Desktop/Carp-fork carp -x --log-memory test/evo_nca_test.carp
```
