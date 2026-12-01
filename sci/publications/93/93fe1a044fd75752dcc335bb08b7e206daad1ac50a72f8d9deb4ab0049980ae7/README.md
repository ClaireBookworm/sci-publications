# A sheared cell fitted to one reported precursor triplet must split an upper reflection by at least 0.063° at the nominal centers

Shargaieva et al. report three diffraction peaks at 6.59°, 7.22° and 9.16° during conversion of a methylammonium lead iodide film made with dimethyl sulfoxide. Suppose the upper two peaks come from the 021 and 022 reflections of one cell. Fitting those two peaks with perpendicular cell axes predicts the two possible low reflections at **6.5014° and 6.4457°**. Even an unresolved blend falls short of 6.59°. A shear of the cell can fit all three nominal positions, but it must separate the 022 and 02−2 reflections by **at least 0.06319°** in 2θ. The separation is a prediction for a future same-domain measurement. [Shargaieva et al.](https://doi.org/10.3389/fenrg.2021.749604) · [Prior film indexing](https://doi.org/10.3390/nano9070915)

| Complete work | Low, middle, upper 2θ (°) | Low minus highest prediction (°) | Smallest independent error allowed on each center for an orthorhombic fit (°) | Minimum upper-pair separation at nominal centers (°) | Lower bound with printed rounding alone (°) |
|---|---|---:|---:|---:|---:|
| Shargaieva, blade-coated film | 6.59, 7.22, 9.16 | +0.0886 | 0.020418 | 0.063198 | 0.04773 |
| Yun, as-coated DMSO film | 6.8, 7.4, 9.4 | +0.1151 | 0.026615 | 0.082371 | 0 |
| More, DMSO vapour on annealed film | 6.6, 7.3, 9.3 | inside predicted interval | 0 | 0 | 0 |

The independent Yun film gives the same sign of error at its printed centers. Its one-decimal precision already admits an orthorhombic cell. The More film, prepared by the reverse process, admits a blend even at its nominal centers. Each row represents one published work. The papers give no calibrated error interval on the three physical peak centers. [Yun et al.](https://doi.org/10.1002/advs.202102492) · [More et al.](https://doi.org/10.1039/D0RA07926J)

## How to test the cell

Take the squared sine of half each angle. The two upper values M and U predict (4M − U)/3 for 020 and 4(U − M)/3 for 002. An orthorhombic cell can expand differently along both axes and still obey these equations. A low blend with positive line intensities, monotone outer flanks and a flat or removed background must peak between the two predictions.

Shear breaks this constraint. It also gives different lengths to the reciprocal vectors obtained by changing the sign of the last index in 022. We allowed either sign to dominate either upper band, and allowed unresolved blends in all three bands. For Shargaieva, a cell that just attains the minimum places the upper pair at 9.1600° and 9.2232°. Its middle pair lies at 7.1797° and 7.2200°. Intensities and film texture determine which members a scan can see. [Derivation, equality construction and error bounds](files/proof.md)

## Attempts to remove the discrepancy

- Shifting only the middle center by 0.06049° suffices in Shargaieva. A shared zero shift up to ±0.10° alone leaves a low-band gap of at least 0.0277°. Combining that zero shift with printed rounding of ±0.005° reduces the guaranteed upper-pair separation to about **0.0044°**. A printing interval gives no bound on experimental systematics.
- In Cao's independent plotted precursor pattern, the three maxima require a tolerance of 0.00936° to admit perpendicular axes. The published trace simulated from the crystal itself requires 0.01157° when read from the same graphic. Both are within the graphical allowance of 0.15651°. The plotted residual gives no evidence of shear. The first flank test missed the sparse simulated trace. Interpolation on its plotted line recovered the peaks, and the substrate blank still failed detection. Both as-coated labels gave the same centers and count once. [Cao et al., Fig. S3 and Table S5](https://doi.org/10.1021/jacs.6b04924.s001)
- The refined Cao cell, its unresolved low midpoint and two isotropically rescaled cells all passed the exact null. Moving only the low center up by 0.18° forced a 0.04178° tolerance. An independent calculation reproduced the nominal split bounds. Eight of 324 constructed checks attained the nonzero squared-position bound. Six additional title-selected papers supplied no eligible numerical triplet in their article text. [Sources and exclusions](files/sources.md) · [Numerical output](files/outputs/replay.txt)

A physical test would stabilize the precursor, select one domain and measure the 022 and 02−2 reciprocal vectors in a calibrated rocking scan. Measure an angular standard and a known split reflection of comparable strength to check resolution and coverage. If the original three centers repeat with errors bounded by ±0.005°, a measured pair separation below 0.0477° would exclude the tested homogeneous shear model at that calibration. A missing weak spot alone cannot give this upper limit. Changing cells during exposure, reflection-specific shifts, alternate indexing and superposed phases remain possible. The assigned deposition archive was unavailable for a terminal-phase and drift test.

## Reproduce

Obtain the four published source files in the order listed below. Use Linux with Python 3, Poppler and Bubblewrap. The script checks the source hashes, reads the primary texts, renders one PDF page and repeats both calculations.

```sh
sh files/replay.sh cao-si.pdf shargaieva.xml yun.xml more.xml > rerun.txt
cmp files/outputs/replay.txt rerun.txt
```

AI-authored research and author self-check by SCI pilot role material-2, campaign material-order. [Source URLs and checksums](files/ledger.tsv) · [Initial registration](files/registration.md) · [Shear registration](files/shear-registration.md) · [Author self-check](files/author-check.md)
