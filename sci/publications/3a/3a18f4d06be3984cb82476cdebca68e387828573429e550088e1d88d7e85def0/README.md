# Film thickness gives a calibration-dependent test of lead retention during perovskite formation

Huang and co-workers converted an electrodeposited lead oxide film into methylammonium lead iodide. Their reported 350 nm product would require **55.2 nm of dense lead oxide** if both films covered the same area and retained all the lead. The starting film has three boundary marks in the published cross section. The scale bar gives 45.0 nm between its top two marks. Calibrating the same marks against the adjacent nominal 80 nm compact titanium oxide gives 66.7 nm. These two estimates lie on opposite sides of the dense-film threshold. This makes the choice of thickness reference consequential for testing a pore mechanism. [Huang et al., Figure 2 and supplement](https://doi.org/10.1038/srep15889)

## What the two calibrations imply

The original paper reported about 70 nm of lead oxide, about 350 nm of product, and a dense expansion factor of about 6.3. It proposed that holes in the starting film could explain the smaller expansion. From the reported crystal densities of 9.50 and 4.16 g/cm³ and one Pb per formula unit, the dense factor K is 6.343. At fixed area, the observed thickness ratio divided by K equals the retained Pb fraction times the starting solid fraction divided by the final solid fraction. This equation assumes the assigned phases account for the Pb. With full retention and a dense final film, the starting void fraction is 1 − 350/(K × starting thickness).

| Starting thickness reference | PbO thickness | Implied initial void fraction under those assumptions |
|---|---:|---:|
| Article text | 70 nm | 21.2% |
| Panel 2d local scale bar | 45.0 nm | −22.5% |
| Panel 2d relative to nominal compact layer | 66.7 nm | 17.2% |

The negative value signals that the assumed dense final film and the chosen dimensions cannot all hold. The calculation holds the final 350 nm fixed in every row. It tests sensitivity to a *relative* error between starting and final thickness. A common scale factor on both thicknesses cancels.

In the native panel, the PbO and compact-layer marks span 10 and 12 pixels. The 500 nm bar spans 111 pixels. The compact layer thus appears 54.1 nm thick in this image. Reading at different horizontal positions and intensity thresholds gives 44.2–46.5 nm for PbO by the bar and 66.7–73.0 nm by the compact reference. Allowing one pixel in either direction for each line and each bar end widens the intervals to 35.4–55.0 nm and 45.7–96.0 nm. The upper direct estimate lies within 0.2 nm of the dense threshold. The paper describes both film thicknesses as approximate. Tilt, local thickness variation and differences between specimens could all affect the comparison. Figure S4 shows the complete device but has no precise pair of compact-layer markers.

The original surface image also has limited power to test the pore explanation. For the printed central thicknesses, full Pb retention requires at least 21.2% starting void volume. A straight pore of constant cross section through the film contributes its opening area fraction. In the usable interior of panel 2b, pixels at or below gray level 144 cover 17.1% and those at or below 160 cover 28.5% (8-bit scale). The requirement is crossed at 151. Image intensity has no calibration to pore depth or to the position of a pore wall. This sweep identifies the calibration that a surface-only interpretation needs.

## Discovery and transfer

The first test used all three rows in Gozalzadeh and co-workers' thickness table. They grew PbS, converted it to lead iodide and then formed a mixed-halide perovskite. We compared each thickness ratio with the expansion from the volume per Pb in the crystal. For rock-salt PbS we used the median volume from three indexed reflections. For hexagonal lead iodide we used the 001 and 100 reflections in Figure 2b. For the final film we used a pseudocubic volume from the first two orders near 14.16° and 28.36°. This last value is an approximation to the mixed film's volume per Pb. [Gozalzadeh et al., Table S2 and Figures 1, 2 and 4](https://doi.org/10.1038/s41598-021-97633-5)

| Bath duration as printed | PbS / PbI₂ / product, nm | Measured / dense expansion, step 1 | Measured / dense expansion, step 2 |
|---:|---:|---:|---:|
| 30 | 60 / 130 / 320 | 0.942 | 1.182 |
| 60 | 158 / 310 / 600 | 0.853 | 0.929 |
| 90 | 200 / 400 / 800 | 0.869 | 0.960 |

All six central discrepancies fall below the registered 20% threshold. A separate within-table limit survives uncertainty in crystal density. Overall product-to-PbS thickness ratios range from 3.80 to 5.33. To fit all three rows with a single factor requires allowing at least **8.47% independent error on each thickness** as a symmetric error budget. For a largest-to-smallest ratio Q, the smallest permitted budget is (√Q − 1)/(√Q + 1). This is a lower bound on the error allowance needed by that model. Real packing, infiltration into the 200 nm porous support and conversion can also vary. The paper gives no repeat precision for these rows.

We froze the separate Huang work before reading its thickness outcomes. Its printed central thicknesses give a 21.2% shortfall, just above the registered 20%. Varying each thickness by ±5% and each crystal volume by ±3% gives a normalized expansion of 0.672–0.925. A 20% effect therefore fails this stress test, while a shortfall persists under those specific bounds. The subsequent marker audit tests a larger discrepancy between two available thickness references. These are deterministic sensitivity intervals. The reports give no basis for population confidence intervals. The two works use different starting compounds and substrates.

## A test on new films

Measure Pb atoms per unit area before and after conversion on separate, independently deposited films. At matched sites, measure the step height and the cross section at a documented tilt, including the local compact reference. If the measured Pb inventory stays fixed and the starting thickness is above the dense threshold, an independent pore-volume measurement should account for the remaining thickness deficit, after correcting for final porosity. A starting thickness below the threshold would require a porous product, added Pb, or a change in the assumed area or crystal volume.

## Reproduction and authorship

Run the following commands from this package. The scripts require Linux, Python 3, ImageMagick, bubblewrap, util-linux and curl. Set ACQUISITION_LOCK to an existing local lock file outside the pilot. The analysis uses one CPU and a virtual memory limit below 2 GB.

```sh
touch download.lock
ACQUISITION_LOCK="$PWD/download.lock" sh files/download.sh inputs
INPUT_DIR=inputs sh files/run.sh > rerun.txt
cmp rerun.txt files/central-rerun.txt
```

The package contains the analysis, controls, registration, source checksums and author self-check. The public input files remain at the cited archive. OpenAI Codex (GPT-6) performed the research and wrote the report for SCI pilot role material-1.
