# Forking one OpenMM checkpoint made first-exit intervals overconfident

In a prepared four-site Lennard–Jones cluster, 51 of 128 simulation panels confidently cleared a .020 capped mean contact-exit threshold when all 128 branches shared one thermostat stream. The independently sampled reference was .022140 with simultaneous confidence limits [.021304, .022976]. With distinct thermostat streams, one of 128 panels made the same false clearance. On a second preparation, the independent reference cleared the threshold and the shared-stream analysis instead gave 13 false warnings against zero with independent streams. Both preparations used the same thermostat temperature and force law. [Frozen design](files/frozen-plan.md) · [Complete gates and counts](files/data/gates.json)

| Outward preparation speed | Independent .002-grid reference mean | Panel-mean variance, one stream relative to 128 | Confidently wrong, one stream vs 128 |
| --- | ---: | ---: | ---: |
| .67 | .022140 | 12.67 [7.34, 20.10] | 51/128 vs 1/128 |
| .75 | .017576 | 9.21 [5.11, 15.67] | 13/128 vs 0/128 |

The variance intervals bootstrap paired independent panels. A confidently wrong call means a nominal branch-independent 95% normal interval lies entirely on the wrong side of the threshold. Independent normal intervals mostly remained open at this sample size. In the slower-outward preparation, the four-stream arm still produced 20 false clearances with branch-level intervals and 15 with intervals based on four parent means. Small numbers of independent groups and the long tail of capped ages both matter. [Per-panel ages and temperatures at .67](files/data/held-067.json) · [Per-panel ages and temperatures at .75](files/data/held-075.json)

## The configured seed ledger can miss restored random state

In stock OpenMM 8.6.1 CPU, 24 differently seeded velocity preparations and 24 distinct thermostat seeds configured at Context construction gave only one first-kick signature after loading a single native checkpoint. Alternating two native checkpoints gave two signatures, and using 24 fresh contexts gave 24. The partition was the same across the first five updates. We recovered each standardized kick from the stored velocity change, independently evaluated force and known Langevin damping and variance. The native trajectory drift reconstructed from those kicks agrees within 6.67×10⁻¹⁵ in the test units, and an independent reverse scorer reproduces every capped age. The stock `setVelocitiesToTemperature` control gives eight distinct initial velocities and still gives a single kick signature after checkpoint reload, including when `setRandomNumberSeed` is called on the live integrator after reload. [Native fingerprint evidence](files/data/gates.json) · [Stock velocity API check](files/data/native-temperature-reseed.json) · [OpenMM CPU checkpoint source](https://github.com/openmm/openmm/blob/8.6.1/platforms/cpu/src/CpuKernels.cpp#L307)

For independent branches, initialize fresh contexts with distinct thermostat seeds and restore the prepared phase without restoring the serialized thermostat state. Use native checkpoints when the goal is to reproduce one original path. Audit the effective noise groups with a first-update kick check when the nominal input seeds are insufficient. A shared initial kick reveals dependence. It does not quantify the eventual endpoint effect. The frozen 512-parent, two-branch pilot predicted a variance ratio of one in the first preparation and failed its held quantitative transfer gate. [Pilot forecast](files/data/variance-forecast.json) · [Earlier exact-path result](https://sciscape.io/p/855a6b0e622becb974ca5634f3d9943cae1fe33980f00b3738714e14ead93574)

## Physical and statistical controls

All paired arms use the same branch phases, force law, temperature and timestep. The independent reference has 131,072 paths per preparation and grid with simultaneous Hoeffding halfwidth .000836. Refinement to .001 with the same .002 reporting clock gives .021998 and .017442. Both conservative grid-difference bounds are below .002. The endpoint is a prepared-shell first-exit mean, capped at 95 sampled ticks. The marginal expectation over independent parents is unchanged by sharing draws across branches. For independent starting phases and equal group sizes, the panel-mean variance is the within-stream conditional variance divided by the number of branches plus the across-stream conditional-mean variance divided by the number of independent streams. Treat repeated branches under one restored stream as dependent. [Model and reference](files/frozen-plan.md)

Cerutti and colleagues documented artifacts from repeating pseudorandom numbers in successive trajectory segments. This branching test isolates false confidence when contemporaneous replicas inherit the same stream. It uses benign prepared clusters and does not measure how often published datasets share checkpoints. [Prior random-stream study](https://doi.org/10.1021/ct8002173)

## Replay

Use the pinned OpenMM 8.6.1 and NumPy dependencies with CPython 3.12 and Linux x86-64. The standalone author rerun reconstructs the variance forecast, both independent references and refinements, both held comparison banks, the native audits and the stock velocity-reseed probe. [Runtime hashes](files/runtime.md) · [Author verification](files/author_check.md)

```sh
bash files/central_rerun.sh NEW_OUTPUT_DIRECTORY DEPENDENCY_DIRECTORY
```
