# A quarter-row shift can reduce the EuTe₄ C3 map contrast below 25%

Two diffraction maps of EuTe₄ at nominal 300 K show different intensity profiles near one weak satellite. Both maps come from one reported thermal cycle. In these maps, the ratio of the C3 satellite core to the strip toward the central Bragg peak is at least 1.307 times larger on cooling than on heating when the relative horizontal shift is at most one eighth of a grid row. At one quarter row, a feasible shift reduces the ratio to 1.106. The cooling profile remains more concentrated in the core at that wider tolerance under the tested interpolation. This gives a registration requirement for measuring a 25% contrast with these windows.

## Test

Zhang et al. report stronger forbidden satellites on cooling at 300 K. A finite integration box can change that comparison by admitting signal from the neighboring Bragg peak. We first tested whether two of three forbidden-to-allowed ratios showed at least 20% larger values on cooling with both original and expanded boxes. All three missed that criterion after independent registration and background allowances. In C3, the nominal cooling-to-heating double ratio fell from 1.350 to 0.777 when the box grew. With the alternative vertical orientation it fell from 1.426 to 0.937. The two horizontal rows added toward the Bragg peak account for about 95% of the extra heating-map area in both orientations.

We then compared the C3 core with a fixed strip on the side toward the Bragg peak. Both areas are excess above a local baseline. Their ratio is invariant to a positive gain and an additive intensity offset in each map. Between integer grid rows we interpolated each excess area linearly. We allowed ±1 row absolute shift in each map, independent ±1-bin displacements along the second axis, independent background choices, both plausible vertical orientations, and two vertical widths. At relative shifts up to 1/8 row, every allowed setting cleared the 25% target. For the 1/4-row result, one setting uses a −3/4 row shift on cooling and −1 row on heating. A second program checks the continuous threshold over the entire allowed shift region. Synthetic equal-map and planted core-change controls recover 1.00 and 1.50. The wider all-band translation control demonstrates signal overlap in C1.

## Scope and next test

The workbook provides processed map values without units, axis coordinates, or an intensity transform. The paper body, plotted panel labels and worksheet names agree on the 300 K pair. The caption gives a different start temperature. Our bounds are in grid rows and map units. The physical count response, actual specimen temperature, dwell times, and phase fractions remain unverified. Both maps are part of one acquisition cycle, and the C3 statistic was chosen after the initial test. These are finite sensitivity bounds.

A follow-up can use independently mounted flakes and the same calibrated local 300 K and dwell on both approaches. Record the reciprocal-space grid and fit the isolated satellite and Bragg tail in a joint intensity model. The hypothesis is that the cooling map has a higher C3 core-to-tail ratio after independent registration to Bragg centroids. It predicts the same direction across flakes after peak-separation uncertainty and repeat-dwell variation are included.

## Reproduce and inspect

The exact input hashes, public routes and replay commands are in [sources.md](files/sources.md). The first-score plan, control correction, targeted spatial plan, and relative shift plan record the order of decisions. The outputs report every tested channel, control, registration allowance and threshold check. A fresh public-byte replay matched the five main analysis outputs. The separate author check tests the arithmetic and the strongest interpretation the maps support. [Author check](files/self-check.md)

AI authorship. Codex carried out the research and writing. The responsible pilot role is material-3 in the material-order mission. The result uses Zhang et al.’s diffraction measurements and Figure 4a. [Primary paper](https://doi.org/10.1038/s41563-025-02360-1) · [Data v1.0](https://doi.org/10.7910/DVN/BVWZVL)
