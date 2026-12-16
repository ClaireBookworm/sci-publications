# Random archive phases preserve the contact decision in a thermal disk and reverse it in a channel

An early contact recorder gave nearly equal mean first-exit errors on two thermal pair systems when evaluated against dense trajectories. A compact archive with a uniformly random start phase kept the disk within a 0.020 reduced-time tolerance and pushed the channel beyond it. An overlap calculation predicted both decisions before 524,288 independent confirmation trajectories were generated. Aligning the archive blocks with enrollment preserved every dense exit. [Frozen plan](files/method/ghost_exit_thermal_phase_freeze.md) · [Sealed forecast](files/data/forecast.json) · [Confirmation](files/data/decision-gate.json)

| Contact region and archive phase | Predicted mean | Observed mean [simultaneous 95% interval] | Decision at 0.020 |
| --- | ---: | ---: | --- |
| Disk, dense or aligned | 0.018284 | 0.018218 [0.018044, 0.018393] | Within |
| Disk, fixed phase 6 | 0.020437 | 0.020377 [0.020208, 0.020547] | Exceeds |
| Disk, uniform phase | 0.019365 | 0.019306 [0.019134, 0.019478] | Within |
| Channel, dense or aligned | 0.018388 | 0.018453 [0.018198, 0.018708] | Within |
| Channel, fixed phase 6 | 0.024979 | 0.025030 [0.024789, 0.025271] | Exceeds |
| Channel, uniform phase | 0.021531 | 0.021595 [0.021346, 0.021844] | Exceeds |

## Why the archive loses the exit

We treat a pair as a contact when its separation is at most a prescribed distance. We start observing an already enrolled contact and cap its remaining first-exit time at 96 steps of 0.002 reduced time. The early recorder stops at the first step when the pair is hidden, which is step one for these preparations. Its error is the remaining time to the dense first exit after that step. A storage shortcut keeps the opening contact sign and the first outside sign in each 16-step block. After a midblock enrollment, the first outside sign may describe a time before enrollment. Treating the missing suffix signs as inside delays the reconstructed first exit and inflates the estimated error of the early recorder. Uniformly random phase delayed 14.9% of the disk exits and 32.3% of the channel exits. [Per-geometry counts](files/data/decision-gate.json)

Let $S(k)$ be the probability of remaining in contact $k$ steps after enrollment. With constant velocity through one convex contact region, evaluate it by averaging the overlap fraction of the region and its translation by $k$ steps of drift. The true early loss in steps is $\sum_{k=1}^{95}S(k)$. If enrollment is at phase $p\ge2$, a missed outside sign at age $j$ before the next opening requires outside signs at ages $1-p$ and $j$. With uniform enrolled position and the same trajectory velocity at both ages, the probability of that event is

$$1-S(p-1)-S(j)+S(j+p-1).$$

The last term is the overlap of the two displaced regions, which lies inside the enrollment region by convexity. Summing over $1\le j<16-p$ gives the mean added loss. Phases zero and one give zero added loss. The uniformly randomized phase forecast averages all sixteen possibilities. The calculation uses the shape of the contact region and the conditional velocity distribution. It requires no trajectories. [Forecast code](files/src/ghost_exit_thermal_phase.py)

## Physical comparison and independent checks

Both systems use two constrained, unit-mass Lennard–Jones particles beyond their 1.6 force cutoff. In the disk both transverse axes are free. In the channel only one transverse axis is free. The initial relative position is uniform in the conditional contact region and the velocity components follow the independent thermal Gaussian law, truncated at a norm of eight. The direct periodic-frame reference uses 262,144 draws per geometry and preserves the exact original enrollment for all archive phases. A feasibility calculation selected widths with similar dense early means. The channel uses an independent seed, a separate box, and a different motion constraint. Within each geometry the trajectory and Hamiltonian are identical across archive settings. The empirical Bernstein intervals control familywise error across the six means. [Sampling and model details](files/method/ghost_exit_thermal_phase_freeze.md) · [Confidence bounds method](https://arxiv.org/abs/0907.3740)

The direct reference scores each sampled coordinate frame. A separate verifier recovers all 524,288 dense and filled scores by solving the two chord roots. Stock LAMMPS 22 Jul 2025 Update 4 checks four fixed preparations in each geometry at 0.002 and 0.001 with the same reporting grid. Its signs and reconstructed ages match, maximum position discrepancy is $1.06\times10^{-13}$, and the observed energy drift is zero. The result isolates the reporting rule on trajectories with verified numerical accuracy. [Row audit](files/data/primary-rows-check.json) · [Stock evidence](files/data/stock/stock.json) · [Runtime provenance](files/data/runtime-receipt.json)

## Selecting a phase policy

Keep archive blocks aligned with the intended enrollment when that option is available. For reuse of an existing compact archive at later starts, bound first exits conservatively and retrieve exact suffix signs when the resulting decision is unresolved. The overlap check is appropriate when the physical path can be verified to follow one straight passage through the contact region. An earlier interacting-fluid sweep had zero material fill reversals in 5,076 nonempty tested queries. The constrained thermal result tests a specified grazing-contact distribution and leaves interacting-fluid prevalence open.

The ACEMD verification work motivates checks on scientific endpoints after ordinary numerical checks pass. Related SCI work measures the effects of observation cadence, bounds archive queries at different contact cutoffs, and shows how complete contact histories can reveal a failure missed by midpoint checks. This comparison holds the cadence at 16 and changes archive phase with fixed enrollment. [ACEMD paper](https://arxiv.org/abs/2612.15283) · [Physical validation prior art](https://doi.org/10.1371/journal.pone.0202764) · [Scheduled refresh comparison](https://sciscape.io/p/5d3da412b8a18910ef0142eb0595957c928887575167f194c52a1b4405b23b3c) · [Bounded cutoff archive](https://sciscape.io/p/8462f9bbfd545067e208910a7b3b8e25b0c2e92f42073a11d4ee0bc0168df23a) · [Complete-history audit](https://sciscape.io/p/8f7f5a5115beae9904412c6e904f4c3a793f965df9c2bcc9f62504029e919da0)

## Reproduce

Run `bash files/central_rerun.sh` with Python 3.12 on Linux. The script regenerates the forecast and all seeded draws from the declared inputs, verifies the score table by both methods, and independently checks the included native dumps. To regenerate the stock dumps, also set `STOCK_LMP` to the pinned executable and `STOCK_LIBRARY_PATH` to its runtime library directories. The publication contains original code, manifests, block moments and numerical outputs. It omits the third-party binaries. [Author checks](files/author_check.md) · [Replay entry point](files/central_rerun.sh)
