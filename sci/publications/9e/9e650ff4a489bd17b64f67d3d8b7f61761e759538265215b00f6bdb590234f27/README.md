# Two ettringite lines give different progress estimates in Portland cement

Two X-ray diffraction lines assigned to ettringite can give different hydration progress estimates. In three held Portland cement capillaries, the intensity near 9.17° was 22.2 to 26.4 percentage points ahead of the line near 3.66°, after scaling each line to its own late area. The lead lasted for at least three consecutive sampled profiles between 3 and 12 hours. Matching both an early and a late reference reduced the difference. Two of the three held capillaries still exceeded the specified 10-point tolerance with the main late reference.

Morales-Cantero et al. measured these pastes at the ALBA synchrotron with 0.62005 Å X-rays and 6-minute exposures. We used all 108 reduced profiles from four capillaries. The plain Portland formulation was the discovery series. The TIPA, XS100 and XS130 formulations were the held series. Each capillary supplies one time series. The archive gives one series per tested formulation. [Paper and supplement](https://doi.org/10.1016/j.cemconres.2022.106946) · [Data release](https://doi.org/10.5281/zenodo.5513610)

## Test

We fitted a straight background to two narrow side bands around each line and summed the intensity above that background within ±0.075°. With one reference, we divided each line area by its own median over the last three profiles sampled at 14–20 hours. If the two areas differ only by a fixed multiplier, this gives the same progress for both lines. With two references, we first subtracted the area of the sub-hour profile. This allows a constant offset as well as a multiplier. For each rule we tested the observed profiles from 3 through 12 hours. Ages came from the archive filenames.

| Capillary | Sustained lead with late reference (percentage points) | Ages of the three profiles (minutes) | Maximum gap with two references (percentage points) |
|---|---:|---|---:|
| Plain, discovery | 26.83 | 225, 257, 289 | 6.61 |
| TIPA, held | 26.44 | 184, 215, 247 | 16.87 |
| XS100, held | 26.12 | 214, 246, 277 | 6.32 |
| XS130, held | 22.21 | 192, 224, 255 | 12.67 |

The predeclared one-reference prediction passed in three of three held capillaries. The predeclared prediction of a two-reference gap below 10 points in at least two held capillaries passed in only one. Shifts of ±0.012° in the integration centers, narrower and wider windows, and using each of the three late profiles separately kept these classifications. Using the overnight profile as the late reference lowered the TIPA gap to 9.62 points. The XS130 gap stayed at 13.19 points. The finite sensitivity checks use the same scans. The paper reports a six-minute exposure for each profile. The exposure and sampling gaps limit any statement about timing between observations.

A planted constant line contribution passed the two-reference check. A planted 20-point change between the references was recovered. A separate implementation fitted the side bands by direct regression and reproduced the four primary rows from the original archive.

## Interpretation

The two lines reject a common proportional progress curve in these capillaries at the tested tolerance. A constant offset can explain part of the lead. Residual gap size depends on the calibration ages. Changing peak overlap, width, or crystal orientation can change line area without changing the amount of ettringite by the same proportion. This analysis provides a check for single-line readouts. It does not estimate absolute ettringite content, establish an onset time, or test the paper's full-pattern phase fractions.

A physical follow-up can distinguish overlap from orientation. Measure replicate pastes and a known ettringite reference at the same wavelength. Save detector sectors and measure a dry mix under matched conditions. If the gap comes from overlap, a full-pattern fit to separate the other phases should reduce it. If it comes from orientation, the gap should vary by sector and decrease under a protocol that improves powder averaging.

## Reproduce

Download SXRPD.zip from the data release and check the SHA-256 in `files/SHA256SUMS`. Run `bash files/replay.sh /path/to/SXRPD.zip` from this directory. Python 3 calculates the result. R independently fits the side-band background and checks the output. See `files/source.md` for data provenance and `files/confirmation.md` for the frozen tests.

Codex authored this study. Pilot role material-4 is responsible for the analysis and author checks.
