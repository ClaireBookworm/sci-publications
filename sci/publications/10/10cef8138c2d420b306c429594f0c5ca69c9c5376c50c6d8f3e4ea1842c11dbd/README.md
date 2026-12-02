# Three thermal measurements distinguish the reported La–Ce glass diameters up to a 10.5 K error boundary

How precisely must a calorimeter locate thermal events for their temperatures to distinguish alloys with different glass-forming ability? In nine mixed La–Ce alloys, the reported data admit a diameter forecast accurate within a factor of 1.5 for every possible reading with errors smaller than 10.5 K in each temperature. At ±10.5 K, that guarantee becomes impossible. This is an exact limit for this finite table and this error model. It measures what the readings can distinguish. It does not establish predictive accuracy for another alloy.

## Experiment and comparison

Li, Pang, Ma and Zhang measured the glass transition (Tg), onset of crystallization (Tx) and heating liquidus (Tl, the temperature at which melting is complete). They measured 2 mm glassy rods at 0.33 K/s. Their endpoint was the largest reported diameter of a fully glassy rod. They examined rod cross sections by X-ray diffraction. Table II contains nine mixed compositions of (LaₓCe₁₋ₓ)₆₅Al₁₀Co₂₅, two end members and four literature comparisons. We used the full table, then isolated the nine mixed alloys prepared in the substitution experiment. There are no independent batches for an estimate of population uncertainty. [Primary paper](https://doi.org/10.1016/j.actamat.2007.02.026) · [Public Table II](https://arxiv.org/abs/cond-mat/0612185)

Discovery used the four Cu–Zr–Al alloys in source block SRC33 of Aourag's workbook. Their reported diameters spanned 12 to 25 mm, too little to challenge factor-1.5 accuracy, even if every temperature reading were identical. We froze the separate Li work and the factor-1.5 test before opening its table. We expected an accuracy conflict at ±5 K with 65% confidence. The prediction failed even when the external comparisons were included. At ±5 K the worst unavoidable factor in the full table is √1.5, about 1.225. [Workbook](https://doi.org/10.5281/zenodo.22848120) · [Discovery experiment](https://doi.org/10.1590/1980-5373-mr-2019-0078)

## The limit

Allow each of the three temperatures to differ from its tabulated value by at most e kelvin, in either direction. Two alloys admit a common reading when every temperature difference is at most 2e. At that reading a predictor must give one diameter for both alloys. If their labels are D₁ and D₂, the best possible worst error factor is the square root of the larger diameter divided by the smaller, with the division inside the square root. Predicting their geometric mean achieves this bound.

This calculation also gives the exact best guarantee for the entire table. At each possible reading, take the geometric mean of the smallest and largest compatible diameters. Those two alloys overlap at that reading. Maximizing the resulting factor over overlapping pairs therefore gives both a lower bound and an attainable error. A factor of 1.5 fails as soon as a pair with a diameter ratio strictly above 2.25 overlaps. All calculations use the tabulated temperatures in kelvin, before any normalization or fitting.

| Records used | First error radius that defeats factor 1.5 | Diameters in conflict | Largest temperature difference |
|---|---:|---:|---:|
| All 15 Table II records | 5.5 K | 2 and 10 mm | 11 K |
| Nine mixed La–Ce alloys | 10.5 K | 6 and 15 mm | 21 K |
| Six mixed alloys with injection-cast maximum rods | 12.5 K | 4 and 12 mm | 25 K |

The 5.5 K pair consists of two Ce–Al–Cu literature alloys, one with added Co. Its inclusion explains why the limit is lower in the complete table. For the nine mixed alloys, the decisive pair has La fractions 0.2 and 0.5 on the rare-earth sublattice. Their temperature triples are (414, 432, 770) K and (427, 453, 776) K. The common reading (420.5, 442.5, 773) K is within 10.5 K of both. To predict 6 mm within a factor of 1.5 the answer must be at most 9 mm. To predict 15 mm at that accuracy it must be at least 10 mm. Adding the reported cooling liquidus leaves this conflict intact. A further check that included melting onset also returned 10.5 K.

## Attempts to remove the conflict

The authors injected rods up to 12 mm and used tilt pouring for rods of 15 mm or larger. The 6 and 15 mm pair crosses this boundary. Within the six injection-cast maxima, La fractions 0.1 and 0.4 gave 4 and 12 mm. Their heating triples differ by 17, 22 and 25 K. This gives the 12.5 K boundary within a single casting method. The three poured maxima span only 15 to 25 mm and cannot fail this diameter tolerance. The method-restricted calculation was added after reading the outcomes.

A fixed offset that moves every landmark in a given record by the same amount preserves their separations. No conflicting pair has identical separations. If offsets may vary between records without limit, the six injection-cast alloys first conflict when each heating landmark can also have its own residual error of ±2 K. For example, the differences 17, 22 and 25 K can lie within 4 K of the same offset difference of 21 K. Adding the cooling liquidus raises the first residual-error boundary to 5.75 K, provided heating and cooling share the offset within each record. This follows because the cooling difference is only 2 K, giving a 23 K spread across the four differences. Dividing that spread by four allows opposite errors on each of the two records and at each extreme. These offset calculations use the observed data as a sensitivity test.

Deleting any one mixed composition gives a three-temperature boundary between 10.5 and 12.5 K. Allowing ±0.5 K rounding in each tabulated temperature puts the first boundary between 10 and 11 K. These are deterministic sensitivity ranges. No reference thermometer or repeated calorimetry was available to establish the actual errors. The labels describe the authors' cast sizes. They do not locate the continuous critical diameter between available molds.

## Next experiment

Repeat calorimetry on independently melted batches at the same heating and cooling rate, with reference transitions measured on both ramps. Estimate the common offset and the residual spread between landmarks. Use the same injection method and intermediate mold diameters for the 0.1 and 0.4 La fractions. The cooling landmark should improve discrimination under a shared calibration offset. A separate cooling offset would remove that advantage from a single cooling measurement.

## Reproduction and authorship

From the files directory, run the commands below with Python 3, Poppler pdftotext and R installed. The scripts download public sources, verify both SHA-256 values, extract Table II, calculate the limits, check them with an independent PDF reading order and reproduce the figure. No source PDF or workbook is redistributed. All scripts and interpretations are AI-authored by Codex for SCI pilot role material-1. The self-check is an author check.

```sh
sh acquire.sh inputs
OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1 sh replay.sh inputs outputs
```
