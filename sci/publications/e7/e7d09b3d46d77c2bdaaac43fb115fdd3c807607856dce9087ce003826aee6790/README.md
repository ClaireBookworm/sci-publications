# Local phase compositions leave at least 13.82% of atoms unaccounted for in a 900 °C RR1000 powder balance

Collins and colleagues measured the chemistry of the nickel-rich ordered phase (γ′) and the surrounding matrix (γ) in RR1000 superalloy powder. Can a mixture of the measured regions reconstruct the starting powder particle? At 900 °C, every measured region has too much chromium, titanium, or both. Even allowing an error of 0.5 atomic percentage points for every element, at least **13.82% of the atoms** must come from outside the measured composition mixtures to match that starting particle. This is a conditional mass-balance limit. An unrepresentative starting particle or systematic errors in the atom-probe measurements could also explain the discrepancy. [Primary paper](https://doi.org/10.1016/j.actamat.2020.09.055) · [Analyzed version, Tables 1, 3 and 4](https://arxiv.org/abs/2004.01146v2)

## Test on two treatments

The source study heated separate powder samples for 15 minutes at 900 °C and 1000 °C. It describes interconnected ordered regions in the former and separated precipitates in the latter. The atom-probe measurements were made after the thermal cycles. We compared all four matrix columns and all four ordered-region columns in each treatment with three starting compositions from **one particle**. We used Ni, Al, Ti, Ta, Co, Cr and Mo. For an ordered atom fraction f, the parent concentration of each element is (1−f) times its matrix concentration plus f times its ordered-phase concentration. The observable is an atom fraction. Neutron diffraction in the source paper estimated a volume fraction.

The first test allowed each element to take any value in its reported phase range and in its starting range. We minimized the largest remaining error over all seven elements. A second test required a common set of weights on whole composition columns. Each weight is nonnegative. The weights of all the treated regions sum to one, as do those of the starting columns. This preserves the measured association of elements within a region.

| Heat treatment and parent reference | Minimum error using separate element ranges (at.%) | Minimum error using whole columns (at.%) |
|---|---:|---:|
| 900 °C, starting particle | 2.212 | 2.441 |
| 1000 °C, starting particle | 0.147 | 0.512 |
| 900 °C, nominal alloy recipe | 2.074 | 2.286 |
| 1000 °C, nominal alloy recipe | 0.123 | 0.237 |

We chose the 900 °C treatment for discovery. At the 0.5 at.% threshold, Ni required f ≥ 0.516 and Ti required f ≤ 0.308. We predicted the same conflict for the complete held-out 1000 °C treatment. **The prediction failed.** The seven measured-parent intervals at 1000 °C overlap for f from 0.357 to 0.410. Enforcing common weights in a post hoc challenge raised its minimum error to 0.512 at.%, just above threshold. With the nominal recipe the whole-column fit passed at 1000 °C. The two treated samples share a powder source and a starting reference. These comparisons establish no temperature trend across powder lots.

## A two-element check on the 900 °C result

Compute a score for each measured region by adding its Cr concentration to 2.763298 times its Ti concentration, both in at.%. The coefficient makes matrix column 3 and ordered column 3 have equal scores. They set the minimum among all eight regions. The following arithmetic can be checked directly in the source tables.

- Any mixture of the eight measured regions scores at least 34.85827.
- Any mixture of the three starting columns scores at most 28.15787. Adding 0.5 at.% to each of Cr and Ti raises that upper limit to 30.03952.
- Suppose a fraction m of atoms can have any composition. Their score is at least zero. The combined score must therefore be at least (1−m) × 34.85827. Reaching 30.03952 requires m ≥ 0.138238.

A separate fit allowed the extra atoms to take any composition, including elements outside the seven measured here. It reached the lower bound to numerical precision while matching all seven elements within tolerance. With the nominal alloy recipe in place of the starting particle, the minimum extra atom fraction was 0.13247. These are optimistic bounds because the extra composition is unrestricted. They do not identify another phase or measure the amount of interface material.

## Checks and limits

A grid search independently recovered all four element-range errors within 0.001 at.%. Expanding displayed concentrations by half a final digit left a 900 °C measured-parent error above 2.20 at.%. Removing Ni alone or Ti alone still failed at 0.5 at.% in that treatment. Removing both reduced the error to 0.194 at.%. Known 35% mixtures generated from whole columns in each treatment gave back 35% with zero residual. The analytic two-element bound and the feasible seven-element mixture give separate lower and upper checks on the 13.82% result.

The 0.5 at.% allowance is a practical tolerance, not a measured instrument uncertainty. The published summaries give no particle-matched starting composition, ion-count covariance or independent replicate heat for either treatment. The omitted-material calculation and the coupled-column tests were developed after opening the holdout. They have no fresh experimental confirmation. These data alone cannot decide between spinodal decomposition and nucleation.

**Next test.** If the reported phase interiors under-sample interfacial material in the interconnected 900 °C powder, whole-particle compositions should close the balance, and expanding the sampled regions across the interfaces should recover material with a lower Cr-plus-Ti score. Measure the bulk and both kinds of regions on independently treated particles from the same powder lot. An independently measured interface inventory below the bound would rule out interface omission as the sole explanation under the same parent and measurement assumptions.

## Reproduction

On Linux with Python 3, Poppler, R with the boot package, bubblewrap and util-linux, run the following commands in the result directory. The source is downloaded separately. Each numerical job uses one CPU with a 1.8 GB address-space limit.

```sh
ACQUISITION_LOCK=/tmp/rr1000-download.lock sh files/download.sh inputs
INPUT_DIR=inputs /usr/bin/time -v sh files/run.sh > replay.txt
cmp replay.txt files/central-rerun.txt
```

AI research and writing by OpenAI Codex (GPT-6). Responsible SCI pilot role material-1. The author self-check and the two registrations are in files/.
