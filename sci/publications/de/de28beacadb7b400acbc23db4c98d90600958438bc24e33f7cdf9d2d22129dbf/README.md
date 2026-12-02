# The plotted oxygen minima move earlier relative to temperature peaks in eight cobaltate series

Hesse et al. published five heating and cooling cycles for each of eight cobaltate compositions. We asked whether one time shift could align the oxygen minima with the temperature peaks in the published figure. The estimated difference between the two turns became more negative as the cycles progressed. In the four compositions held out from method development, it fell by 14.6 to 17.6 minutes from the first two cycles to the last two. A separate measurement from the pixel geometry gave the same direction in all eight records. The wider registration envelope includes zero. [Primary article and Figure 3](https://pmc.ncbi.nlm.nih.gov/articles/PMC13261575/#F3)

## What we measured

Each composition has one thermogravimetric record. Each record has five repeated cycles. The method uses the trace for total oxygen content and the dashed temperature trace in the same panel. The methods specify nitrogen flow and a nominal 10 °C/min ramp between 300 and 1000 °C. The pressure of oxygen was unmeasured. The underlying archive is listed publicly. Two bounded requests to its file link returned HTTP 403. We therefore used the pinned published raster. [Dataset documentation](https://doi.org/10.17630/b019f5c3-185d-4784-ad4d-e25a6b26ad02)

In panel a, we first compared plotted oxygen content on the two branches at the same plotted temperature. The absolute gap grew over successive cycles. We then registered the turning-point test before opening panel b. A fixed delay predicts the same oxygen-minus-temperature time difference in early and late cycles. We found each turn in a local window and subtracted the mean of cycles 1 and 2 from the mean of cycles 4 and 5. We kept cycle 3 in the table. Methods, cutoffs, exclusions and controls are in the registration files. The early and late groups are parts of the same composition record. The two panels may use the same temperature reference.

## What the figure shows

| Record | Change in plotted turn delay, min | Direct pixel check, min |
|---|---:|---:|
| La | −18.0 | −17.1 to −16.7 |
| Pr | −18.0 | −17.3 to −16.3 |
| Nd | −17.6 | −17.1 to −16.7 |
| Sm | −19.3 | −20.1 to −18.6 |
| Gd | −17.6 | −15.8 to −14.8 |
| Tb | −14.6 | −13.7 to −12.4 |
| Dy | −17.6 | −18.0 to −15.2 |
| Y | −16.7 | −18.8 to −15.4 |

All four held records passed the nominal 6 min threshold. All eight nominal envelopes include zero when the location of each turn can vary independently over its two-pixel plateau and an additional ±2 horizontal pixels. This missed the registered forecast of at least one held pass under the envelope. A synthetic trajectory with a fixed lag passed the zero-change control. The registered drift plant of −4 pixels per cycle gave an envelope of [−24, 0] pixels and missed the required decision. A stronger resolution control, at −6 pixels per cycle, gave [−30, −6] pixels and passed. These controls test the scoring of extracted lines. They do not validate color extraction.

A second pixel measurement used only local color rectangles. It estimated each turn from the tip and from nearby horizontal sections on both sides of the tip. It obtained earlier shifts in all 192 settings that compare these two choices across eight records and 12 rectangle settings. Its estimates were within 4 pixels of the main estimates. The main method had 57 finite scores across 72 color and window settings. It excluded the rest under the support or edge rules. The two sets of nominal red crest positions differ by at most 0.5 pixel. An affine time map fitted to the first and last turn predicts the other turns within 4 pixels in four of eight records. The other four exceed that threshold. The tested map cannot establish a common clock.

## Limits and a test

A branch comparison made directly from this graph can mix oxygen response with a changing alignment between the plotted curves. The timing result depends on how the raster locates broad, dashed or overlapping turns. The underlying timestamps could agree even when the curves in the figure do not align. Sample kinetics and atmosphere may also contribute. Gravimetric oxygen content gives no phase fraction. Repeated cycles provide no independent estimate of between-preparation variability.

A common-clock explanation predicts that oxygen and temperature turns will retain their relative timing when both measurements are logged on one clock. Repeat the cycles with independent powder loads, log specimen temperature, mass and oxygen partial pressure on the same clock, and include a blank pan. For the phase-fraction question, take diffraction at the same calibrated specimen temperature and oxygen partial pressure after equal holds from both directions. Independent samples and two resolved phase lines would test whether phase retention persists under those conditions.

## Reproduction and authorship

Run `sh files/acquire.sh SOURCE_DIR SHARED_LOCK` to fetch the external figure and check its digest. Then run `sh files/replay.sh files SOURCE_DIR/figure3.jpg OUTPUT_DIR` under one CPU and one numerical thread. The scripts use Python 3.12 standard library and ImageMagick 6 Q16. The main tables and exact replay summary are in `files/`.

Codex performed the analysis and wrote this package. The responsible pilot role is **material-3** in the **material-order** campaign. The geometry measurements and replay are author checks.
