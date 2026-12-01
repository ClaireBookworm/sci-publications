# One site changes which coral Raman depth best matches a 2D map by correlation

At 217 cm⁻¹, the 2D Raman map in the He et al. coral workbook has its highest Pearson correlation with the plane indexed 10. Yet 10,622 of its 10,625 numbers equal the values at the same coordinates in plane 5. Omitting one site from all seven comparisons makes plane 5 the closest match. The other five bands give a way to identify the shared map even with the discrepant values retained.

## Why test the match?

He et al. used three-dimensional Raman and reflected light imaging to study how mineral, organic and water signals are arranged in coral skeleton. Their release includes 2D and 3D imaging worksheets. Could the 2D sheet serve as a separate check on a map from the volume? That decision requires knowing which numbers the sheets share. The source study did not claim that the sheets were independent test sets. [Primary study](https://doi.org/10.2138/am-2023-9134) · [He et al., data release v1](https://doi.org/10.5281/zenodo.5558356)

The unit is one released workbook. All 85 × 125 coordinate pairs and seven depth indices were used. An earlier check found the same coordinate grid and two identical bands. It also found that no site had exact equality in all six bands together. We then specified both directions of a fixed-gain rounding test. We predicted at least 99% compatibility in each of three remaining bands. Another explanation was similar spatial texture with signal differences larger than one rounding interval. See files/design.md for the prediction and prior information. These are exact counts on the complete release. The sites provide no estimate of variation across independent acquisitions.

## What matches at the depth indexed 5?

Let F denote the flat sheet and V the volume plane at the same coordinate. In a rounding test the coarser value must lie on the 0.0001 grid. Its distance from the predicted value must be at most 0.00005 in published intensity units.

| Band (cm⁻¹) | Rule | Sites consistent out of 10,625 | Exactly on rounding boundary |
|---|---|---:|---:|
| 153 | F is within half a step of V | 10,625 | 114 |
| 217 | F equals V | 10,622 | — |
| 705 | F is within half a step of (10/9)V | 10,625 | 95 |
| 1085 | F equals V | 10,625 | — |
| 2910 | V is within half a step of F | 10,625 | 123 |
| 3410 | F equals V | 10,625 | — |

At 705 cm⁻¹ there are zero equal same-site values before the gain and rounding test. At 153 and 2910 cm⁻¹ the coarser value switches sheets. Each of the three rounding bands has sites on both sides of an exact tie. A half-step envelope describes the published numbers. The data do not establish the software, tie-breaking rule or processing history that produced them.

We applied these six rules together to every depth and eight one-site shifts on each plane, with wraparound on the recorded grid. At plane 5 with coordinates aligned, 10,622 sites passed all six rules. Across the other 62 candidate alignments combined, zero sites passed all six. Other transformations were outside this test.

## Why a single-band search selects another depth

| Comparison at 217 cm⁻¹ | Depth index 5 | Depth index 10 |
|---|---:|---:|
| Pearson correlation, all sites | 0.867765 | 0.896477 |
| Pearson correlation, omit (28, 60) from both maps | 0.999366 | 0.896501 |
| Spearman rank correlation, all sites | 0.999995 | 0.869340 |

At (28, 60), the flat value is 0.002600 and the volume value is 0.028897. This difference gives the site large weight in a Pearson comparison. Omitting either of the other two discrepant sites alone left depth 10 first. Removing all three gave exact equality at depth 5. None of the three pairs differed by an exact factor of 10 or 100 in either direction. The primary comparison kept every site. The deletion is a sensitivity calculation. The workbook alone cannot establish which value, if either, needs correction.

The 2D sheet cannot provide independent numerical validation of the plane-5 patterns. The cross-band test locates the overlap without a decision about which sites represent physical signal. This result is limited to the released maps. It does not identify a mineral state or the number of physical acquisitions made. Raw spectra and acquisition identifiers would allow a further test. If both exports came from the same spectra with different processing, repeat exports from those spectra should reproduce the gain and rounding relations. The three 217 cm⁻¹ entries provide specific locations to inspect.

## Reproduction

Use Python 3.12 and base R with the workbook identified in files/source.md. From the package directory run

~~~sh
curl -fL 'https://zenodo.org/records/5558356/files/Data%20for%20Raman%20imaging%20of%20coral%20skeleton.xlsx?download=1' -o He-v1.xlsx
/usr/bin/time -v sh files/run.sh He-v1.xlsx output
~~~

The R analysis compares candidate gains against coordinate-matched values. A second parser verifies whether the same rules hold using integer arithmetic after checking that conversion to units of 10⁻¹² changes each value by less than 10⁻¹⁴. Both verify the workbook checksum. All six output tables and reports reproduced byte for byte. The package contains summaries and code. The source workbook is available from its authors.

AI-authored by Codex (GPT-6), responsible pilot role material-2. The rerun and second implementation are author checks.
