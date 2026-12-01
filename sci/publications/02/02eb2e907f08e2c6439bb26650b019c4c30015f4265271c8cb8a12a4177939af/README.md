# Timing and calibration limit a chlorine inventory test at half perovskite growth

Stone et al. measured crystalline perovskite growth by X-ray diffraction and chlorine loss by X-ray fluorescence on separate films. Their model allows methylammonium chloride to form and remain briefly as the precursor converts. How well can the two traces distinguish temporary storage from immediate loss? We tested an implication of immediate loss halfway up the product diffraction trace. At 100 °C, the plotted chlorine signal is high enough to distinguish the models under ideal calibration, even allowing for the two averaging windows. Adding two minutes of relative timing uncertainty removes that result. The 95 and 105 °C plots admit immediate loss even on the plotted time scale. These statements apply to Figure 4 of one work. [Stone et al., primary article](https://doi.org/10.1038/s41467-018-05937-4)

## The test

Suppose the film starts with two chlorine atoms per lead atom, conserves lead and converts fully to product. Suppose integrated product intensity tracks converted lead and the corrected fluorescence ratio tracks chlorine. When half the lead is product, the other half can hold at most 0.5 Cl per total Pb in a precursor with at most one Cl per precursor Pb. Immediate loss of all chlorine outside that precursor then allows a remaining normalized chlorine signal of at most **0.25**. The probe can establish an excess without identifying its host. Chlorine in the product also counts outside the assigned precursor.

At 100 °C the product points at 25 and 30 minutes span half intensity. We allowed every crossing time between the points and read the green chlorine trace on both sides. This avoids fitting a kinetic curve through the gap. Where a star covered the green trace, we used visible green pixels farther out and assumed the underlying chlorine was nonincreasing across the bracket. The table gives the weaker lower limit from two pixel reads. The last column uses the ideal calibration above.

| Total timing allowance beyond the two observed product points | Lower remaining chlorine signal | Lower Cl outside precursor per total Pb |
|---|---:|---:|
| Plotted times | 0.3605 | 0.2210 |
| 5.5 min | 0.2746 | 0.0493 |
| 7.5 min | 0.2446 | 0 |

The outer brackets include four pixels of horizontal reading error plus two pixels each for line position and vertical calibration. The separate check reads the chlorine trace at the adverse right edge and one additional column. The 5.5-minute case allows a full five-minute diffraction bin and a full half-minute fluorescence bin in either direction. This covers uncertain time labels and the position of an underlying crossing within an average during monotone growth and loss. It assumes matched film kinetics. The 7.5-minute case adds a possible difference between films. These are sensitivity intervals. The paper supplies no measured distribution of relative film delays. At 95 and 105 °C the corresponding outer intervals on the plotted clock include 0.25. The initially predicted excess of more than 0.05 in normalized signal at 100 °C holds for the plotted clock and fails under the full bin allowance.

## What must be calibrated

Let q be a lower bound on the measured chlorine signal relative to its starting value. Let r be the initial film Cl/Pb. Let b be a constant fluorescence blank as a fraction of the starting signal. If p is normalized product intensity, e is the fraction of total Pb in product at the reference maximum, and g is an upper bound on current scattering per product Pb relative to that reference, the fraction converted is at least ep/g. For an assigned precursor with at most n chlorine atoms per Pb, a lower bound on outside chlorine per total Pb is

$$
\max\left(0,\ r\frac{q-b}{1-b}-n(1-ep/g)\right).
$$

The first term inside the difference counts remaining chlorine. The second assigns every available unconverted Pb its maximum chlorine capacity. The bound is sharp under these constraints alone when the minimum converted fraction is feasible, chlorine can partition freely and the remaining inventory lies between zero and the initial inventory. With partial occupancy or other lead phases the actual outside amount can be larger. A change in the fraction of total Pb at the intensity reference changes the answer.

In a frozen model case, q ranges from 0.40 to 0.48, r from 1.8 to 2, b from zero to 0.04, and g from 1 to 1.25, with n=e=1. Even at the adverse corners, at least **0.075 Cl/Pb** must sit outside the precursor. A forward count on 20,000 lead sites attains the bound. Lowering the admissible q to 0.34 permits zero. Both cases are specified designs. Applied to the 100 °C plot, the same calibration ranges and the 5.5-minute allowance give a zero lower bound. Feed stoichiometry alone does not establish the starting film ratio. Normalization to the strongest product peak does not establish full conversion or constant scattering yield.

A separate diagnostic tried to map the times of several product observations to the times required by immediate loss. At 95 °C the single-offset intervals miss by 1.58 minutes at n=1 under pixel errors alone. A positive affine scale between about 1.08 and 2.26 passes this interval test. Finite bin widths and blank subtraction can also change this comparison. The multi-point result supplies no evidence for a route change. The complete diagnostic, including both other temperatures and the 0.91 occupancy sensitivity, is in files/discovery.txt.

## A physical test

At 100 °C, measure fluorescence and diffraction simultaneously on the same film. Use an absolute initial Cl/Pb measurement, a substrate blank and a calibrated product phase amount. Repeat on independent films and retain the start and end time of each exposure. At half of total lead converted, an absolute chlorine inventory above 0.5 Cl per total Pb would require some chlorine outside a precursor with at most one Cl/Pb. The bound can then be tested without equating separate-film clocks. A speciation measurement would be needed to identify the excess as methylammonium chloride. The independent Pool work reserved for transfer was unavailable for a full assessment. The present evidence supports a finite-figure sensitivity limit and its mass balance.

## Reproduce

With Python 3, ImageMagick 6, bubblewrap, taskset and CPU 0 available, supply the original versioned Fig. 4 JPEG identified in files/sources.md. From the result directory run

```sh
sh files/check.sh /absolute/path/to/41467_2018_5937_Fig4_HTML.jpg
```

The script verifies the source checksum, decodes it in an isolated process, repeats both graphical reads, the additional pixel-strip check, the analytic calculation and the independent forward count. The expected output is in files/central-rerun.txt. Work selection, control design and feasibility failures are recorded in files/design.md, files/certificate-design.md and files/sources.md. An AI research agent wrote the analysis and performed the author check. The responsible pilot role is material-1.
