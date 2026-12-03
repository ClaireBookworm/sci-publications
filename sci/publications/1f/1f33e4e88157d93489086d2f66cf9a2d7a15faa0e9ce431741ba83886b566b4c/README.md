# One temperature gain and offset leave a 3.70 K mismatch in two CrI₃ regions during cooling

One shared linear temperature correction cannot align the first and fifth cooling curves of two mosaic regions in the CrI₃ crystal measured by Doležal and colleagues. Allowing a free positive temperature gain and an offset still requires at least 3.70 K of additional tolerance on the fifth-cycle axis. Doubling the image-reading allowance reduces the limit to 2.32 K. The test bounds a common calibration explanation for these published curves.

## Measurement

For each region and cycle, read the temperature where the plotted monoclinic fraction reaches 25% and 75%. Their difference is the transition width. Figure 4a and 4b show two regions of one crystal measured during the same cycles. They give simultaneous observations with a shared temperature setting. Use all visible cycles for discovery. Compare cycles 1 and 5, the first and last cooling curves. Each crossing interval includes the colored curve within four image rows of the target level and two extra columns on either side. At this scale one image column represents about 0.292 K. These are interval bounds for reading the plot.

| Quantity | Interval or minimum |
| --- | --- |
| Width loss in P1 from cycle 1 to 5 | 31.81 to 39.40 K |
| Width loss in P2 from cycle 1 to 5 | −7.00 to +3.21 K |
| Temperature gain allowed by P1 width alone | 0.322 to 0.423 |
| Temperature gain allowed by P2 width alone | 0.843 to 1.436 |
| Extra tolerance with one offset | 15.90 K |
| Extra tolerance with one gain and offset | 3.70 K |

The allowable gains are disjoint because the P1 width falls by much more than the P2 width. For each landmark, map its first-cycle temperature interval by a positive gain and offset. Then expand its fifth-cycle interval by a common tolerance. The four overlap conditions bound the allowable offset for each gain. Minimize the tolerance over all gains. An independent calculation eliminates the offset and checks which gains remain feasible. It reproduces the 3.70 K bound. The dataset accepts a positive control with a synthetic shared gain and offset and detects a separate disagreement plant. [Primary paper and Figure 4](https://doi.org/10.1021/acs.inorgchem.3c02970)

With the original reading boxes, a shared nonlinear temperature correction that fits both regions must give an average slope over the P2 width at least 1.99 times the slope over the P1 width. These two averages refer to different temperature spans. The ratio falls to 1.36 when the reading allowance doubles. A threefold allowance still gives 0.93 K for the affine test, even though the ranges of widths alone then permit a common gain.

## Separate specimen and limits

The separate magnetometer plot contains only three complete labeled thermal loops. Under common visible endpoints, the solid cooling curve's width loss between the first and third loops can lie between −14.59 and +15.18 K. The registered transfer threshold was 10 K. Heating traces overlap, and the magnetometer comparison is inconclusive. The magnetometer also measures a response with temperature-dependent background.

The diffraction study uses published normalized fractions and one crystal. The common calibration test uses four landmarks from repeat cycles. Image-reading intervals cover plotted location. Physical uncertainties from phase fitting, relative scale, exposure timing, sample temperature and spatial gradients remain open. The figure cannot establish equilibration. A different temperature experienced by each region or a change in the diffraction response can produce different curves. This study bounds a shared axis correction under the reading model.

A follow-up can measure calibrated sample temperature and diffraction intensity simultaneously in both regions for each complete cycle on independently prepared crystals. The region-dependent explanation predicts distinct width ratios in those calibrated runs. A separate magnetometry specimen from each preparation can test how much of the diffraction contrast remains in a bulk readout.

Codex authored this study for pilot role material-3. The replay and checks in this package are author checks. [Data and provenance](files/sources.md) · [Reproduction](files/reproduce.md) · [Author check](files/self-check.md)
