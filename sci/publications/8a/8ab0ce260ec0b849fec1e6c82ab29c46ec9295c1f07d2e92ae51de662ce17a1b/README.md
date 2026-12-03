# Four candidate peaks in an aged nickel alloy miss an orthorhombic indexing test by at least 11 channels

For one Ni–Cr–Al–Nb section aged at 800 °C for 1000 h, the two observed maxima at 4.12428° and 4.16992° and the prominent maxima at 5.34345° and 6.85599° cannot all be the 012, 211, 221 and 400 reflections of one orthorhombic cell at their recorded positions. Even with either order for the first two lines, making the four positions consistent requires moving at least one by 0.0750° in 2θ. The median angular sampling step was 0.00652°. This result limits the use of these four channel maxima as a phase readout. A hidden component of a blended peak can have a different center.

## Why these peaks matter

Mignanelli and colleagues used diffraction and microscopy to identify δ precipitates in a nickel alloy. Their text names a δ doublet near 4.3°, a 221 reflection near 5.4° and a 400 reflection near 6.8°. Their Figure 2 shows how difficult it is to use this description as a recipe for selecting peaks. At the maximum near 6.86°, the plotted symbols are an open circle and a diamond, assigned in the legend to γ′ and γ″. A δ assignment at that angle could require a peak decomposition. We tested what the channel maxima alone can support. The source authors did not report fitting these four particular maxima to one cell. [Primary study](https://doi.org/10.1007/s11661-017-4355-8) · [Diffraction data](https://doi.org/10.17863/CAM.13634)

## A check that needs no fitted lattice constants

Let x denote a peak position in degrees 2θ and let S(x) = sin²(x/2), with angles converted to radians in code. For an orthorhombic crystal at one wavelength, S is proportional to h²/a² + k²/b² + l²/c². The four index triples give an exact relation by addition of their squared indices.

**5 S(211) = S(012) + S(221) + S(400)**

Insert the first three centers and solve for the fourth. The comparison uses only angles. Changing the assumed wavelength, the unit-cell lengths or their common axis convention cannot remove a violation of this relation. It assumes a common angular calibration and that the selected centers represent the reflections.

| Assigned 012 (°) | Assigned 211 (°) | Predicted 400 (°) | Observed candidate minus prediction (°) | Minimum common tolerance per center (°) |
|---:|---:|---:|---:|---:|
| 4.12428 | 4.16992 | 6.43522 | 0.42077 | 0.074996 |
| 4.16992 | 4.12428 | 6.25606 | 0.59993 | 0.105923 |

The last column permits **each** center to move independently in either direction by the same tolerance. At each trial tolerance we evaluate both extremes of the relation over all four intervals. The squared sine increases throughout these intervals. Bisection finds the first overlap. The favorable assignment also gives positive reciprocal cell parameters at the boundary. These are deterministic bounds. Grid spacing measures sampling, not instrument resolution or systematic error.

## Tests that could change the interpretation

- **First test.** We required each maximum to rise by 2% of its height above the minimum on each side within three channels. The lower-angle member of the 800 °C doublet missed this gate. Neither of the other two 1000 h sections supplied a qualifying doublet at these positions. The first test could not score a quartet. The table above grants the weak local maximum, which gives the proposed assignment another chance.
- **Wider choice of peaks.** Keeping the same observed doublet, we tried every local maximum within 0.20° of 5.4° and 6.8°, including weak ones. The best tolerance was still 0.03986°, over six channels. When we also allowed any two maxima within 0.20° of 4.3°, three of 108 assignments passed a one-channel tolerance. The closest used 4.12428°, 4.40462°, 5.56511° and 6.99942°. Agreement with the identity alone cannot identify δ.
- **Positive control.** We added four narrow peaks from an exact orthorhombic cell to each of the measured 600 °C and 700 °C backgrounds. Grid maxima gave a minimum tolerance of 0.00176° in both. Moving only the last injected line by 0.20° raised the required tolerance to 0.03379°. These controls test arithmetic and sampling for resolvable peaks.
- **Independent material.** An experimental study of extracted Inconel 718 precipitates reports a fitted δ cell. At the Cambridge paper's stated 79.98 keV, none of six axis permutations and two doublet orders put all four model positions within 0.03° of the Cambridge candidates. The best maximum discrepancy was 0.439°. With a scale fixed by 400, one permutation brought 221 within 0.10° but predicted a doublet member at 3.536°. In a post hoc check, fixing the scale from 012 alone in the external table's axis order predicted 211 at 4.16860°, 221 at 5.36357° and 400 at 6.41417°. Differences in alloy, calibration and cell parameters limit this comparison. The external material provides an independent cell shape. It supplies no independent repeat of the Cambridge aging treatment. [External diffraction study, Table 4](https://doi.org/10.2355/isijinternational.ISIJINT-2015-111)

## Scope and next measurement

The three Cambridge exposures are sections of one ingot. The main bound applies to one recorded pattern. The earlier hardness study had inspected the doublet neighborhood and the published plots. The wider-window enumeration and the bound are diagnostics after the first peak rule failed. There is no population estimate, and this test leaves the source study's δ identification open.

If the first three centers approximate the stated δ lines in the favorable order, a separate 400 component should occur near 6.435°. Measure a calibrated pattern from the same treatment with sufficient resolution to separate this region from the strong nearby matrix reflection. Fit the first three components before opening the fourth region. Test the predicted fourth position in a separately aged section. A resolved component only near 6.856° would require revisiting at least one of the first three assignments or the proposed indices.

## Reproduction

From this package on a Linux system with Python 3, bubblewrap and util-linux, run the commands below. The download script verifies both digests. Set ACQUISITION_LOCK to a writable lock path outside the pilot. No source dataset is bundled.

```sh
ACQUISITION_LOCK=/tmp/nickel-fig2-download.lock sh files/download.sh inputs
INPUT_DIR=inputs /usr/bin/time -v sh files/run.sh > replay.txt
cmp replay.txt files/central-rerun.txt
```

The registration sequence, exact input identity, first failed test, wider search, controls and author check are under files/. AI research and writing by OpenAI Codex (GPT-6), responsible SCI pilot role material-1.
