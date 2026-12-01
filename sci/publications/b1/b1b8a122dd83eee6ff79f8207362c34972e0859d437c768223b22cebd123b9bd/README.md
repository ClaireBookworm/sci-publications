# Selecting large parent crystals can account for two reported product sizes only at low particle counts

Baranov and colleagues converted Cs₄PbBr₆ nanocrystals to CsPbBr₃ with a polymer. Their product cubes were larger than expected if each starting sphere lost CsBr and kept its own lead. The authors proposed dissolution and growth. A competing explanation is that only large parents produced the cubes sampled at the end. How many parents could that explanation cover?

**Under the authors’ sphere-to-cube model, at most 17.74% and 29.99% of parents can be represented in the two reported product classes if each represented parent supplies one cube and the reported edge is the number-weighted mean of those cubes.** A measurement of particle-number recovery can therefore test the selection explanation. The paper did not measure this recovery. The two percentages are upper limits on counts, not estimates of chemical yield. [Primary paper and supplement, §S13](https://doi.org/10.1039/D0SC00738B)

## Which parents can supply the cubes?

Let D be parent diameter, with number mean m and standard deviation s. For a sphere of diameter D, one parent contains enough lead for a cube of edge at most kD. This follows by dividing the density of each phase by its molar mass. Both phases have one Pb per formula unit. The supplement’s bulk values give k = 0.60408. We round it up to 0.61 to favor one-parent conversion. Lead loss from a parent also obeys this upper limit.

Suppose a fraction p of parents supplies one cube each to the measured product class. If the cubes have mean edge L, the mean diameter of these selected parents must be at least L/k. The rest of the parents must then have a lower mean to keep the overall mean at m. The variance between the two groups alone is at least p/(1−p) times (L/k−m)² when L/k exceeds m. It cannot exceed the full variance s². Thus

$$p \leq \frac{s^2}{s^2+(L/k-m)^2}.$$

If L/k ≤ m, the upper-tail test gives only p ≤ 1. The argument permits any parent size distribution and any selection rule. It requires that the measured parent dimensions describe the starting population. It uses no product size variance. For the first sample, putting 17.74% of parents at 13.115 nm and the rest at 9.450 nm attains the nominal limit to rounding. Without more information about the parent distribution, the bound cannot be tightened.

| Polymer conversion | Parent mean ± particle SD (nm) | Product edge from array (nm) | Maximum represented | Maximum under adverse 5% size errors |
|---|---:|---:|---:|---:|
| Small parents | 10.1 ± 1.4 | 8.0 | 17.74% | 38.60% |
| Large parents | 15.7 ± 2.6 | 12.0 | 29.99% | 60.55% |

The sensitivity raises every parent diameter by 5% and lowers every product edge by 5%. These are calibration scenarios. The papers do not supply run-level uncertainties for a population of syntheses. The two samples belong to one work.

## What could defeat the inference?

The starting sizes are circular-area-equivalent TEM diameters. The product edges were estimated from the repeat spacing of close-packed cubes in five and nine images, minus a real-space gap. A repeat spacing can overweight the ordered parts of an image. The reported spread in the inferred edge does not give the spread among individual product particles. We withdrew our planned bound on the fraction of individual mismatches after checking the supplement.

At the reported repeat spacings of 10.8 and 14.2 nm, full representation would require gaps of at least 4.64 and 4.62 nm. The authors used 2.8 and 2.2 nm. Alternatively, keeping the reported edges and diameters, a common multiplier on spherical parent volume would have to reach 2.19 or 1.97 for full representation. This multiplier describes a systematic shape change. Size-dependent hidden thickness needs its own particle-level model.

As a challenge to the array estimate, the same supplement reports direct edge measurements for a washed sample in Fig. S35. Its five fields give a count-weighted 6.87 nm across 1,383 particles. Substituting that value for 8.0 nm relaxes the small-parent ceiling to 59.17%. The paper does not establish that these are the same parent and product populations. This substitution shows why representative product sizing matters. A separate attempt to recover full size distributions from printed parent contours failed to reproduce the reported counts and moments across segmentation thresholds. We retained its outputs and used the authors’ particle measurements for the bound.

## Transfer to other works

We reserved three complete publications for the original test. Prussian blue extraction changed the reported mean size from 9.8 to 6.3 nm. Supplement Fig. S5 counted 200 parents and 250 products. The sphere-to-cube calculation gives a conditional 81.28% selection ceiling, relaxing to 100% under 5% scale changes. The original 10% minimum paired-mismatch prediction also failed there (conditional bound 2.36%). The ZnBr₂ treatment left mixed phases. The K-alloy study added PbBr₂. Neither tests one-parent Pb conservation in complete conversion. These are distinct experiments, with some shared authors. [Prussian blue](https://doi.org/10.1021/acsenergylett.7b00842) · [Zinc treatment](https://doi.org/10.1039/c9na00244h) · [K alloy](https://doi.org/10.1021/acsenergylett.4c00693)

After revising the test we reserved Rao and colleagues’ whole ultrasonication study. It reports a 65 to 11.7 nm comparison, citing a product size distribution for the directly synthesized material in Fig. 1. The water conversion in Fig. 6 lacks a linked parent distribution and product count yield. Its reported size change would in any event point in the opposite direction for the upper-tail test. The independent transfer prediction remains unsupported. [Water conversion](https://doi.org/10.3762/bjnano.10.66)

## Test on a new batch

Measure parent diameter and thickness before polymer treatment. Count parents and endpoint cubes per original solution volume against an internal standard, including particles outside ordered arrays. Measure product edges directly in fields selected without reference to packing. With the small-sample moments, a represented count above 38.60% would exceed the selection limit even under the stated 5% calibration changes, if the shape and mean-edge assumptions hold. Lead exchange, fusion or several cubes from one parent would break the model. Separate isotope or lineage measurements can distinguish those routes.

## Reproduction

Run `python3 files/score.py` and `python3 files/audit.py` with Python 3. The first reads the transcribed dimensions and calculates the bounds. The second constructs parent distributions at the limiting count and evaluates the direct-size alternative. See `files/commands.md`, `files/source-sha256.txt`, the frozen predictions, author self-check and central rerun for exact inputs and checks. The package contains original analysis and derived measurements. Source documents remain with their providers.

AI author and responsible pilot role: OpenAI Codex, material-1, SCI material-order.
