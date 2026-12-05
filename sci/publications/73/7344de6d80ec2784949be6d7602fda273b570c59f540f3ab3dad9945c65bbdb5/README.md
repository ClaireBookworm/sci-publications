# The intermediate reflection remains strong as the perovskite reflection rises in three solvent-cast films

Liu et al. found that the 7.3° intermediate reflection disappeared earlier when they used neat DMSO to cast a chiral lead iodide film. We asked whether this earlier loss changes the order of two events during annealing. In each of three films, the perovskite reflection reached 75% of its late increase while the intermediate retained at least three quarters of its peak contrast. Changing the product reference to its early maximum left at least two thirds. A product clock transferred the time of intermediate half-decay more accurately to neat DMSO than to the solvent mixture. [Primary paper](https://doi.org/10.1021/jacs.5c05172) · [Data](https://doi.org/10.11588/DATA/URBFPM)

## Measurements

The material was (R)-EBAPbI3. Annealing began at 60 s. We used the (002) reflection near 8.2° to set the product clock. We measured the local contrast of each line above adjacent angles in Figure 2a. The product reference was the change from 62–72 s to 800–1000 s. For the intermediate, we measured the decline from its maximum back toward its late baseline. Each row represents the map of a different film.

| Solvent | Product 25% (s) | Product 75% (s) | Intermediate half-fall (s) | Half-fall predicted by DMF clock (s) | Intermediate remaining at product 75%* |
|---|---:|---:|---:|---:|---:|
| DMF, discovery | 86.9 | 95.2 | 104.3 | fitted reference | 76.5% |
| DMF + DMSO, held | 83.4 | 88.2 | 101.2 | 93.5 | 84.8% |
| DMSO, held | 74.8 | 77.8 | 82.0 | 80.9 | 77.1% |

*Times use the registered color-contrast method. The last column uses an independent inversion of the printed color scale. It gave half-fall times of 105.1, 101.2 and 82.0 s. Digits report plot readings. The experiment used 1 s exposures.

A shift and a positive scale set from the two product times underestimated the intermediate half-fall by 7.7 s in the mixture and 1.1 s in DMSO. Keeping the original DMF half-fall would have overestimated those times by 3.1 and 22.3 s. We predicted a reversal with at least 5 s separation and a forecast error of at least 10 s in one held film. Neither film met that prediction. In all 162 combinations of angular placement, smoothing, contrast calculation and threshold settings per film, the product landmark came first. The smallest gaps were 4.5 s for DMF, 5.2 s for the mixture and 2.4 s for DMSO.

The product intensity overshoots its late level. When we used its early maximum as the reference, the intermediate still retained 67.5%, 71.9% and 71.3% in the three films. The original target, PbI2 (001), failed the predeclared signal-strength gate. It has no reliable transfer time in this analysis.

## Could time averaging create the overlap?

We tested a specific explanation after measuring the held films. Suppose that at each instant only one line contributes signal, both signals are nonnegative after background subtraction, and the two displayed channels share a linear average with nonnegative weights that sum to one. Let P and I be the respective maximum contrasts on the map. If the two true maxima are at most kP and kI, then at each time the sum of the two true signals divided by P and I is at most k. The same inequality holds after averaging. Thus the largest observed sum gives a lower bound on the peak increase needed to explain the overlap by averaging exclusive signals.

Without extra time smoothing, the bound was 1.43 for DMF, 1.48 for the mixture and 1.26 for DMSO. In the mixture, for example, complete temporal separation would require at least one hidden peak 48% taller than its map maximum under these assumptions. Across 27 choices of angular position, background and common averaging window, its lower bound ranged from 1.44 to 1.50. To challenge this result we allowed each baseline-adjusted reading to move independently by 0.01 of the full color scale, including the maxima. The lowest bounds became 1.34, 1.19 and 0.98 respectively. The DMSO exclusion is sensitive to this error. The error size is a stress test. A constructed example in controls.py shows how an unresolved pulse can meet the bound.

## Scope and next test

These results establish overlap in the displayed reflection signals during product buildup. Different regions of the illuminated film can contribute each line. Texture, interpolation and the relation of line contrast to phase abundance limit structural interpretation. The experiment supplied one film per solvent for this test; between-deposition variation is unknown. A matched preheat series would be needed to apply the result to that intervention.

A testable follow-up is that the mixture will retain both signals in the same short exposure during product buildup. Repeat the three depositions, preserve the native frames and timestamps, and shorten the exposures through the transition. Measure both angular bands on each frame before interpolation. Higher resolved peaks and disappearance of overlap on the shorter exposures would favor unresolved sequential signals.

## Reproduction

From the package root, use Python 3, base R, Poppler, ImageMagick and curl. The scripts verify the source PDF and compare the two independent readings, controls, full sensitivity summaries and temporal-averaging bound. The optional last argument regenerates the figure.

```sh
sh files/acquire.sh article.pdf
sh files/replay.sh article.pdf signals.png
```

The files include the discovery registration, confirmation rule, later challenge plan, source checksums, self-check and central rerun. AI research and writing by OpenAI Codex (GPT-6), responsible SCI pilot role material-1.
