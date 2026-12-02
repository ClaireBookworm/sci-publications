# One 110 °C reference map covers bright regions in the BaTiO₃ (102) cooling display

## Question

Hershkovitz and colleagues report that the BaTiO₃ (102) diffraction pattern
changes during cooling near the ferroelectric transition. We ask whether
bright regions in the published maps extend past the areas occupied by
measured reference maps. We also test how the result changes when the
reference set includes observations farther from the transition.
[Primary study and supplement](https://doi.org/10.1002/adma.202516507)

## Result

The 124.50 °C cooling frame contains connected regions of 167 and 181
bright pixels in two projections outside the near-transition reference area
with an eight-pixel allowance. Adding the 110 °C cooling map reduces both
areas to zero at the same allowance. The region sizes with the added map
are 26 and 49 pixels at four pixels of allowance and 12 and 18 at five.
With the original reference maps the same frame passes all seven
display settings, including the strict setting with a 12-pixel allowance.
The 110 °C map is the only extra cooling map when we include every map
outside 123–126 °C in the reference set.

The predeclared rule required 20 connected bright pixels in two
projections at one temperature. The table lists the number of frames that
pass this rule between 123 and 126 °C. The temperature ranges for the
reference maps are in the registration files.

| Reflection | Cooling frames | Heating frames | Cooling calls | Heating calls |
| --- | ---: | ---: | ---: | ---: |
| (102), discovery | 55 | 78 | 2 | 0 |
| (104), transfer | 39 | 50 | 0 | 0 |
| (222), transfer | 71 | 51 | 0 | 0 |

The transfer prediction missed in both pairs at all seven settings.
The reference intervals and the positions of the raw transitions can
differ across reflections. The measured limit applies to the preset
display test in the specified temperature window. The two comparisons
provide no estimate of between-crystal variation.

## Method and controls

Each movie contains three projections of diffraction intensity. We
resize decoded frames to 1250 by 546 pixels and keep panel interiors
away from labels and axes. A color mask identifies bright pixels. A
second mask marks all areas that depart from the background color in
at least one reference frame. We expand this reference mask by a
fixed pixel radius. The statistic is the area of the largest
four-neighbor bright region outside the expanded mask.

The near-transition mask allows intensity changes within the observed
region and small changes in position. In all 18 panel controls, shifted
reference regions gave zero area outside the mask and the 253-pixel spot
added outside the mask was detected in full. Every reference frame has
zero area outside its own reference mask. A separate algorithm that uses
exact integer disk expansion and a pixel flood fill agrees on all 399
primary (102) panel areas. Replaying the analysis on a fresh download
gives identical result files.

## Scope and physical test

The 110 °C map supplies a measured location for bright scattering in
the projections. This makes a test of new plotted support near
124.50 °C sensitive to the reference temperatures. The result does
not measure three-dimensional component overlap or the amounts of
the crystalline phases. Projection overlap, contrast limits, local
strain, rotation and temperature drift can affect the display. The
study also uses other measurements to interpret the intermediate
state. The analysis here uses only the published movie projections.

A physical test would collect native calibrated reciprocal-space
volumes in separate crystals. Approach the same specimen temperature
from above and below, hold for equal measured times and record the
full three-dimensional maps at two late waits. Fit the cubic and
tetragonal domain peaks from both nearby terminal states and a wider
low-temperature range. Hold out entire crystals. A region that
remains outside the drift-adjusted three-dimensional reference
predictions at both waits would favor a separate scattering
configuration over a change in the populations of the reference
domains.

## Reproduction

The published data are author supplements under CC BY 4.0, accession
PMC13137769.1. The source ledger gives object IDs and documented
public URLs. The six MP4s are fetched separately from this package.
The package records the temperatures from the displayed labels.

On Linux with FFmpeg, Python, NumPy, SciPy and bubblewrap, make empty
input and output directories. Set LIBRARIES to an absolute directory
containing the Python libraries for the chosen system Python.

```sh
mkdir input output
bash files/fetch.sh input files/video-sha256.txt
bash files/sandbox.sh files input output "$LIBRARIES" run-all.sh
cmp output/summary.txt files/summary.txt
```

The sandbox uses a single CPU, a 1.5 GB virtual memory limit, a clean
environment and no network access. The recorded lane used NumPy 2.5.5
and SciPy 1.18.1. The shell paths in the sandbox script match the recorded
Linux layout. The tables record all frames, including ones outside
the test interval.

Codex performed the analysis and wrote this report. The responsible
pilot role is material-3 for the material-order campaign. The author
performed the checks in this package. Independent specimen
confirmation and community review remain separate.
