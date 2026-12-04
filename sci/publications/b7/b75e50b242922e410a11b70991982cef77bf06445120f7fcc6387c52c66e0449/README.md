# Pressure uncertainty leaves a high-spin fraction gap in three X-ray diffraction loops

We tested whether one pressure response can explain the high-spin fraction on compression and decompression of [Fe(pap-5NO₂)₂]. Gracia et al. reported a pressure loop from X-ray diffraction. We calculated how much of that loop remains when each pressure and fraction can vary within set limits. The high-spin fraction is the percent of molecules assigned to the high-spin state.

We used three fresh sample loadings from one study. The 310 K loading was the first test. We reserved the 320 and 330 K loadings for the transfer test. Each loading has two pressure legs. We used the entire fraction table for each loading and kept the rows within their loading. The 320 K table has a group of pressure reversals near the turn. All four plausible assignments of those rows give the same primary result.

## Result

| Loading | Pressure interval (kbar) | Minimum compression excess (percentage points) |
|---|---:|---:|
| 310 K, first test | 0.70–1.10 | 42.45 |
| 320 K, reserved test | 1.40–1.50 | 82.97 |
| 330 K, reserved test | 2.50–2.70 | 73.94 |

The pressure allowance is ±0.20 kbar for every point. The fraction allowance is ±2 percentage points for every point. These are test conditions. The lower bound applies at every pressure inside the listed interval, conditional on a nonincreasing response on each leg. Each reserved loading passes the registered 15-point threshold. At ±0.75 kbar and ±2 points the reserved bounds still reach 18.63 and 37.32 points, respectively. At ±0.40 kbar the 310 K test loses its interval of positive width. The limits for finding any positive-width interval with a gap of at least 15 points are pressure half-widths strictly below 0.40, 0.80 and 1.15 kbar, respectively, at ±2 points. These limits apply to this table-based test.

## Method

A compression reading at a guaranteed higher pressure gives a lower fraction bound at the test pressure. A decompression reading at a guaranteed lower pressure gives an upper fraction bound. We also require both legs to bracket the test pressure even after allowing the full pressure error. We subtract the upper bound from the lower bound. We check each pressure interval for which the guaranteed ordering stays fixed. Any positive value rules out a single nonincreasing response under the stated allowances. The calculation requires no interpolation. It allows calibration errors to vary independently for all readings and includes separate turn and fraction-error checks. The first planted control missed because its large slope used up much of the planted difference. Flat bands 30 points apart tested detection of a resolvable difference. An identical nonlinear curve and a leg swap checked false direction and false detection.

## Limits and next test

The paper describes the fractions as approximate. The small fraction allowance needs calibration before it can be used as an instrument specification. The order model permits arbitrary decreases and flat segments. It assumes each leg remains nonincreasing in pressure. The independent loadings use different temperatures, so the result establishes transfer across these loadings. The source has no measured equal dwell for the two approaches. A genuine pressure-path contrast can come from slow conversion or another form of history dependence.

For a follow-up, use several fresh loadings at each temperature. Approach the listed pressure interval from both directions with the same pressure steps and scan schedule. Record the NaCl calibrant pressure and the fraction through successive holds. Slow conversion predicts that the gap shrinks as the holds get longer. A sustained gap after the within-hold changes are below calibrated fraction error would set a lower time limit on retention.

## Sources and reproduction

The primary source is Gracia et al., Sections 2 and 3.2, Figure 5 and Figure S3. The data come from the authors' Digital CSIC archive. Reproduce the check on Linux with Python 3.10 or later, Bash, curl, unzip, taskset, flock and GNU time. Run `bash files/replay.sh /tmp/spin-replay`. Outside the pilot, set `DOWNLOAD_LOCK` to an existing writable local lock file. The script checks the archive checksum and compares all three output tables byte for byte. [Paper](https://doi.org/10.1039/D5TA00033E) · [Data and license](https://doi.org/10.20350/digitalcsic/16990)

Codex performed the analysis and wrote this report. Responsible pilot role is material-3. The separate calculation is an author self-check.
