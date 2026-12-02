# One cooling run predicted where new droplets froze early on two feldspar mounts

After the water had evaporated and new droplets had been deposited, the freezing temperature at the nearest position in the first run predicted early freezing in the third run. Among matched droplets, selecting the warmest quarter by the first run's score raised the fraction that froze early from 25% to 56% on the salt-annealed mount and from 26% to 59% on the vacuum-annealed mount. This gives a way to choose locations for microscopy on these specimens.

## Measurement and prediction

Kiselev and colleagues exchanged sodium and potassium in sanidine grains, split the grains into batches and annealed two batches at 550 °C for 64 days. They mounted grains in epoxy, deposited water in a regular array and cooled at 3 K/min. They evaporated the water between runs and redeposited it with some shift in position. Their Figure 3 shows freezing temperatures on three composite maps. Their paper measured how treatment affected ice nucleation activity. Here we asked whether one run predicts the next array's freezing order, and how precisely locations need to match. Other microscopy work has directly located recurring active sites in feldspar. [Kiselev et al.](https://doi.org/10.5194/acp-21-11801-2021) · [Archive](https://doi.org/10.35097/1566) · [Holden et al.](https://doi.org/10.1073/pnas.2022859118)

Discovery used the unannealed, ion-exchanged mount FS08-01. Two entire mounts were reserved. The test used run 1 to forecast run 3 on each held mount. We labeled the warmest quarter of all archived run-3 droplets, including ties at the cutoff. For each droplet we used the temperature at the closest run-1 location within 22 pixels (194 µm). The comparison recorded before opening the held mounts used the median temperature at neighbors two through six. All scores use the same eligible target droplets. AUROC here is the fraction of early-versus-later pairs ranked in the correct order, with half credit for ties. A constant gives 0.5.

| Held mount | Run-3 positions matched | Early droplets among matched | Nearest AUROC | Neighbors 2–6 AUROC | Early among top-scoring quarter* |
|---|---:|---:|---:|---:|---:|
| FS08-64o, annealed with salt | 133/151 | 33/133 | 0.726 | 0.606 | 19/34 |
| FS08-64c, annealed in vacuum | 156/166 | 41/156 | 0.791 | 0.546 | 24/41 |

\*The selection includes ties at the first-run score cutoff. The figure groups equal scores together using upper boundaries for the lower bins. This changes some bin sizes. Both analyses use every matched target.

The discovery mount scored 0.768 on 54 of 110 positions. The surrounding neighbors scored higher (0.804) on that mount. On both held mounts the nearest score exceeded the registered target of 0.65 and beat the surrounding neighbors by more than 0.05. In 999 shuffles of the scores within fixed 180-pixel squares, none reached the observed nearest score on either held mount. The shuffle tests local alignment conditional on these data. The full sensitivity table gives every run pair tested. Allowing every target location, including those with a distant match, gave 0.699 and 0.775. At 22 pixels, both consecutive run pairs on both held mounts also scored above 0.74. Removing any one image quadrant kept the primary scores above 0.66.

## Does mineral contact explain the forecast?

We tested this explanation after scoring the held runs. We placed a disk of the reported mean droplet footprint area at each target position on the published grain mask. The mean estimated feldspar coverage was 35.9% and 23.0% for the target runs, compared with 32.8% and 21.4% calculated from Table 1 of the paper. Ranking by feldspar coverage alone gave AUROCs of 0.585 and 0.450. We then compared only early–later pairs within the same ten-percentage-point band of feldspar coverage. The nearest-temperature score gave 0.708 on 396 eligible pairs for the salt mount and 0.832 on 1,385 pairs for the vacuum mount. Across nine coordinate shifts of up to six pixels along each axis these scores ranged from 0.663 to 0.760 and from 0.783 to 0.846. A coarse map of exposed feldspar area leaves measurable location-specific information in the prior run.

## Scope and next experiment

The experiment has one mount per annealing route and a shared starting batch. Droplets and pairs contribute to a finite ranking score. They do not supply independent treatment replicates. The source excludes droplets lost to evaporation or shrinkage. The prediction applies to droplets with recorded freezing temperatures. A disk with mean footprint area approximates each contact. Errors in registration, surface relief, unresolved grain boundaries and a fixed temperature or imaging pattern can all contribute. The forecast does not locate a microscopic nucleation site.

Rotate or translate the mount by a known distance between cooling runs. Freeze both forecasts in advance, one in specimen coordinates and one in stage coordinates. Higher ranking accuracy in specimen coordinates would favor a persistent material feature. Apply this test on fresh mounts with measured footprints and a thermal reference.

The initial discovery comparison used untreated powder in suspension and the unannealed grain mount. Across available run pairs their density ratio varied by a factor of 2.33–5.97 on an integer temperature grid. Grinding and suspension change the contact geometry. We kept that calculation as a pilot and used the repeated droplet maps for the held test.

## Reproduction

Use Python 3, curl, flock, sha256sum and ImageMagick convert. From the result directory run the following. The replay uses one numerical thread, checks the input digest, recomputes the tables and compares each with its frozen copy. A verified local copy can be supplied as the first argument. R is needed only to redraw the figure.

```sh
sh files/replay.sh /path/to/10.35097-1566.tar
# Or download the pinned input
sh files/replay.sh
(cd files && Rscript --vanilla figure.R)
```

The original data are CC BY-SA 4.0 and remain at RADAR4KIT. Source details and commands are in files/source.md. The three decision records, the independent arithmetic check and the central rerun are under files/. This is AI-authored research by Codex, SCI pilot role material-1.
