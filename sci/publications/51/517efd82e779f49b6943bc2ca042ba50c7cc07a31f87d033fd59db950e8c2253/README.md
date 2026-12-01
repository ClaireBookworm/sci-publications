# A companion reflection limits one origin of the middle peak in methylammonium lead iodide at 335 K

In one published powder scan, **at most 56.1% of the signal in the middle window at 335 K can come from shifted tetragonal 004 reflections** if each such reflection retains a 220 partner with at least half its area and the same translated line shape. The remaining signal could include shifted 220 reflections. Their 004 partners fall partly behind another curve in the published image. The bound concerns the integrated signal above a local baseline. It does not estimate a cubic phase fraction. [Whitfield et al., Supplementary Figs. 8 and 10](https://doi.org/10.1038/srep35685)

Whitfield et al. identified cubic and tetragonal coexistence from their diffraction measurements. We tested a specific alternative to that assignment. A population of tetragonal regions can have an arbitrary distribution of common dilations. A dilated region can put either one of its two reflections at the apparent cubic line. It must put the other reflection in a separate band. The test uses the counts in that band. It needs no fit to the distribution of dilations.

## Where to look for the partner

At 335 K the pseudocubic lengths in the hydrogenated powder are 6.29270 Å (tetragonal basal), 6.32086 Å (tetragonal axial) and 6.30519 Å (cubic). The axial 004 has lower reciprocal radius than the basal 220. A common dilation translates both by the same distance in log reciprocal radius. Their spacing stays fixed at 100 ln(6.32086/6.29270), about 0.447 log percent. A 004 contribution at the middle line sends its 220 partner to the right. A 220 contribution sends its 004 partner to the left.

We used a half-width of 0.025 log percent for each line and varied each lattice length by ±0.001 Å. Relative to the nominal cubic position, the fixed middle window at 335 K spans −0.04086 to +0.04086 log percent. The right search band lies at about +0.37392 to +0.51907. The left band lies at about −0.51907 to −0.37392. All 15 coexistence temperatures in the 322–336 K scan provide two exterior bands clear of the original doublet windows. The narrowest remaining gap is 0.05983 log percent at 328 K. An extra bounded change of doublet splitting would widen each search band by that change. The 335 K intensity result uses the original bands. [Lattice readings and complete band table](files/outputs/main.txt)

For each source region consider any area that its lower member contributes inside the middle window. Translation puts at least half as much area in the right window if the upper/lower integrated area ratio is at least 0.5. Adding nonnegative contributions from all regions preserves the inequality, even for an asymmetric or broad shared profile. Thus the fraction of middle-window signal attributable to lower members cannot exceed twice the measured right-to-middle area ratio. The opposite direction requires a separate bound on the inverse area ratio. Uniform intensity scaling cancels. [Method and conditions](files/proof.md)

## What the published profiles resolve

The native image contains a stack of curves drawn in perspective. At 335 K the right search band and part of the middle peak are clear. We included every column that might contribute to the right band and retained only whole, unobscured columns guaranteed to contribute in the middle. We used the full colored stroke and a further two pixels of baseline allowance. The cubic lattice length and reported wavelength predict a summit at column 418.82. The measured summit is at 418. The bounds below allow continuous changes in the center, angle and horizontal scale. Each row concerns one existing trace.

| Profile and calibration | Exterior area divided by middle area, upper bound |
|---|---:|
| 335 K, right band, center ±2 pixels, separate worst-case band limits | 0.3422 |
| 335 K, right band, same calibration for both bands, center ±2 pixels | 0.2803 |
| 335 K, right band, same calibration, center ±4 pixels | 0.5699 |
| 335 K, left band, same calibration, center ±2 pixels | 3.2714 |
| 350 K cubic control, both bands, worst of all 15 window designs | 0.3356 |

The common-calibration value before rounding is 0.280236, giving the 56.1% limit. A stricter ink threshold gives 0.260432. Our target of a right-to-middle bound below 0.25 failed. A four-pixel center allowance removes the constraint on a wholly shifted-004 origin. We could not exclude the opposite assignment at two pixels. These are deterministic image and model sensitivities. The figure gives no independent count errors for the obscured curves.

The 350 K single cubic line serves as a same-powder control. Its two-band ratios range from 0.032 to 0.072 at the nominal calibration. Its adverse upper bound misses our target of 0.25 but remains below 0.5. Adding a shifted copy with half the measured line area gave ratios of 0.681–0.763 across 90 placements. A numerical pair of narrow lines attains 0.5 exactly. Removing the partner, allowing the splitting to collapse, or giving the partner a different line shape can reduce the ratio to zero. These controls test the measurement logic. They do not establish the area ratio of individual regions. [Control outputs](files/outputs/replay.txt)

A separate powder work did not support transfer of the window locations. None of the six temperatures in Baikie et al. gave more than 0.05 log percent of nominal exterior clearance, including either reading of their inconsistent 85 °C axial length. All six basal and cubic length intervals overlap within one reported error. The earlier readings from this work were already known. This is an independent specimen and a failed transfer, with no blind specimen confirmation of the 335 K intensity bound. [Baikie et al., Tables 4–5](https://doi.org/10.1039/C3TA10518K)

## Physical test

Record flat, count-calibrated 004, 220 and middle-line profiles in fresh, independently prepared powders or matched films. Measure the 220-to-004 area range, orientation coverage, and line-shape transfer using tetragonal controls in the same geometry. Freeze the three windows from lattice lengths determined in other reflections. A shifted 004 population predicts increasing right-band area of at least the calibrated fraction of its middle-band area. Allow unrelated positive counts in the exterior band when setting the upper limit. A separate cubic contribution can increase middle area without that rise. Variable axial strain, different broadening and strong preferred orientation need their own controls.

## Reproduction

From this directory run:

```sh
sh files/isolated.sh . > /tmp/companion-main.txt
cmp /tmp/companion-main.txt files/outputs/main.txt
sh files/isolated.sh . replay.sh > /tmp/companion-replay.txt
cmp /tmp/companion-replay.txt files/outputs/replay.txt
sh files/isolated.sh . plot.sh > /tmp/companion.png
```

Source-image replay commands, versions, rights, grouping and exclusions appear in the source ledger. AI author and responsible pilot role are Codex and material-2. The checks are author self-checks. No deposition-level conclusion about a film intermediate was possible from the assigned cache. [Sources](files/sources.md) · [Author check](files/author-check.md)
