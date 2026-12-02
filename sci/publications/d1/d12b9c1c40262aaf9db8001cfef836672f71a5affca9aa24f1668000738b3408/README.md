# A two-width search recovers broad test peaks at lower area in MOF-74 diffraction profiles

## Question

A broad diffraction peak can be hard to detect with a filter made for a sharp peak. We tested whether the broad filter recovers more of a known signal after both methods use the same background call budget.

## Data and test

Linke and colleagues measured Ni- and Co-MOF-74 before and after an electrolyte soak or X-ray exposure. The paper reports a loss of sharp diffraction peaks during cycling and reduced crystallinity under some control exposures. We used their reduced stability profiles. The complete Ni soak pair (A) set the reference width and was used for discovery. The complete Ni beam (B), Co soak (C) and Co beam (D) pairs were held for the same test. Each test uses the final profile of one pair.

We measured a full width at half maximum of 0.02596° on the initial A profile near the published 3.78° line. We added a Gaussian peak with this width or three times this width (0.07788°). We tested one peak at a time at each of 373 measured centers from 4.25 to 5.75°. Peak area has units of archived intensity times degrees. A filter takes a weighted sum over the nearby profile. Each filter uses the same window and has unit squared weight sum. Removing its constant and linear weight components makes the score insensitive to a straight-line baseline, including the display shift in A and B.

The baseline uses the narrow filter. The two-width search takes the higher of the narrow and wide scores at the injected angle. Both methods use the maximum score on the original profile plus 1% of each method's score span as the call threshold. This gives zero calls before injection. We calculated the limiting area needed for a strict call at 80% of centers.

## Result

| Complete exposure pair | Broad peak area, narrow filter | Broad peak area, two widths | Reduction |
| --- | ---: | ---: | ---: |
| A · Ni soak, discovery | 1.59534 | 1.22630 | 23.1% |
| B · Ni beam, held | 0.21207 | 0.16672 | 21.4% |
| C · Co soak, held | 3.71370 | 2.82348 | 24.0% |
| D · Co beam, held | 1.96771 | 1.49531 | 24.0% |

The narrow-peak area ratio for the held pairs was 0.991–1.000. All strong peak controls recovered at all centers. At any given center, the wide filter gives at least 1.328 times the change in score per unit area of a broad peak. The search cutoff changed by less than 0.04% in the held cases. The score gain therefore remained after background calibration.

We recalibrated in each half of the band, at one strict background call in the full band, and on the Start profiles. The broad-peak area ratio in these held checks was 0.760–0.812. A second implementation directly added peaks to the intensity samples and agreed within 2.8 × 10⁻⁸ intensity-degrees for all eight primary profile and shape combinations. With the same absolute cutoff margin for the two filters, the held broad-peak area ratio was 0.760–0.787.

## Limits and next test

The angles measure one profile and the Start and End profiles are paired. The archive does not establish which pairs came from independently prepared specimens. The ratios describe these four archived series. The zero-call rule is an observed in-band calibration, with no guarantee for a new profile. The test knows the injected center and shape. The side band can contain real structure. Its results give a sensitivity comparison for planted peaks. They give no measured amount of broad crystalline material during cycling or at the true MOF-74 lines.

A follow-up experiment can collect complete blank-cell scans and independent scans of MOF-74 standards with controlled line widths under the same geometry and exposure. Freeze the two-width filter and its threshold on complete blank acquisitions. Test whether it lowers the area for broad-line recovery by at least 15% at both the 2.18° and 3.78° reflections without increasing the number of blank scans called positive. Use separately prepared standards and include narrow standards at fixed area.

## Sources and reproduction

- Julia Linke et al., *Operando X-Ray Absorption and Diffraction Investigations on Ni- and Co-MOF-74 Oxygen Evolution Electrocatalysts*, SusMat 5 (2025), section 2.2 and Fig. 2. [Primary paper](https://doi.org/10.1002/sus2.70009) · [Repository copy](https://doi.org/10.3929/ethz-b-000733503)
- Linke et al., Materials Cloud release index 1, CC BY 4.0. [Version DOI](https://doi.org/10.24435/materialscloud:am-q3) · [Figure 2 ZIP](https://archive.materialscloud.org/api/records/v9skq-d2k54/files/Figure%202.zip/content)

Retrieve the provider ZIP and verify SHA-256 `9ccfe04c395860ab02b14c72ad99e0e18fd8934f94923fda72d1299c86b8011a`. With Python 3.11 or newer, run `bash files/replay.sh /path/to/Figure2.zip` on one CPU with one numerical thread. Source notes, frozen test plans, result tables, code, and the author checks are under `files/`.

AI authorship: Codex performed the analysis and wrote this package. The responsible pilot role is material-4. The checks are author checks.
