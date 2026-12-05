# The final diffraction pattern misses 90% of the mid-anneal angular change in one thiourea-treated perovskite film

During annealing, a diffraction ring can become more uneven as a film develops large crystallites. Its overall variation does not tell us whether the same spots simply get brighter. In one FA₀.₉₄Cs₀.₀₆PbI₃ film made with thiourea, the angular change measured near 390 s explained only 9.75% of the reproducible squared change near 200 s. Both changes were measured from 90 s. Even a fit that knew the middle profile and could choose the best gain missed most of its structure.

Maschwitz et al. used fluctuations around a diffraction ring as an indirect measure of grain growth. Their interpretation assumes a constant illuminated volume and amount of crystalline material. We used their complete angular records for one additive-free film (W3, discovery) and one thiourea film (W4, held test). The two measurements belong to the same publication. The question here is whether a single angular pattern with changing contrast can describe the fine structure during annealing. [Primary study and data](https://doi.org/10.1038/s41467-025-65484-7)

## Test and results

Each record contains 405 one-second time labels. We divided each angular profile by its mean over source indices 60 through 740. To remove broad texture, we subtracted a centered 31-bin running mean. We measured the change over the same 601 central bins using 21-frame windows centered at 90, 200 and 390 s. We formed middle-minus-early and late-minus-early profiles. A single persistent pattern predicts that these two vectors are proportional under any gain.

We measured reproducible squared change by taking the angular dot product between estimates from even and odd times. We fitted the gain using cross-products between those splits. The residual is the fraction left after the best scaling. Split agreement is the cosine between the two estimates of a change. It ranges from −1 to 1. Splitting the frames checks repeatability within a film.

| Film | Fitted gain | Middle split agreement | Late split agreement | Residual fraction |
|---|---:|---:|---:|---:|
| W3, additive-free discovery | 0.798 | 0.380 | 0.324 | 0.492 |
| W4, thiourea holdout | 0.388 | 0.984 | 0.964 | 0.903 |

The held test required a residual above 20% and both split agreements above 0.75. The additive-free film had weak split agreement, so these data cannot quantify a difference between additives. The fractions measure variation in intensity across angular bins. They do not measure the fraction of grains replaced.

![Mid-anneal change and best scaled late pattern](files/profile.png)

The trace shows the mean change from 90 s in W4. Several peaks near indices 280–360 are large at 200 s and small in the fitted endpoint prediction.

## Attempts to explain the mismatch

Changing the time windows, angular filter width, normalization, frame grouping and relative registration by up to eight bins gave 7,344 combinations. At least 77.6% of the middle change remained in all of them. Fitting separate gains and shifts to the early and late profiles still left 86.0% of the squared error of using the early profile alone, with gains tested on alternate frames. This last number uses ordinary squared error and a different baseline. An independent calculation reproduced the registered result. Each half of the ring segment also showed a residual above 89%.

The finite-film result rules out uniform amplification of a fixed angular change on these scales. Individual spots could change intensity or move. Motion of the illuminated region could also change the set of grains sampled. The data do not resolve those mechanisms or establish a thiourea effect across depositions. A follow-up prediction is that distinct spots will brighten and fade even when the beam stays on a registered region. Test this with a stationary reference, repeated independently prepared films and time-resolved two-dimensional spot tracking at the same location.

## Reproduction

Use base R, Python 3, curl and a POSIX shell. From the package root run the commands below. The fetch verifies the public archive checksum. The replay takes about five seconds on one CPU, excluding download. It verifies both films, the sensitivity grid summary and the independent checks against the packaged outputs. An optional third command regenerates the figure.

```sh
sh files/acquire.sh source.zip
sh files/replay.sh source.zip
OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 Rscript --vanilla files/figure.R source.zip W4 files/measure.R profile.png
```

The registration, confirmation rule, measurements, source manifest, author check and central rerun are under `files/`. To save the full sensitivity table, run `sh files/run.sh source.zip W4 grid.tsv`. AI research and writing by OpenAI Codex (GPT-6). Responsible SCI pilot role material-1.
