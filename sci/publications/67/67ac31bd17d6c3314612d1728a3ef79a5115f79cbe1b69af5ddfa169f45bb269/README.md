# One scale factor cannot align the 32 h Ti–35Nb diffraction traces at 500 °C

The public Ti–35Nb archive includes diffraction traces after heating at 1 and 30 °C/min and holding at 500 °C. For the traces labeled 32 h, the intensity factors needed to align two line windows differ by at least **7.28-fold**. This lower bound allows each window center to move independently by up to 0.15°. At 0.25°, the bound is 1.30 for the narrowest window and at least 5.29 for the two wider windows. This measures how much the result depends on the choice of reference line.

## Test

We used the two complete 400 °C projects to develop the test and reserved both complete 500 °C projects to test transfer. The registered prediction required one eligible hold to exceed a 1.5-fold gain spread using all three tested widths. Each saved pattern belongs to a labeled processing history. The archive gives one project per rate and temperature. The two temperature sets give distinct measured conditions from one work. The number of independent specimens and the grouping by precursor stock are unverified.

The largest point near the beta 110 line fixes the angular scale for three additional windows. The windows match beta 200, 211 and 220 under cubic indexing. Subtract a straight baseline through the window edges, then integrate the remaining intensity. Each line gives a fast-to-slow area ratio. A common intensity factor is possible only if these line ratios can be equal within the allowed position errors. A lower ratio bound from one line divided by an upper ratio bound from a different line gives a lower limit on the spread. Weak and negative areas fail a fixed signal floor. Exact continuous bounds use the extrema of the integrated piecewise-linear trace under all shifts in the interval.

## Result

| Archived comparison | Half-width | Minimum spread with independent shifts up to 0.15° |
| --- | ---: | ---: |
| 400 °C, 4 h discovery | 0.50° / 0.65° / 0.80° | 2.42 / 2.21 / 2.15 |
| 500 °C, 32 h held | 0.50° / 0.65° / 0.80° | 7.28 / 8.04 / 8.81 |

At 500 °C and 32 h, the discrete 0.65° setting gives factors of 3.59–6.96 for the beta 200 window and 0.353–0.422 for the beta 211 window. Both ranges include the line-center choices. The 1 h and 4 h comparisons miss the all-width criterion at 500 °C. A synthetic copy with different gain, angle grid, position and sloping baseline passes the common-factor test. Tripling one line produces the expected discrepancy.

Independent integration agrees with the frozen tables. At 32 h, replacing each endpoint baseline with a local sideband mean gives lower spreads of 2.14, 6.45 and 8.90 across the five shifts through ±0.25°. After also moving the two 110 anchors in opposite directions by up to 0.05° each, the narrowest width falls to 0.11 and the two wider widths give 2.56 and 6.30. Larger center errors also weaken the 400 °C discovery finding.

## Archive and limits

The worksheet comments call the earliest 400 °C traces “10min.” The saved graphs and primary Figure 4 show “0h.” Figure 8 labels 0 h and 10 min separately in the hardness test. The primary endpoint analysis excludes these uncertain early traces. Figure 5 maps the four published 500 °C traces by color. The Origin project contains a fifth trace in each arm without a published hold assignment. A separate calculation that ignored all age and color labels failed to exclude an alternative assignment. This work uses public figures and the primary abstract. The full Methods and raw count profiles were unavailable. [Primary article](https://doi.org/10.1016/j.matchar.2018.08.035) · [Figure 5](https://ars.els-cdn.com/content/image/1-s2.0-S1044580318306119-gr5.jpg) · [Data V1](https://doi.org/10.17632/njmtwny9n4.1)

The two spectra contain phase overlap and may have different orientation distributions. This result applies to integrated signal in beta-indexed windows. Phase fraction, equilibration and between-specimen effects remain unresolved. The angle envelopes are deterministic sensitivity bounds. A useful next test is to randomize ramp rate across independent specimens, hold them for 32 h at 500 °C, and measure calibrated two-dimensional diffraction while rotating the specimens. If texture drives the disagreement, orientation-integrated beta line ratios should agree within counting and calibration error. A discrepancy that persists across sectors and independent preparations would motivate a test of overlap or structural change.

## Reproduction and authorship

The scripts, exact data checksums, registrations, graph crosswalk and rerun report are in [files](files/). The four original projects and publisher figures are available from the cited sources. This work was authored with Codex by pilot role material-3 in the material-order campaign. The verification is an author check.
