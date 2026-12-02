# A powder diffraction peak lost its measurable contrast while a whole-pattern fit retained 21% tetragonal material

Ahmed et al. found that cooling and rewarming an iron spin-crossover powder changed the amounts of its two room-temperature crystal forms. We asked whether two nearby peaks in a laboratory copper X-ray scan could measure that change. The two peaks detected the first conversion. They gave a larger loss than the whole-pattern refinement. A second tetragonal peak near 20° lost its local contrast by the fourth cycle. A missing peak of this size would give a misleading endpoint for phase conversion in this specimen. [Primary study](https://doi.org/10.1002/anie.202416924) · [Data](https://doi.org/10.5518/1564)

## Prediction on a fresh powder

We used the full temperature series on powder AA04-1 for method development. We reserved the separate four-cycle powder AA04-2 for testing. The authors had published its whole-pattern results. Its local intensities had not been inspected for this test. We assigned the sets by specimen and compared every 300 K endpoint in the held run. Each cycle cooled the specimen to 180 K. The five endpoints are repeated measurements of one powder.

We fitted the peaks near 11.94° (triclinic) and 12.36° (tetragonal) together. Each had its own center and width, a 2:1 copper K-alpha doublet and equal Gaussian and Lorentzian areas. The fit used a quadratic background. We divided the tetragonal area by the triclinic area and normalized to the initial ratio. The comparison used tetragonal weight fraction divided by triclinic weight fraction from the source refinement, also normalized to its initial value. This tests whether relative peak response stays constant as the powder cycles.

| Completed cycles | Two-peak relative odds | Conditional 95% interval | Whole-pattern relative odds |
|---:|---:|---:|---:|
| 0 | 1.000 | Baseline | 1.000 |
| 1 | 0.347 | 0.275–0.438 | 0.537 |
| 2 | 0.225 | 0.160–0.316 | 0.459 |
| 3 | 0.170 | 0.109–0.264 | 0.380 |
| 4 | 0.133 | 0.066–0.268 | 0.443 |

The first cycle passed the predeclared threshold for detecting loss (upper bound below 0.75). It missed the absolute agreement target of 0.10 by 0.090 beyond the tolerance. The late change, cycle 4 relative to cycle 2, was 0.593 (0.275–1.279) against 0.966 from the whole pattern. The local interval extends outside the prespecified plateau range of 0.85–1.15 on both sides. It cannot distinguish a plateau from continued conversion. The reported intervals use count weighting and residual overdispersion conditional on the fitted model. They do not measure between-powder variation.

Peak shape matters. The first-cycle point result was 0.340–0.378 when we changed the fit span. A shared asymmetry improved residuals and gave 0.303. With pure Gaussian and pure Lorentzian shapes the estimates were 0.255 and 0.806. The discovery repeat at 298 K also gave an area ratio 18% above the preceding 300 K value. Near the weak line, background and tails limit area precision. A fit with free shape weights on discovery scans reached optimizer limits. The registered primary fit fixed both weights.

## A separate reflection challenges the abundance interpretation

After the held test, we examined a phase-specific pair transferred from prior synchrotron measurements. We summed native counts within 0.105° of the laboratory center, subtracting a straight background estimated from sidebands 0.14–0.20° away. At 20.01° the initial tetragonal peak gave 3,241 excess counts. After four cycles it gave −123 counts with a conditional counting standard error of 201. The authors' refinement assigned 21.301(843) wt% tetragonal material to this scan, down from 37.918(485) wt%. Their whole-pattern estimate is a comparator drawn from the same acquisition.

If the local peak responses stayed proportional to the corresponding phase amounts, the final tetragonal excess would be 3,213 counts. This prediction takes the initial 3,241 counts, multiplies by the measured increase in the 19.54° triclinic excess (7,922/3,541), and multiplies by the whole-pattern relative odds of 0.443. Thus the triclinic peak provides a local intensity reference. A change of texture or of its own profile can affect that reference.

We attempted to recover the missing contrast by shifting the final center up to 0.06° each way and using three integration widths. The largest measured excess relative to its corresponding prediction was 17.3% across 27 windows. An upper bound based on normal count errors, printed refinement errors and a conservative simultaneous correction was 90.7% after rounding upward. Increasing all standard errors by 25% raises that bound to 129%. The point values and their dependence on error assumptions are both important. This window search used the same held scans after seeing the nominal result. It needs replication on fresh powder.

Adding an initial-shaped peak of the predicted strength to the measured final background restored 3,091 excess counts (14.8 counting standard errors). An injection at 15% of the initial core gave only 1.8 standard errors. In the separate 12° fit, simulated gain and background changes recovered a median relative odds of 1.006 for unchanged peaks and 0.506 for an injected halving in 48 noisy pairs each.

## Limits and next test

The 20° result concerns a peak's excess above nearby sidebands. Broad scattering can enter those sidebands. Orientation changes, line broadening and overlapping tails can all change local contrast. The scans do not identify which mechanism caused the effect. The absolute phase fraction also depends on the whole-pattern model. These measurements do not establish a new structural state.

On fresh powder, collect full diffraction rings before cycling and after cycles two and four, with a width standard and matched exposure. If preferred orientation drives the disappearance, the missing intensity should appear in other azimuthal sectors. If broadening dominates, radial integration over the broadened line should restore more intensity than azimuthal redistribution. A separate set of specimen mounts can test the two predictions.

## Reproduction

Use base R, Python 3 and Linux command-line utilities. Run these commands from the package directory. The acquisition script verifies the pinned archive hash. The replay reads each native pattern separately, reproduces the controls and reruns the held fit with an independent linear least-squares implementation for the amplitudes.

```sh
sh files/acquire.sh /tmp/leeds-XRPD.zip
sh files/replay.sh /tmp/leeds-XRPD.zip /tmp/cu-cycle-results
```

The source version, license, grouping and binary format are in files/sources.md. Frozen predictions are in files/design.md and files/confirmation.md. The author check and clean replay are in files/author-check.md and files/central-rerun.txt. Ahmed et al. supplied the data and the original phase assignments. Codex (GPT-6) performed this analysis and wrote the report. Responsible SCI pilot role material-2.
