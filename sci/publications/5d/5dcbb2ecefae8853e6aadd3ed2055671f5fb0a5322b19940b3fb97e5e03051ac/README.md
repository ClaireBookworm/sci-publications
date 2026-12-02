# Two vanadium dioxide diffraction signals need more than 11% extra tolerance to track one monotone quantity

In Otto et al.’s laser-excited polycrystalline VO₂ film, the 220 gain and the reduction of the 30−2 peak together rule out a simple reading of the published amplitudes. Even if each reflection responds nonlinearly, **a single underlying quantity cannot order both amplitudes monotonically unless at least one reading moves by another 11.57% of its measured signal span**. This allowance is in addition to a box that covers the plotted error bars. The bound remains 8.42% after removal of any one of the 15 matched fluences, with spans recalculated on the retained data. The claim concerns the amplitudes in the published fluence scan. [Otto et al., primary paper](https://doi.org/10.1073/pnas.1808414115) · [Measured panel, Fig. 4a of the author manuscript](https://arxiv.org/abs/1805.01430v1)

## What distinguishes the explanations?

A change in transformed fraction can change two diffraction intensities by different amounts. For a mixture of two fixed endpoint intensities, each intensity is a linear function of that fraction, with its own slope and intercept. More generally, suppose each peak changes in only one direction as the same underlying quantity increases. Every pair of doses must then give the same relative ordering of the two signals, apart from ties. The underlying quantity can itself rise and fall with dose. A dose-dependent change in scattering sensitivity, more than one varying structural quantity, or different time windows in the two peak measurements can break this prediction.

Otto et al. already reported that the two fundamental peaks reach a maximum near 20 mJ/cm². We measured how much error would be necessary to explain the joint order of the peaks and which peak pairs discriminate between models. From about 5 to 23 mJ/cm² the 30−2 reduction and 220 gain both increase. From about 15.2 to 33.0 mJ/cm² the 30−2 reduction increases while the 220 gain decreases. A change of baseline or monotone recalibration cannot remove both orderings at the stated tolerance.

## Measured limits

Each value is the additional displacement permitted in **each** coordinate as a percentage of that peak’s measured maximum minus minimum. Both coordinates may move in whichever direction favors the model. The affine column gives the smallest such tolerance for a straight line with any slope and intercept. The order column gives a lower bound for two arbitrary monotone responses. A zero lower bound leaves the order test unresolved.

| Acquisition and peak pair | Matched fluences | Affine tolerance at symbol centers | Affine tolerance after graphical allowance | Order lower bound after graphical allowance |
|---|---:|---:|---:|---:|
| Xu, 102 and 200, 10 ps | 39 | 9.66% | 3.21% | 0% |
| Morrison, 220 and 30−2 amplitudes | 11 | 16.37% | 8.74% | 0% |
| Otto, 200 and 220 amplitudes | 16 | 7.67% | 2.69% | 1.72% |
| Otto, 200 and 30−2 amplitudes | 15 | 11.22% | 6.19% | 2.81% |
| Otto, 220 and 30−2 amplitudes | 15 | 16.32% | 11.84% | 11.57% |

Xu et al. found a common onset near 3.1 mJ/cm² for two reflections of a freestanding quasi-single-crystal film. At 300 K and 10 ps, their 39 paired changes fit an affine relation within the predeclared 5% tolerance after a one-symbol-radius allowance. Forcing the line through the reported differential zero requires 3.35%. Restricting to the 27 doses above the onset requires 3.51% with that same zero. The practical failure predicted at discovery did not occur. Overlapping square marks in the four colder panels prevented a reliable reading of every individual center. As a separate sensitivity check, ten equal fluence bins per panel gave at most 0.47% extra tolerance after a 12-pixel allowance on the median colored ink heights. Binning can suppress individual departures. [Xu et al.](https://doi.org/10.1038/s41467-023-37000-2)

Morrison’s two fitted response amplitudes give an 8.74% affine mismatch after the graphical allowance. That mismatch can fall to zero after one dose is removed. The comparison with Otto uses two reports from the same research group. The fast and slow amplitudes may sample different parts of a time trace. Neither amplitude panel establishes transfer of Xu’s fixed-delay measurement to an independent film. Other screened diffraction papers reported one peak family across fluence, or multiple peaks across time at one dose. [Morrison et al.](https://doi.org/10.1126/science.1253779) · [Measured panel, Fig. 2D of the author manuscript](https://arxiv.org/abs/1407.1304v1)

## Calculation and checks

Each fluence contributes one paired reading within a work. We read all common plotted doses without interpolation. In Otto’s panel the 30−2 series has one fewer matched dose than the 200 and 220 series. We used every eligible pair. Xu’s published vector rings gave the coordinate and outer symbol radius. In Morrison we used the larger of the square radius and visible error-bar extent, plus 0.15 drawing unit. In Otto we allowed ±30 pixels for every amplitude on the specified enlargement, covering every visible vertical error bar. Graphical bounds describe the printed measurements. They have no statistical coverage. The works provide no replicate-level sampling error for this analysis.

For the affine fit, scale each axis by its own observed span. Write a trial line with normal vector n whose two absolute components sum to one. Project each measurement box onto n. If the projected intervals leave a gap, half the gap is the extra coordinate tolerance needed for that line orientation. Minimize over all orientations. An independent calculation checks all ordered pairs of interval constraints and searches for the first feasible error.

For the order bound, take a pair of doses with conflicting order for a chosen sign. On each axis subtract both points’ allowed errors from their separation and divide by the axis span. Half the smaller remaining separation is the extra allowance needed before the two points can even tie on one axis. Take the largest such bound over dose pairs, then the smaller bound over the two relative signs. This permits arbitrary nonlinear monotone responses. All steps use observed spans and allow independent errors at every point.

A separate color-based reading of Otto’s centers with ±32 pixels still gives an 11.27% order bound. An exact nonlinear monotone control gives zero, and a planted reversal gives the known 25% bound. Removing one dose at a time, testing all three peak pairs, allowing offsets, and replacing the line by monotone responses probe different ways the result could fail.

## Interpretation and next measurement

The largest obstruction comes from pairing a fundamental peak with the reflection sensitive to vanadium pairing. It constrains the use of these reported amplitudes as interchangeable indicators of progress. A physical explanation remains open because the amplitudes combine signal evolution over time and can depend on texture, backgrounds and scattering factors. A discriminating experiment would record 220 and 30−2 together at the same delay in each independently prepared film, across the 5–33 mJ/cm² range, with incident flux, pre-pulse counts and uncertainty for each pair. Persistence of both opposite orderings in simultaneous intensities would rule out the timing-window explanation at that delay.

## Reproduction

Use Python 3, Poppler, ImageMagick 6 and curl. Base R draws the figure. From the package directory run the following commands with new input and output directories.

```sh
flock /tmp/vo2-fluence-download.lock sh files/fetch.sh /tmp/vo2-fluence-input
sh files/replay.sh /tmp/vo2-fluence-input /tmp/vo2-fluence-output > /tmp/vo2-fluence-run.txt
diff -u files/central-rerun.txt /tmp/vo2-fluence-run.txt
Rscript --vanilla files/figure.R /tmp/vo2-fluence-output/pairs.csv /tmp/vo2-fluence.png
```

The source versions, input digests, frozen predictions, measured coordinates, order witnesses and author self-check are under files/. The coordinator handles signing and submission. AI research and writing by OpenAI Codex, responsible SCI pilot role material-1.
