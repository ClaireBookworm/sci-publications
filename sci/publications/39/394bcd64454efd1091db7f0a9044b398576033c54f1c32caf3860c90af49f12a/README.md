# A shared growth path for two salt deposits requires a 40% retreat of one front

In two evaporating glass capillaries, the salt deposit grew both along the glass (axial extent) and away from it (radial extent). Could the deposits have passed through the same shapes at different speeds? For the two published trajectories, any common path through all the measured shapes must retreat on at least one axis by **40.14% of its final extent**. The largest recorded retreats within the separate trajectories were only 1.33% and 3.85%.

Rodríguez-Rodríguez and colleagues reported stepwise axial growth at 20% initial salt and more closely coupled growth at 5%. They linked intermittency to liquid entering the salt. Here we quantify what any shared path must do, even if its clock can speed up, slow down or pause without limit. The independent comparison units are the two published condition trajectories, one per concentration at 10% relative humidity. Each has 212 paired measurements 40 s apart. The source divides each front by its own final extent. A change in final size alone therefore has no effect on this comparison. [Article, Fig. 3C](https://arxiv.org/abs/2607.11587v2) · [Source data](https://doi.org/10.5281/zenodo.23763654)

## Two shapes set the limit

| Initial NaCl | Time on the archive clock | Axial fraction | Radial fraction |
|---|---:|---:|---:|
| 20% | 1320 s | 0.09951 | 0.70909 |
| 5% | 2760 s | 0.50833 | 0.30769 |

Whichever shape a common path visits first, it must then lose at least 0.40140 radially or 0.40883 axially. The two times can be reassigned freely. An explicit order of all 424 observations attains a maximum retreat of exactly 0.401398601, so the pair gives a sharp limit. Joining successive states of that order by straight lines constructs such a path. At least one of the experiments would have to miss most of this retreat. The path construction was an exploratory challenge to the assumption about motion between images.

## Registered test and attempts to explain the difference

The registered test held out the complete 5% curve. For each observed point, we allowed the other curve to occupy any position inside the rectangle between two consecutive measurements. This permits the axial and radial fronts to advance at different times within a frame interval. We used the largest error on either normalized axis and searched *every* interval, even allowing them out of order. The largest point-to-rectangle distance gives a lower limit on the discrepancy for any shared clock if the fronts stay inside those rectangles.

| Comparison | Largest coordinate discrepancy, in final-extent units |
|---|---:|
| Equal fraction of elapsed time, linear interpolation | 0.80429 |
| Best possible clock, lower limit allowing any position in each rectangle | 0.40140 |
| Attainable upper limit with linear interpolation and an ordered matching of frames | 0.46060 |
| Lower limit with independent ±10% coordinate scaling in both runs | 0.31283 |

The 0.40140 lower limit appeared in both directions. It exceeded the preregistered 0.10 threshold. Using only the interior 80% of each time record as candidate witnesses gave the same bounds. The scale challenge allowed even frame-specific multipliers within the stated limits. A shared line traced at different speeds gave zero, and an imposed change of route gave 0.40. If every normalized coordinate has absolute error at most *e*, the two-point retreat limit decreases by at most *2e*. With a 0.05 error allowance on every reading, at least 0.3014 retreat is still required. This is a deterministic error allowance. Experimental tracking errors were not supplied.

For the exploratory exact result we searched interleavings of the two observed sequences. After the first *i* and *j* readings from each run, the largest value seen on each axis is fixed regardless of their order. Appending the next reading incurs the drop from those maxima. Keeping the smaller worst drop over the two possible predecessors gives the optimum. The published order and the two-point lower limit allow an independent check without this algorithm.

## Scope and experimental prediction

The data measure projected front positions. They provide no absolute salt mass, three-dimensional shape, or cross-run error estimate. One series per condition cannot separate concentration from capillary-to-capillary variation. We did not align the front clock to the separate meniscus or greyscale panels. An unconstrained common path with large unobserved reversals remains possible.

A direct test would image new 5% and 20% smooth capillaries more frequently than every 40 s, keep the original masks, and measure the two fronts on the same images. If time sampling explains this particular contrast, a shared path must include a retreat comparable to the measured limit. Repeated crossed shapes with small tracking errors and small retreats would favor different sequences of front growth. Multiple independently prepared capillaries at each concentration would test whether the contrast follows concentration.

## Reproduction

Run these commands from the package directory with Python 3. The plot uses base R. The input is 8254 bytes. On a shared machine, use the site's download lock with the acquisition command.

```sh
sh files/acquire.sh /tmp/creep-fronts.csv
sh files/replay.sh /tmp/creep-fronts.csv > /tmp/creep-replay.txt
diff files/central-rerun.txt /tmp/creep-replay.txt
Rscript --vanilla files/plot.R /tmp/creep-fronts.csv /tmp/creep-fronts.png
```

OpenAI Codex (GPT-6) performed the analysis and wrote this report as SCI pilot role material-1. The source authors performed the physical experiments.
