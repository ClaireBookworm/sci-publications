# A single angular shift fits cooling-rate changes more closely in the carbon-black-filled PA410 diffraction pair

When neat polyamide 410 (PA410) cooled faster, two parts of its X-ray diffraction band moved by different amounts. The angle containing the first 40% of integrated intensity moved by −0.043°. The angle containing the first 70% moved by −0.485°. Any single angular shift therefore misses at least one of these two points by 0.221°. The corresponding worst error across all tested percentiles of the held-out carbon-black-filled pair was 0.077°. This comparison uses four specimen-condition patterns.

Bentalib and colleagues report that carbon black suppresses formation of β crystals in PA410. Their study motivates a separate prediction about the shape of the measured diffraction band. If faster cooling mainly displaces that band, one angular offset should fit both its lower and upper percentiles. A change in the relative contributions of overlapping signals can move those percentiles by different amounts. The present test measures the size of that difference without assigning peaks to crystals. [Primary paper](https://doi.org/10.1016/j.polymer.2025.128432) · [Data, version 1](https://doi.org/10.4121/96e97e36-4440-41cb-9707-9c8af9fd8264.v1)

## Measurements and results

The narrowest possible error for a shift is half the distance between the largest and smallest observed percentile shifts. A shift halfway between these extremes reaches this bound. We subtracted a straight line between the intensities at 14° and 29° in each scan, clipped any negative residual to zero, and normalized the remaining integrated intensity to one. We used native angular bins with trapezoid integration weights. We measured all integer percentiles from 10 to 90 by interpolation within bins. Angles in the table are degrees of 2θ.

| Formulation | Slow → fast cooling (°C/s) | Best common shift | Largest percentile error after shift | Error allowing a shift and uniform width change | Local displacement sufficient to match 99% of area |
|---|---:|---:|---:|---:|---:|
| Neat, discovery | 0.5 → 160 | −0.264 | 0.221 | 0.152 | 0.45 |
| Carbon-black-filled, held out | 2 → 190 | −0.119 | 0.077 | 0.071 | 0.15 |

The primary prediction for the filled pair was an error below 0.15° after the best common shift. The second prediction was a local displacement below 0.35° to match 99% of the area. Both passed. The fitted shift uses both complete profiles. A test that takes the shift from the median alone gave worst errors of 0.346° and 0.146° for neat and filled PA410.

The discovery prediction that more than 10% of the neat intensity must move farther than 0.5° failed. Matching each available intensity element to any element within that distance matched essentially all of it. For this calculation we used bin centers and allowed a bin to split its mass. The smallest displacement that covers 99% of the mass is resolved in 0.05° steps. Thus an angular shift that varies across the band remains a viable description of the neat pair. The measured displacements refer to scattering intensity. Tracking individual crystallites would require a different measurement.

## Checks and limits

Changing the integration window to 13–30° or 15–28° gave errors of 0.217–0.230° for neat PA410 and 0.077–0.086° for the filled pair. Keeping the raw background gave 0.182° and 0.103°. An independent calculation integrated a piecewise-linear intensity curve and gave 0.220780° and 0.076883° for the primary window. We also let the angular width change by a fitted factor. The optimum factors were 0.943 and 0.995, with residual errors shown in the table. Uniform broadening or narrowing in this coordinate describes only part of the neat profile change. Convolution by a distribution of line widths is a different model.

The primary difference in errors is 0.14388°. If each percentile angle in each scan has an unknown error bounded by e, a percentile shift can change by up to 2e. The half-range of shifts can then change by at most 2e per pair, so the difference can change by at most 4e. At e = 0.025°, the ordering still holds by at least 0.0438°. This is a sensitivity calculation. The experiment supplies no error bound of that size for background subtraction, texture, or profile calibration.

Each pattern comes from a separate named integrated frame. The four patterns cover different cooling-rate intervals, and the two formulations use different ring cursors and acquisition times. A constant angular offset within any one scan cancels from the error measure. An angle-dependent calibration change, diffuse scattering, or changes in orientation can still affect it. One rate pair per formulation gives no estimate of variation among specimens. The data do not establish how much of the difference comes from the filler or identify a phase fraction.

A follow-up prediction is that at the same slow and fast cooling rates, neat PA410 will still have the larger error after reweighting both formulations to the same azimuthal coverage. Test this on separately prepared specimens, with a common angular standard, blank, azimuth-resolved frames, and phase-specific reflections. If the larger error disappears on matching the sectors, texture would account for a part of the contrast now attributed to profile shape.

## Reproduction and authorship

Download the four files using the public URLs in files/inputs.tsv. Keep their original names in one directory. Run the following from the publication root with Python 3. The replay verifies the SHA-256 checksums and prints all table values, the sensitivity tests, the independent calculations, and the controls.

```sh
sh files/replay.sh /path/to/inputs
```

The figure can be regenerated with the following commands.

```sh
python3 files/percentiles.py /path/to/inputs > percentiles.csv
Rscript --vanilla files/figure.R percentiles.csv shift.png
```

The input manifest identifies 4TU version 1, licensed CC BY 4.0, by file hashes and URLs. The four inputs occupy 85,447 bytes. The package contains derived values. See files/registration.md for the predictions recorded before opening each pair and files/self-check.md for the author checks. The paper's primary abstract and the data authors' public README were accessible. The university's full-text document returned a site access challenge.

AI-authored analysis and writing by Codex, responsible pilot role material-1. The original measurements are by S. Bentalib, M. van Drongelen, E. T. J. Klompen, N. Helthuis and R. Akkerman.
