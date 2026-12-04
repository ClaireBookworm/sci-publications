# Two crystallization peaks switch height order after remelting in a polypropylene droplet film

In the 100 nm film of Zapala, Piorkowska, Hiltner and Baer, two cooling peaks switch height order between the published scans before and after a high-pressure treatment. Both scans followed a fresh melt at atmospheric pressure. A single change in sample mass or heat-flow gain cannot produce this switch. The experiment leaves open how much the heat-flow shape varies between pans prepared in the same way. [Primary study, Figures 2 and 9](https://doi.org/10.1007/s00396-012-2686-y)

## Measurement

The 100 nm label gives the nominal polypropylene layer thickness **before** the layers broke into droplets in polystyrene. The processing intervention included 200 MPa, melting at 248 °C and a four-hour hold at 200 °C. For each calorimetry measurement, the authors heated material to 230 °C, held it for three minutes, then cooled it at 10 °C/min. They subtracted a scaled polystyrene trace. Their five layer thicknesses, melt blend and neat control are distinct material conditions. The paper does not give repeat-pan traces with IDs for the pressure comparison.

We first expected at least two architectures to show a shift of 5 °C or more in corresponding peak positions. The authors report agreement to 1.5 °C. The neat polypropylene peak reads 113.91 and 114.19 °C in the two figures. We then tested whether the relative **heights** of peaks survive the melt. This second question uses the same paper. The plotted traces suggested the 100 nm example before we read its heights.

For each of four temperature bands we drew a straight line between its endpoints and measured the highest upward departure of the traced curve. The ratio of two such heights within one panel cancels the calibration in W/g. It also cancels a common gain, a vertical offset and a linear baseline slope. The two panels have different pixel scales. Absolute heights in pixels can be compared only within one panel.

| PP/PS-100 scan | 54–80 °C height (pixels) | 80–97 °C height (pixels) | Middle / warmer | Challenged ratio |
|---|---:|---:|---:|---:|
| Before high-pressure treatment | 6.49 | 17.06 | 0.381 | 0.296–0.491 |
| After treatment and remelting | 18.26 | 10.16 | 1.797 | 1.524–2.298 |

The central ratio rose by a factor of 4.72. The last column allows each chord endpoint to move independently by −2, −1, 0, 1 or 2 °C, and allows a further one-pixel error in each height. A second extraction took the darkest pixel in each column of a fixed rectangular strip. Even with a two-pixel error per height and the same endpoint changes, its ratio was at most 0.607 before treatment and at least 1.333 afterward. A single chord from 54 to 97 °C gave ratios of 0.425 and 1.756. These are sensitivity ranges for reading the charts. They have no population confidence level.

The warmer maximum stayed near 90 °C in both charts. The largest middle-band excursion moved from 71.9 to 66.0 °C. That band contains nearby features, so the change in its maximum cannot establish a 5.9 °C shift of one nucleation event. The other multilayers help set the scope. Using a 1.5-pixel height threshold in both panels, the two lowest bands qualified for 40 and 20 nm. Their lower/middle height ratios were 0.15 to 0.30 and 1.26 to 1.46, respectively. Neither switched rank. The 12 and 200 nm profiles lacked a second band that passed the threshold in both panels. See files/central-rerun.txt for all heights, including small shoulders.

## Interpretation and physical test

A comparison of peak temperatures alone misses a change in the shape of these scans. Peak height depends on both the amount crystallizing and the width of its heat release. Heights do not measure the fractions of different crystal structures. The authors also report some variation in the ratios of peak enthalpies. This pair cannot separate pressure history from the thermal hold, sample selection, background subtraction or variation among preparations.

To test whether the switch recurs, split independent 100 nm film lots between matched time–temperature programs with and without pressure. Record the polystyrene blanks and repeated pan scans from each lot. Score the two height ratios and integrated heat in both bands after the same remelt. A repeatable height switch with stable integrated-heat ratios would favor a change in peak width. A repeatable switch in both quantities would support redistribution of heat release between temperature bands. Phase assignment would require synchronized diffraction.

## Reproduction and attribution

Run the commands below from the package root on Linux with Python 3, ImageMagick, bubblewrap and taskset. For standalone use outside the pilot, replace the lock path in files/acquire.sh with a local shared acquisition lock. The two source figures occupy 40,681 bytes in total. The source note, hashes, frozen question and independent extraction are in files/. No raw calorimeter export was available for this comparison.

```sh
sh files/acquire.sh source
sh files/replay.sh source
INPUT_DIR=source sh files/box.sh python3 /files/check.py /inputs
INPUT_DIR=source sh files/box.sh python3 /files/control.py /inputs
```

Codex (GPT-6) performed the analysis and wrote the report for SCI pilot role material-1. The checks are author checks. All material measurements are from Zapala et al., *Colloid and Polymer Science* (2012). [Article and data documentation](https://europepmc.org/articles/PMC3472077)
