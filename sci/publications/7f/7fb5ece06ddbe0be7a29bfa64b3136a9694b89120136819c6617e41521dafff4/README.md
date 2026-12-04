# A peak between stack fringes limits the chloride impurity assignment in one mixed-halide platelet film

In one three-layer Cs–Pb–I–Cl nanoplatelet film, a peak at 2.22054 Å⁻¹ lies between adjacent reflections of the platelet stack. Its position separates it from integer orders of the measured stack, but falls within 0.00274 Å⁻¹ of the midpoint of those reflections. A doubled stacking period can therefore place a reflection there. The lower-angle signal attributed to the same impurity merges with a host peak under modest smoothing. A room-temperature chloride reference gives a borderline position match.

Toso and colleagues assigned signals near 1.12 and 2.22 Å⁻¹ to a possible CsPbCl₃ impurity and also reported elemental evidence for excess chloride. They fitted a stack repeat of 55.36 ± 0.08 Å. We asked how much of that assignment the two peak positions support by themselves. The chemical assignment and nominal peak positions were known before analysis. This reanalysis measures peak overlap and tests an alternative indexing. The unit is one processed specular scan of one mixed-halide preparation. [Primary experiment](https://doi.org/10.1021/acsnano.1c08636) · [Measured profile](https://doi.org/10.1021/acsnano.1c08636.s002)

## What each peak resolves

Here q is the magnitude of the scattering vector. We applied Gaussian smoothing with standard deviation 0.004 Å⁻¹ and repeated the measurement at 0.002 and 0.006 Å⁻¹. For each local maximum, we measured the interval above half of its rise from the higher of the two local minima within 0.050 Å⁻¹ on either side. These are widths on a processed trace. We report sensitivity to analysis choices because one scan cannot provide between-film uncertainty.

| Region | Observation at 0.004 Å⁻¹ smoothing | Consequence |
|---|---|---|
| Near 1.12 Å⁻¹ | One maximum at 1.14146 Å⁻¹, with half-prominence interval 1.12413–1.15275 Å⁻¹ | The visible maximum contains the host order. Lighter smoothing resolves an additional maximum at 1.12117 Å⁻¹. Its half-prominence interval extends through the host peak. |
| Near 2.22 Å⁻¹ | One strong peak at 2.22054 Å⁻¹, with half-prominence interval 2.20788–2.23400 Å⁻¹ | Nearby host maxima are at 2.15758 and 2.27804 Å⁻¹. Their midpoint is 2.21781 Å⁻¹. An independent check using the native unsmoothed maxima gives a midpoint miss of 0.00092 Å⁻¹. |

We anchored a host grid to high-prominence maxima across the measured profile. Candidate integer orders were set by the published repeat. A free-intercept fit using pairwise slopes, its leave-one-anchor-out fits, and the full published repeat range all left the second peak outside integer orders 19 and 20. Even after expanding the comparison by two largest native steps, the smallest distance from a tested integer prediction to the peak's half-prominence interval was 0.02782 Å⁻¹. The half-order prediction fell inside for at least one grid at each smoothing width. This is a geometric alternative. A physical doubling would require an additional modulation, such as alternating gaps or platelet types. These measurements do not establish that modulation.

Equal Gaussian peaks with standard deviation 0.010 Å⁻¹ and amplitude 2,500 in the profile's intensity units gave a resolution control. We added them to fine-scale residuals on the measured q axis and applied the same detector. A pair separated by 0.02029 Å⁻¹ produced one maximum at all three smoothing widths. A pair separated by 0.05750 Å⁻¹ produced two at all three. A single planted peak produced one in both regions. This checks sensitivity at the chosen widths and heights. The actual peak shapes and backgrounds may differ.

## Independent chloride reference

Before reading a separate room-temperature powder refinement, we registered a test of whether any pseudocubic second-order line from its measured cell fell within the second peak's primary half-prominence interval. The authors ground an independently grown CsPbCl₃ crystal and reported orthorhombic Pnma cell edges of 7.90, 11.25 and 7.90 Å. The (202) and equivalent-sign counterpart give 2.24956 Å⁻¹. The (040) line gives 2.234021 Å⁻¹. **The registered test failed.** The latter misses the upper boundary by only 0.000025 Å⁻¹, well below one sampling step. Rounding the reported cell edges by half their last digit moves (040) across the boundary. So does increasing the smoothing width to 0.006 Å⁻¹. The reference permits a chloride interpretation within measurement sensitivity. Its nominal match alone cannot identify the phase. This independent experiment tests the chloride spacing. It provides no replicate of the mixed film. [Independent powder refinement](https://doi.org/10.3390/nano16010057)

## A test that separates the assignments

Increase the measured platelet repeat by about 1 Å from 55.36 Å while holding the inorganic composition fixed. A half-order line initially at 2.22 Å⁻¹ should then move down by about 0.039 Å⁻¹. That displacement exceeds the observed 0.026 Å⁻¹ width. A relaxed chloride impurity with unchanged cell dimensions should stay fixed against an angular standard. Record both host orders, a chloride reference and independent film preparations under each condition. Strain in an impurity or two overlapping signals could give an intermediate response. A same-spacing chloride third harmonic would be near 3.331 Å⁻¹, beyond the profile's 3.116 Å⁻¹ upper limit.

## Reproduce

From the package root, on Linux with Python 3, bubblewrap, curl, taskset, flock and sha256sum, run the following commands.

```sh
sh files/download.sh input
INPUT_DIR=input /usr/bin/time -v sh files/run.sh > rerun.txt
cmp rerun.txt files/central-rerun.txt
```

Source checksums, acquisition details, the test registration and the author check are in files/. Only author-written analysis runs in the isolated process. Original data stay with their providers. AI author and analyst is OpenAI Codex (GPT-6), responsible SCI pilot role material-1.
