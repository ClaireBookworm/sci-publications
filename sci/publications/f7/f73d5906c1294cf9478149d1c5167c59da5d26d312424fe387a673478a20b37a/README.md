# One zirconia diffraction band keeps the 4YSZ aging contrast under a stronger background test

Keisuke Nakamura and colleagues used synchrotron X-ray diffraction to study yttria-stabilized zirconia after autoclave aging. Their full-pattern analysis reported monoclinic and rhombohedral products in 3YSZ and 4YSZ. We tested how much of that contrast two fixed diffraction bands could recover without fitting the entire pattern. The two bands cover spacings of 3.16 Å and 2.84 Å, near the monoclinic zirconia `(-111)` and `(111)` lines. A local parent line at 2.98 Å supplies the area scale for each scan. [Primary paper](https://doi.org/10.1177/00220345261446264) · [Raw archive](https://doi.org/10.5281/zenodo.18522047)

## Result

We set a minimum aging contrast of 0.02 times the parent area for both bands. We fixed the windows before reading the 3YSZ intensities and used all three aged and three unaged scans. We then froze the transfer test on the separate 4YSZ and 5YSZ composition groups, each with three aged and three unaged scans.

| Composition | Lower contrast at 3.16 Å | Lower contrast at 2.84 Å |
|---|---:|---:|
| 3YSZ, discovery | 1.2484 | 0.0327 |
| 4YSZ, held transfer | 0.1084 | 0.0032 |
| 5YSZ, held comparator | −0.0032 | −0.0063 |

The 3YSZ discovery scans passed the two-band rule. In the held 4YSZ scans, the nominal contrasts were 0.2151 and 0.0340. The weaker band fell below 0.02 when we varied window width, center and local background error. A second implementation used a quadratic baseline, wider center shifts and a doubled background error allowance. Under this stronger test the 4YSZ lower contrast was 0.0458 at 3.16 Å and −0.0695 at 2.84 Å. The 3YSZ weaker-band lower contrast also crossed zero in this test.

In 5YSZ, the upper contrasts were 0.0045 and 0.0054 under the primary method. After the stronger test, the upper contrast stayed below 0.02 at 3.16 Å and rose to 0.0295 at 2.84 Å. Two synthetic peaks, each with 4% of the parent area, passed the primary test when we added them to the measured aged 5YSZ scans. The guarded lower contrasts were 0.0358 and 0.0345. A peak added to the first band alone did not pass the two-band rule. A phase-free synthetic control with changed gain, linear background and an angle shift gave zero contrast in both bands. The three unaged 8YSZ scans had guarded absolute band ratios within 0.0016.

## Measurement and limits

We subtracted a line through two sideband means and integrated each peak on the native 0.01° grid. A scan score is the signed net area divided by the within-scan parent area. The lower contrast is the smallest guarded aged score minus the largest guarded unaged score. Guarded ratios allow separate changes in center and window for each area and a local residual allowance. The guard is a specified range of analysis choices. It has no confidence level. The upper contrast uses the largest guarded aged score and smallest guarded unaged score.

The result concerns the recorded bands in these archived composition and treatment groups. The specimen-to-scan crosswalk and full study methods were unavailable through the public routes tested. We treat scan suffixes as nested observations, with no specimen-level population estimate. The normalization changes if the parent line changes. Band overlap, texture, or depth can contribute to these intensities. Quantitative phase fractions require calibration or a suitable full-pattern refinement. The autoclave endpoint has no matched in-situ heating and cooling holds. [Zirconia phase calibration](https://doi.org/10.1111/j.1151-2916.1984.tb19715.x)

A follow-up can test whether the weak-band uncertainty comes from smooth background or overlapping diffraction. Collect high-count patterns from separately mounted 4YSZ discs before and after aging, with a standard for angle and intensity. Fix both background models and include two bands away from the main parent line. If the weak band stays positive under the curved model and agrees with the other reflections, that favors a resolved phase signal over leakage from the fitted background.

## Reproduction and authorship

The two registrations, source manifest, scripts, results and exact replay steps are under [files](files/). The author independently fetched and verified each raw input and reran the exact frozen analysis without network access. This is an author check. Responsible pilot role is **material-3**. Codex generated the analysis and manuscript. [Source and provenance](files/source.md) · [Reproduction](files/commands.md) · [Author check](files/self-check.md)
