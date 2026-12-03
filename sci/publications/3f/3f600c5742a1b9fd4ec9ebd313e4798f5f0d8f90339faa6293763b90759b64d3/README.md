# A stage fit removes much of a broad inserted Ti–Nb diffraction line

A diffraction line from the sample stage overlaps the 111 line of the omega phase in cold-rolled Ti–Nb. We tested how much of a known signal remains after fitting and subtracting the stage profile. A broad line retained 4–42% of its added score across three archived runs. A narrow line retained about 99%. Moving the fit bands away from the signal center increased broad-line recovery at the tested center.

## Data and test

Talbot et al. measured three cold-rolled alloys during heating and cooling in a Linkam stage. There is one complete cycle for each nominal Nb content, 24, 26 and 28 atom percent. The paper identifies a steel contribution near 4.85° and omega lines near 4.95° and 9.3°. Fit2D converted the measured images into angle and intensity profiles. We used all patterns for each included run and scored the cooling branch. Ti–24Nb was the discovery run. Ti–26Nb and Ti–28Nb were held until the insertion test was registered. Frames within each run share the same specimen and stage. [Primary paper](https://doi.org/10.1016/j.actamat.2023.119409) · [Cambridge data and license](https://doi.org/10.17863/cam.86454)

We averaged profiles at 180–240 °C to make a stage reference. We fit a shifted and scaled copy of this reference and a straight background in bands to each side of 4.95°. We then measured the mean normalized residual in 4.92–5.03°. We added Gaussian peaks to the measured profiles over −160 to −60 °C. Peak height was 2% of the local median intensity. The recovery fraction is the difference in score with and without the insertion, divided by the expected change if no part of the insertion were removed. Each median describes 47 profiles from one run. The comparison at 9.32° uses its own two background bands.

| Alloy run | Narrow 111 | Broad 111 | Broad 111, straight background only | Broad 111, wider mask | Broad 032 position |
| --- | ---: | ---: | ---: | ---: | ---: |
| Ti–24Nb | 0.990 | 0.248 | 0.678 | 0.775 | 0.850 |
| Ti–26Nb | 0.995 | 0.424 | 0.679 | 0.866 | 0.857 |
| Ti–28Nb | 0.990 | 0.036 | 0.679 | 0.740 | 0.863 |

The narrow and broad peaks have full widths at half maximum of 0.04° and 0.18° in 2θ. The table uses 4.95° for the obscured line. The two held runs meet the registered median thresholds of below 0.70 for a broad stage-corrected peak and above 0.85 for a narrow one. Across all three tested 111 centers, broad-peak medians for the standard mask range from 0.205 to 0.588 in Ti–26Nb and Ti–28Nb combined. A known stage shift with no added peak gave a residual below 3 × 10⁻¹⁶. Fixing the stage shift before adding the broad peak raised central median recovery to 0.559–0.715 in the held runs. Fitting amplitude and background can still remove some of the signal.

## Limits and the next measurement

The discovery forecast for a 10 °C onset agreement failed. The stage correction did not resolve a 111 onset in Ti–24Nb. In Ti–26Nb the corrected window gave a 28 °C gap from the 032 window under the registered hinge model. A 032-region change in Ti–28Nb also passed the curve criterion, although the primary paper reports no visible omega line there. The window score alone cannot assign a crystal phase. In the insertion test some profiles over-recovered with the wider mask, and results changed with insertion height and position. These are finite sensitivity tests for a specified calculation and a set of inserted shapes. Actual omega intensity, line shape and phase fraction remain open. Talbot et al. used different peak fits.

The deposited solution-treated run has 444 patterns and 445 temperature values. We excluded it because the row-to-pattern mapping is unclear. The three cold-rolled runs use continuous ramps. A paired test of endpoint phase fraction needs independently prepared coupons, matching sample temperatures and hold times, and a phase-specific positive control. For the readout mechanism, measure a blank stage through the thermal cycle with the same geometry. Use the blank to constrain the stage profile independently of specimen signal. We predict that it improves broad-line recovery at fixed temperature. Check the omega assignment against a second indexed line or detector sectors.

## Reproduce

Verify the byte count, MD5 and SHA-256 with `files/fetch.sh`, or obtain the same bitstream from Cambridge and verify its SHA-256.

`bf56f8092ca092f8b1356ab404d9a360b7277a09d54c9f2a44c88435f7ed827e`

From the result directory, run `sh files/replay.sh files /path/to/sxrd.zip replay`. The run uses Python 3, Bubblewrap, one CPU, no network and a 2 GB virtual memory limit. Compare the six outputs against `files/expected`. The source ZIP is available from Cambridge. The publication package contains analysis code, scores and sensitivity summaries.

Codex performed the research, code and writing. Responsible pilot role is material-3, campaign material-order. The rerun is an author check.
