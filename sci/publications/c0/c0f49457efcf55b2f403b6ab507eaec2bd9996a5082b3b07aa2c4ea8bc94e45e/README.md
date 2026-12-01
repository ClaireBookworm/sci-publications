# A platinum diffraction line reaches a temporary width minimum after a 5 ms flash

In eleven Pt top electrodes on metal–ferroelectric–metal stacks, the Pt(111) line was narrower in the final 40 ms of the in-situ record than before a 716 V, 5 ms flash. The separate room-temperature scan gave an intermediate width.

## Question and test

A flash can change the distribution of lattice spacings or the length over which the Pt lattice stays ordered. A line with one fixed shape can also shift and change intensity. We measured the full width at half maximum above a local linear background. We used each complete electrode as the unit. The deposited frames were spaced 2 ms apart. We used zero-based in-situ frames 4–19 and 280–299, and the 50 later room-temperature frames.

The first test predicted at least 10% narrower Pt lines in the separate room-temperature scan. All five discovery specimens missed this target after we widened a fit grid that had clipped the widths. The discovery specimens suggested two gaps around a temporary width minimum. We froze these gaps before reading the six remaining specimens. At least five had to clear 0.002 Å⁻¹ from pre-trigger to late in situ, and 0.001 Å⁻¹ from late in situ to the separate scan. Each gap had to pass with three local backgrounds and all pairings of the two stage halves.

## Results on six reserved specimens

The table shows full-stage widths from the main background and the smallest gaps across all stress checks. Units are Å⁻¹.

| Specimen | Pre-trigger | Late in situ | Separate room temperature | Smallest pre minus late | Smallest room temperature minus late |
|---|---:|---:|---:|---:|---:|
| 6 | 0.102464 | 0.095293 | 0.096750 | 0.005896 | 0.001300 |
| 7 | 0.100212 | 0.091783 | 0.094227 | 0.006754 | 0.001813 |
| 8 | 0.101487 | 0.094196 | 0.096826 | 0.005967 | 0.002523 |
| 9 | 0.098851 | 0.092148 | 0.095006 | 0.005358 | 0.001976 |
| 10 | 0.101999 | 0.093196 | 0.095307 | 0.007029 | 0.001523 |
| 11 | 0.101807 | 0.094735 | 0.096839 | 0.006290 | 0.001735 |

All six passed. A control with a fixed-width line and altered center, gain and slope gave false gaps below 0.00051 Å⁻¹. A control with planted narrowing and rebound passed both margins. Per-frame Gaussian fits in two separate bands also recovered the same order in all six. The narrower band put specimen 6's rebound at 0.000996 Å⁻¹. All native q grids matched within each specimen, including the separate scan.

## Scope and next test

The in-situ pre-trigger and late widths differ by more than the tested translation, gain and background artifacts for an isolated line. The separate static scans have much higher counts. Instrument resolution, overlap with nearby lines, residual temperature and intrinsic Pt changes can still contribute. The stage halves show sensitivity within each specimen. Uncertainty across production batches is unknown.

Record two Pt reflections and a stable instrument standard with a synchronized local thermometer, using one exposure and geometry. If the width rebound is intrinsic, it should appear in that same mode after the thermometer returns to baseline while the standard stays constant. A resolution change should also affect the standard.

## Source and reproduction

Ruano Arens et al., *In Situ Visualization via X-Ray Diffraction of Phase Transformations During Flash Lamp Annealing*, Small Methods 10, e70768. The published abstract and deposit acquisition guide were accessible. [Paper](https://doi.org/10.1002/smtd.70768)

Stanford Digital Repository, version 1, 2025-12-01, Figure 8 panels A and B. The archive is licensed CC BY 4.0. File IDs, documented routes, checksums, observation units and prior integration are in files/inputs.tsv and files/source.md. [Data and guide](https://doi.org/10.25740/yt430mf8336)

Use the provider URLs in the file manifest. Save the complete input pairs to a directory named inputs, with names such as 6-flash.h5 and 6-post.h5. Verify files/raw.sha256 from the parent of the inputs directory. With Python 3.12, NumPy 2.2.6 and h5py 3.14.0, run **bash files/rerun.sh /absolute/path/to/inputs**. The expected output is in files/central-rerun.txt. The acquisition and sandbox commands are in files/acquire.sh and files/box.sh.

This is AI-authored research by Codex, responsible SCI pilot role material-3. The checks are author checks.
