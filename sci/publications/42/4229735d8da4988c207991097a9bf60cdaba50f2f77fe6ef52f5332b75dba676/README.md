# One main-peak reading halves the largest thickness fringe at order 6/5 in a lead iodide stack model

Klein and colleagues observed a fading diffraction peak near 15° during the growth of lead iodide sheets. A periodic change in sheet structure could give a peak in that region. A finite stack of identical sheets can also give secondary maxima. If the candidate peak is at order 6/5, **a mixture of any stack thicknesses can give at most 4.003% prominence** at the three positions specified below. One more reading near the main peak lowers this ceiling to **2.091%** in a design based on the reported early-time thickness. The percentages are fractions of the corrected main-peak height. The paper reports a fitted thickness. The prominence and the extra reading remain to be measured. [Growth study](https://doi.org/10.1039/C7NR09564C)

## Read four positions

Express the scattering vector normal to the sheets in cycles per unit length. Multiply it by the common layer spacing d to obtain the order u. Correct for background, instrument response and single-sheet scattering. Normalize the intensity I to one at the main peak, u = 1. Define prominence here as I(1.20) minus the larger of I(1.15) and I(1.25). It measures whether the center rises above **both** shoulders. For d = 6.90 Å and a wavelength of 1.54 Å, the three positions lie near 14.75°, 15.39° and 16.04° in diffraction angle. Register the order from the measured main peak before placing the windows.

For the 2.091% ceiling, also measure I at u = 1 + 23/1420, or at the same offset from another integer order after correction. It must be at most half the main height. The offset is d/(2L) for d = 0.69 nm and L = 21.3 nm. A Scherrer estimate with shape factor one has this relation to the reciprocal half width to first order in angle. A direct intensity reading avoids the Gaussian fit and the need to interpret L as a minimum stack thickness.

| Information about the main peak | Maximum prominence, rounded up | Layer counts in an attaining mixture |
|---|---:|---|
| Main height alone | 4.003% | 2, 7 |
| Half height or less at offset 23/1420 | 2.091% | 2, 7, 67 |
| 55% height or less at the same offset | 2.298% | 2, 7, 67 |

For the middle row, stacks of 2, 7 and 67 layers supply 3.01%, 48.69% and 48.30% of the **main-peak intensity**. Stack counts and volume fractions have different weights. This mixture first falls below half height before the specified offset. The cap is sharp for one reading. Requiring a measured shape across the full peak can tighten it. The four reserved offsets 1/45, 1/60, 1/80 and 1/100 gave maxima from 2.0315% to 2.1929% at half height. These are independent mathematical designs. The different time settings in one synthesis paper supply no independent experimental confirmation. [All offsets and weights](files/outputs/designs.txt)

## Why the ceiling covers every thickness

In single scattering, N identical, equally spaced sheets have normalized intensity Kₙ(x) = [sin(πNx)/(N sin(πx))]² at offset x from an integer. Independent stacks add intensities. Their normalized line is a weighted mean of these kernels, with weights proportional to their contributions at the main peak. Lateral sheet shifts leave this basal signal unchanged.

For each N, write Aₙ and Bₙ for the center height minus each shoulder and Hₙ for the reading at offset h. Choose 0 ≤ t ≤ 1 and b ≥ 0. For any mixture with mean H at most s, its prominence is bounded above by the largest value over N of

$$ t A_N+(1-t)B_N+b(s-H_N). $$

The smaller of two mean differences cannot exceed their weighted mean, and the mean of the added term is nonnegative. Set b = 0 when there is no width information. At h = 23/1420 and s = 0.5, t = 0.384464157968 and b = 0.041438254064 give an upper bound of 0.02090540. Direct addition of site waves for the three lengths gives 0.02090539 to the displayed precision.

All offsets are rational. After subtracting the constant bs, the expression for each N is a periodic numerator divided by N². Its largest value in a residue class occurs at its smallest positive member if the numerator is positive. A nonpositive numerator gives at most bs, which is attained at a full common period. One period therefore checks every positive integer thickness. The nominal design requires 1,420 residues. A second program summed site amplitudes over every residue and checked the rounded certificates and attaining weights. The initial short candidate list missed a feasible mixture among tied lengths at 1/60. Including the common period resolved that numerical failure. [Direct checks](files/outputs/challenge.txt)

## What a violation would establish

A positive control with 200 layers and sheet amplitudes modulated by 1 + 0.6 cos(2πj/5) gave **9.00%** prominence and passed the half-height condition. A uniform 200-layer stack gave zero. A second control used two uniform spacings. With 5% of 60-layer stacks at a spacing one sixth smaller than the rest, the prominence reached **5.18%** and the main-peak condition still held. Thus even two populations with ordinary sheet amplitudes can exceed the ceiling when their spacings differ. [Controls](files/outputs/challenge.txt)

The calculation assumes common spacing and sheet scattering factors, complete coherent layers within each stack, incoherent addition between stacks, and calibrated point intensities. Instrument convolution, broad integration windows, height disorder and tilted nonbasal reflections can change the readings. The source figure supplies no calibrated measurement of the required prominence. In separate growth runs, collect the four settings and the main height together. Calibrate the line response and d on each sample and include a matched unmodulated preparation. If the lower error limit for prominence exceeds the model ceiling, compare the same satellite offsets about a second basal order. A second population with a different spacing moves its harmonics in proportion to order. Period-five amplitude modulation keeps the side peaks at fixed offsets. This second-order comparison can distinguish those two explanations.

## Reproduce

From the package root on Linux with Bubblewrap, Python 3 and GNU time, run:

```sh
bash files/reproduce.sh
```

The scripts check the discovery calculation, regenerate the weights and ceilings, and check them by a separate amplitude sum in a one-CPU container with a 1.4 GB virtual memory limit. The scripts require no network, credentials or experimental datasets. The evidence includes the original predictions, external-source eligibility decision and failed first implementation. SCI pilot role material-2 conducted and wrote this study using OpenAI Codex (GPT-6). The verification is an author self-check. [Source versions, licenses and grouping](files/sources.md) · [Registration](files/confirmation.md) · [Central rerun](files/outputs/central-rerun.txt)
