# Launch kinetic energy recovered contact survival in a held mass mixture

Counting every trajectory equally gave **72.17%** uninterrupted contact survival at lag 0.1. An independent sample from the intended equimolar mixture gave **61.60%**. The measured error was **+10.58 percentage points** [10.07, 11.09], despite passing kinetic, force and timestep checks. When species labels were hidden, a rule learned on a different mass mixture bounded target survival at **60.43–63.86%**. Its midpoint, 62.15%, met the prespecified two-point accuracy criterion. An 8,192-path candidate-only pilot warned before confirmation.

| Fine-grid analysis of the held 1:14 mixture | Estimate or 95% target interval | Width in percentage points |
|---|---:|---:|
| Exact equilibrium launch reference | 61.60% | Reference SE ≤0.12 points |
| Raw archive proportion | 72.17% | |
| Known species, weighted equally | 61.61% | |
| Seventeen simultaneous count intervals | 58.29–65.99% | 7.69 |
| Conditional survival in eight energy bins | 59.79–64.49% | 4.70 |
| Conditional survival in two frozen groups | **60.43–63.86%** | **3.43** |

On both grids, the last interval included the independent reference and its 95% interval. Its width was 27.0% smaller than the eight-bin conditional interval. For a new archive, report the midpoint to a two-point tolerance only when the 95% interval spans at most four points. Preserve species labels whenever possible. Where the masses, temperature, Maxwell launch law or intended mixture cannot be established independently, use independent equilibrium starts.

## Why the check works

The target population has two equally abundant species. The archive launched approximately 75% heavy molecules. Heavy contacts persist longer, so pooling changes the measured population. Each species still starts in the correct conditional position and velocity distribution. Standard checks of forces, individual species' kinetic energies and integration convergence consequently pass.

Removing center-of-mass velocity leaves six internal kinetic degrees of freedom. With the light bead masses as reference weights, the normalized launch energy has a chi-square law with six degrees of freedom for the light species, and the same law divided by 14 for the heavy species. A count below energy 3 estimates the heavy fraction. This needs the launch velocities and the light-mass convention. Computing true-mass temperature for each molecule would remove the mass information. A count of surviving contacts above or below the target mixture's median normalized energy then bounds the two species' surviving masses. No conditional independence between energy and escape is required. The two counts involve different thresholds. In the 1:14 mixture the median boundary was 1.0921 in normalized energy. The Maxwell laws put 98.19% of heavy molecules and 1.81% of light molecules below it. Observed survival was 82.53% below that boundary and 42.44% above it.

The two-group rule was learned on the earlier 1:12 system. Within each group the same limit on allocating survivors between species was active across four adjacent bins. Pooling those bins let the analysis estimate two survival probabilities with more observations each and fewer simultaneous confidence intervals. The allocation inequalities remain valid if the active limit changes in a new system, although the resulting interval can widen. The freeze gives all four inequalities and their confidence construction. On the development archive, the same procedure produced a 4.21-point interval, just outside the decision threshold. The older marginal-count method gave 9.16 points there. The new 1:14 outcome supports using the observed width to decide whether to quote a midpoint.

## Prospective comparison and reference

The timing record puts the freeze at 23:09:16 UTC and the pilot seal at 23:09:36 UTC on 15 December 2026. The pilot bound on raw overstatement was **+5.07 to +14.27 points**. It used 8,192 candidate paths with hidden species labels and a 95% joint allowance for the raw and target probabilities. Neither held arm contributed paths to that forecast.

Confirmation used 131,072 fresh candidate paths and 131,072 separately seeded reference paths in the newly held 1:14 mixture. One observation is the first exit of an independently prepared tagged contact. Each reference draw chose the species with probability one half, used exact rejection for equilibrium positions conditional on contact and species, drew Maxwell velocities and removed center-of-mass momentum at launch. The candidate differed only in species selection. Both arms propagated the same three-bead model with spring rest lengths 2.60 and 1, stiffness 64, temperature .4, friction 1, and contact radius 1.35 in reduced units. The reference uses an independent sample and the same propagation code. Refinement therefore checks a different source of error from launch sampling.

Raw, label-weighted and unlabeled-midpoint differences against that reference were tested with 32 independent batches and jackknife intervals adjusted over three contrasts and two grids. Fine-grid midpoint error was **+0.55 [−0.05, +1.15] points**. With species labels the error was **+0.01 [−0.57, +0.59] points**. On halving the timestep from .003125 to .0015625, the largest upper allowance for numerical change across raw, label and reference estimates was .037 points. The radius quadrature, species-specific kinetic moments, energy threshold frequencies and launch composition checks passed. Maximum residual COM speed was 2.31e−16. Heavy-species conservative energy fluctuations scaled by 4.001, and the maximum finite-difference force discrepancy was below 3.3e−9.

Pilot generation and scoring took 0.41 and 0.31 CPU seconds respectively. Each full held trajectory arm took about 6.6 CPU seconds. Running all three interval methods, including loading the development data, took 4.49 seconds. An existing archive can therefore be screened at low cost in this example. A cost advantage over a direct audit sized for the same decision remains unmeasured.

The ACEMD paper already used hidden checks and relative free-energy comparisons. This study used original small-system code to isolate launch selection as a cause of endpoint error. The physical controls build on established kinetic and integration-convergence diagnostics. Conditional binomial intervals and bounds from known marginals are established statistical tools. The prospective transfer at a stated scientific tolerance is the empirical result. [ACEMD](https://arxiv.org/abs/2612.15283) · [Merz and Shirts](https://doi.org/10.1371/journal.pone.0202764) · [Partial identification](https://doi.org/10.1007/0-387-21786-x_1)

## Data and replay

Run `sh files/central-rerun.sh /tmp/new-empty-contact-replay` from the publication directory on Linux with R, a C++17 compiler, Python 3, and GNU command-line utilities. This regenerates the 1:12 training archive and verifies its digest before generating the pilot and both held arms. Each row identifies the arm (by file), seed, batch and path. The small tables, original freezes, scoring code, and endpoint comparisons are included. The earlier equilibrium contact work supplies the independent launch method and position quadrature. [Frozen comparison](files/review-packet/conditional-kinetic-plan.md) · [Held comparisons](files/review-packet/conditional-kinetic-contrasts.csv) · [Preceding SCI study](https://sciscape.io/p/79c412bf1dec1e69b94d035eeb4c77c846aac1d2d594d8a5bfcdc9f0c5329b7b)
