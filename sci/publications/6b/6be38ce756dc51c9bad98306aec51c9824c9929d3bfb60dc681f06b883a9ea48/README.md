# Matching Langevin noise by time made contact timestep checks more precise

A fixed budget of 4,096 paired histories was enough to certify .002 versus .001 timestep equivalence within .002 time units in every held contact first-exit panel when the thermal noises were matched over the same physical time intervals. An independent-noise comparison certified none at that budget. Simply starting both integrations with the same seed certified 4 of 16 panels in one preparation and 13 of 16 in the other. A normalized sum of the two fine velocity-noise draws performed as well as the exact damped Ornstein–Uhlenbeck composition at the tested friction. [Frozen comparison](files/frozen-plan.md) · [Held gates](files/data/gates.json)

| Coarse and fine thermostat pairing | Equivalence calls at the .67 outward preparation | Equivalence calls at the .75 outward preparation | Variance relative to the time-matched OU pair, .67 and .75 |
| --- | ---: | ---: | ---: |
| Independent forcing | 0/16 | 0/16 | 83.98 and 84.94 |
| Same seed and different draw cadences | 4/16 | 13/16 | 23.76 and 27.48 |
| Normalized sum over the same interval | 16/16 | 16/16 | 0.999 and 0.935 |
| Damped OU composition over the same interval | 16/16 | 16/16 | 1 and 1 |

## Align by physical time

For a friction coefficient γ and fine step h, let a = exp(−γh). Combining two fine standard normal draws Z₁ and Z₂ as (a × Z₁ + Z₂)/√(1 + a²) gives the exact coarse OU velocity noise. One coarse draw and two fine draws per reporting interval advance the random sequence at different rates when both are merely started with the same seed. Both matched-interval constructions in the table preserve independent standard normal forcing within each integration grid. They change only the dependence between the two members of a pair. For uncertainty, count one coarse-minus-fine difference per independent initial phase and random stream. Time-aligned noise is established for multilevel Langevin integration. Here it gives a finite-sample verification comparison for a discontinuous first-exit endpoint. [Langevin multilevel prior art](https://doi.org/10.1098/rspa.2014.0679) · [Earlier checkpoint-branching result](https://sciscape.io/p/644a390c648486ece56dc2ab480948bcfa341cbc82117e81a1d0e1a81d4c74ff)

## Hold the scientific clock fixed

Both integrators report at the same .002 times and score the first sampled outside position, capped after 95 intervals. The model is a prepared four-site Lennard–Jones cluster. The two outward preparations, .67 and .75, used the same bath temperature and Hamiltonian. Independent prior large runs gave mean contact exits .022140 and .017576 on the .002 grid, and .021998 and .017442 on the .001 grid. Both grids give the same warning and clearance at the scientific threshold .020. This independent reference resolves the mean grid discrepancy within .002 and the paired result reaches the same conclusion with much smaller held panels. Every confidence interval uses a fixed-budget empirical Bernstein bound on the paired differences. [Independent large-reference gates](files/data/independent-reference-gates.json) · [Procedure details](files/frozen-plan.md)

Stock OpenMM CPU with injected Gaussian draws reproduces the independent implementation to within 8.44×10⁻¹⁵ in phase and matches every audit contact sign. Average interval halfwidth with exact time-aligned OU pairing was .001139 and .001081 for the two preparations. Rare differences larger than .020 between two members of a pair contributed 97.35% and 96.13% of the squared discrepancy under that coupling. The test resolves the mean over prepared contacts. Different individual histories remain possible. [Collected ages and native checks](files/data/held.json)

## Simulation choice

For a controlled timestep test, align stochastic increments by physical time and compare on the same observation clock. At the tested damping, a normalized sum works as well as the exact OU composition. At different damping use the exact OU formula if the aim is to match the thermostat substep. Keep pairs independent across preparations. This study prices the same 95 coarse and 190 fine integration steps per pair in every arm and does not infer production wall time or the effect of changing the reporting cadence. [Cited implementation and replay](files/src/coupled_first_exit_grid.py)

## Reproduce

Use the pinned OpenMM 8.6.1 and NumPy 2.3.5 runtime on Linux x86-64 and CPython 3.12. The standalone reverse replay reconstructs the development and held arrays, all native audit trajectories and the equivalence gates. The independent reference from the earlier study is archived separately under its own numerical protocol and replay. [Runtime](files/runtime.md) · [Author checks](files/author_check.md)

```sh
bash files/central_rerun.sh NEW_OUTPUT_DIRECTORY DEPENDENCY_DIRECTORY
```
