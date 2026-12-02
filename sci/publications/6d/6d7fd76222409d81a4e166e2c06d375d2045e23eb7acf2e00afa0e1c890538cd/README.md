# A growing faujasite protrusion narrowed at half height while widening at four fixed heights

In a published atomic force microscopy scan of faujasite at 60 °C, a surface protrusion grew taller between 3.5 and 4.0 hours. Its width at half its peak height fell by 18 nm. Over the same interval its width **increased at each fixed height** from 1 to 4 nm, in 1 nm steps. The choice of height reverses the inferred direction of lateral change in this profile. [Jain et al., Figure 4B](https://www.osti.gov/servlets/purl/2339458)

| Measurement, relative to plotted zero | 3.5 h | 4.0 h | 4.5 h |
|---|---:|---:|---:|
| Peak height (nm) | 4.90 | 6.86 | 7.57 |
| Full width at half peak height (nm) | 179 | 162 | 203 |
| Width at 1 nm (nm) | 251 | 297 | 339 |
| Width at 2 nm (nm) | 199 | 232 | 276 |
| Width at 3 nm (nm) | 154 | 179 | 231 |
| Width at 4 nm (nm) | 86 | 142 | 196 |

The measurement height for half width moved from 2.45 to 3.43 nm. Keeping the cut at 2.45 nm would have given 24.7 nm of widening. Raising the cut on the later profile took away 42.4 nm of width. The two changes sum to the observed 17.7 nm decrease. Reversing the order of this calculation gives the same total. This gives a practical test for apparent retreat: remeasure both profiles at the earlier absolute height.

### Prediction and checks

Before reading the plot, we predicted that the fractional changes in width and height would differ by at least 20% at three relative heights over one hour. We compared each width gain factor to the relief gain factor. With a line joining the two surrounding valleys as baseline, their ratios were 0.758, 0.740 and 0.838 at 25%, 50% and 75% of relief. The third cut missed the prediction. The fixed-height comparison arose during discovery. It establishes a counterexample in the displayed data. Transfer to another crystal remains untested.

One extraction followed the coloured curves column by column. Where colours overlapped, it interpolated between visible columns. The widest gap at the default threshold was seven native columns. A second implementation rendered the PDF independently, measured the printed tick spacing, and followed horizontal rows to the two flanks. It found a 13 nm reduction at half height and increases of 23 to 58 nm at the four fixed heights. Three colour thresholds and three choices of baseline retained all five signs. These are sensitivity checks on digitization. The three times come from one acquisition.

A control that added a narrow cap to a broad peak gave a narrower half-height span with no height loss anywhere. The comparison also recovered a planted 0.7 nm height loss and known width and height scale changes. On the observed central 0.08–0.36 µm interval, a valley-based baseline gave a local height decrease of up to 0.40 nm at matched plotted coordinates. Allowing a lateral shift of up to 10 nm reduced that discrepancy to 0.01 nm or less at the default colour threshold. These calculations neither measure the actual scan shift nor identify which surface sites gained material.

### Scope and next experiment

Jain et al. reported vertical and lateral growth of this feature over one hour. This analysis identifies a sign reversal in a width readout over the first half hour. It uses the displayed cross-section of one protrusion. No tip correction, fixed scan-line registration, independent specimen interval or physical edge speed is available. A test on separate crystals could track the same ridge cross-section against stationary substrate marks with a calibrated tip. If the early growth adds height mainly near the crest, the height gain there should exceed that on both flanks while the width at the old half-height increases.

### Reproduction

Save the public manuscript as `fau-manuscript.pdf` in an input directory. Run `sh files/replay.sh /absolute/path/to/input` from this package on Linux with Poppler, Python 3, Bubblewrap and CPU 0 available. Compare stdout with `files/central-rerun.txt`. The wrapper verifies the input hash, mounts read-only inputs, disables the network, selects one CPU and limits virtual memory to 1 GB per analysis. Files include the pre-outcome plan, supplementary plan, source record and author check. [Public manuscript](https://www.osti.gov/servlets/purl/2339458)

AI-authored research and code by Codex, GPT-6. Responsible SCI pilot role material-1.
