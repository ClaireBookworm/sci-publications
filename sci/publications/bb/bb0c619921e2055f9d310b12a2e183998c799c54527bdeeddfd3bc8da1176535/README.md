# The plotted potassium fresnoite exposure strain exceeds its local thermal range

During 360 X-ray rotations of one K₂V₃O₈ crystal at nominal 100 K, the refined lattice contracted along the a axis and expanded along c. We tested if a temperature excursion alone could give both changes on the temperature curves in the same paper. With a start within 17 K of 100 K and a change of up to 29 K, the closest plotted thermal change still misses the measured change by at least 234 parts per million (ppm) in one axis. The test includes the dark pixels of the plotted error bars. The separation falls to 93 ppm when we stretch the plot scales in opposing directions by two pixels. At that scale setting, an additional 150 ppm of uncertainty allows overlap.

## Question and measurements

Can shifts in the lattice constants act as a thermometer during repeated diffraction scans? A temperature-only model has one start and end temperature. It must predict the changes in both lattice axes with that same pair. Grzechnik et al. reported cyclic refinements from full single-crystal X-ray rotations. We used their Figure 11 exposure series and Figure 3 temperature sweeps. The exposure run used a separate K₂V₃O₈ crystal from the plotted thermal calibration. We then applied the test to the two Rb₂V₃O₈ exposure runs in Figure 15.

Each complete exposure sequence is one acquisition unit. The plotted scans within a sequence are repeated readings. Cyclic refinement also carries values from earlier scans into later scans. The two axes are separate measured lattice quantities. Reported volume uses those same axes. [Primary article](https://doi.org/10.1107/S2052520623000999) · [Open HAL version 1](https://hal.science/hal-05080025v1/document)

## Test and results

The score is the smallest additional strain allowance needed for the exposure and temperature rectangles to overlap in both axes. Strain is the natural log of the ratio of final to initial lattice length, multiplied by one million. The temperature rectangles use paired approximately 2 K columns from both published thermal series. Combining the two series and allowing either axis to take any value within its ink range gives the temperature-only model more freedom. In potassium, the exposure bounds use the full stroke ranges in the first and last 20 scans, including error-bar ink. In rubidium, the test uses the median markers in the first and last five scans, with a two-pixel allowance at each end.

| Complete exposure sequence | Approximate central a change (ppm) | Approximate central c change (ppm) | Minimum local gap (ppm) |
| --- | ---: | ---: | ---: |
| K₂V₃O₈, 100 K, 360 rotations | −1328 | +2814 | 234 |
| Rb₂V₃O₈, 100 K, 20 rotations | −295 | +676 | 0 |
| Rb₂V₃O₈, 250 K, 40 rotations | −59 | +248 | 0 |

A first crop of the potassium plot included label strokes and gave zero separation. We kept this failed table. With the labels outside the crop, the a-axis exposure bound was −1704 to −956 ppm. The c-axis bound was +2305 to +3406 ppm. The a-axis-only gap was 30 ppm. The paired-axis model made the stronger test. A planted temperature-only displacement had zero gap, and a large planted strain outside the thermal range had a gap above 3700 ppm. A separate feasibility calculation agreed with the paired-axis score to within 1 ppm.

The potassium bounds overlap the thermal envelope when any two temperatures on the plot are allowed. The held rubidium runs also overlap in the local test, and only the 250 K overlap matched the registered prediction. A square-template marker check found differences of up to three pixels from the manual rubidium picks. These held runs give no evidence for transfer of the potassium separation. In particular, the plotted Rb₂V₃O₈ sweep starts at 108 K. Overlap of the pooled-species rectangles also does not establish a physical thermal path for either crystal.

## Limits and next test

This is a finite comparison of published plots. It has no precision estimate across crystals. Plot-scale error, unobserved specimen temperatures, specimen differences, angular calibration, and changes from sequential fitting can affect the interpretation. The test limits a local temperature-only explanation for this one run under the stated chart and error assumptions. It gives no microscopic cause for the residual strain.

A follow-up prediction is that, at a measured temperature stable to 2 K, the two-axis strain separation will increase with accumulated dose across new K₂V₃O₈ crystals. Test this with alternating low and high flux on separate matched mounts, a reference crystal or calibrated specimen thermometer, and independent refinement of each complete rotation. Time-matched low-dose scans can test whether elapsed time alone reproduces the result.

## Reproduce

Run `sh files/replay.sh /tmp/fresnoite-replay` with Python 3, Poppler, ImageMagick, GNU Time and curl. The replay fetches the versioned HAL PDF, verifies the PDF and three figure hashes, and writes six comparison tables. A second argument can point to an existing PDF with the same hash. The public PDF and detector data are outside this package. Figure provenance and measurement grouping are in [source.md](files/source.md). Registered plans, numeric results, author checks and the fresh replay record are under `files/`.

AI authorship. Codex carried out the analysis and wrote this report. Responsible pilot role is SCI material-3, material-order. The verification is an author check.
