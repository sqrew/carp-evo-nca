# `carp-evo-nca` — Neuro-Morphogenesis, Organ DAGs, Hox / Graph-NCA & Baldwin/Lamarck Evolution

Standalone evolutionary morphogenesis and neuroevolution library built on `carp-nn`, featuring 18-bit topological organ DAGs, evolvable Hox / Graph-NCA developmental regulators, prior-anchored Baldwin/Lamarck skill inheritance, `wave_lenia`'s Edge-of-Chaos viability probe calibrator, and Dawn/Tint-strict WebGPU (`WGSL`) compute generators.

## Modules

- **`topo_dag.carp` (`OrganGene`, `TopoDag`)**: Lossless 18-bit `pack-topo(parent:7, role:4, partner:7)` integer & float codec, parent cycle/bounds sanitizer, reclaiming free-slot allocator, transitive $O(N)$ subtree cascade-severing (returning a `Uint64` severed node mask), and live disuse apoptosis leaf pruning.
- **`hox_nca.carp` (`HoxBudSpec`, `HoxNca`)**: Evolvable $F \times C$ Hox / Graph-NCA developmental regulator mapping `(hox_ap, polar_dv, mech_stress, wound_signal)` + metameric AP cosine wave to organ differentiation fates, bilateral sagittal mirror-twin induction, and speculative dream-bud complexity-hurdle acceptance.
- **`evo_pop.carp` (`EvoMember`, `EvoPop`)**: Steady-state tournament & alpha-replacement population manager, prior-anchored Baldwin/Lamarck weight inheritance (`mix(parent_learned_w, innate_prior_w, anchor_k) + mutation`), log-normal + heavy-tailed saltational stature mutation (`0.30 m .. 10.80 m`), and `wave_lenia`'s **Edge-of-Chaos Viability Probe Calibrator** (`calibrate-net-probes!`).
- **`evo_wgsl.carp` (`EvoWGSL`)**: Composable Dawn/Tint-strict WGSL functions and compute kernels for 18-bit `pack_topo`, Hox-NCA evaluation, prior-anchored Lamarckian inheritance, and Edge-of-Chaos probe calibration.

## Running Tests

```bash
CARP_DIR=/home/sqrew/Desktop/Carp-fork /home/sqrew/.local/bin/carp -x --log-memory test/evo_nca_test.carp
```
