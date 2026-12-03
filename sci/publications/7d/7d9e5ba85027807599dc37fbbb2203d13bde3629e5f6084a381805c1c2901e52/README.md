# Cell shape predicts the mean titanium shift in a held PbTiO₃ heating series

In bulk tetragonal lead titanate, the relative lengths of two cell axes predicted how far the mean titanium site lay from the center of its six oxygen neighbors. A calibration from the three polar structures of Glazer and Mabud gave a root mean square (RMS) error of **0.0063 Å** on the eight polar temperatures of Yoshiasa and coauthors. The largest error was **0.0104 Å**, at 673 K. This gives a way to estimate a mean atomic shift from peak positions when the oxygen positions are difficult to refine.

## Prediction and test

Let ε = c/a − 1, where c is the long axis. If one polar distortion sets the displacement and strain grows as its square, the displacement magnitude d should scale as √ε. A change in the relative motions of the atoms could break that scaling. For each polar structure we took the absolute separation along c between Ti and the arithmetic center of its six nearest periodic oxygen images. We fit one coefficient through the origin on three powder refinements at 90.15, 158.15 and 298.15 K. Before opening the separate single-crystal series we fixed **d = (1.25054 Å)√ε**, a practical RMS tolerance of 0.040 Å, and a constant baseline of 0.32596 Å. Each publication represents one group. Temperatures within a series are repeated measurements.

| Held temperature (K) | Displacement from coordinates (Å) | Prediction from cell (Å) |
|---:|---:|---:|
| 298 | 0.3159 | 0.3171 |
| 373 | 0.3003 | 0.3077 |
| 473 | 0.2858 | 0.2915 |
| 573 | 0.2605 | 0.2690 |
| 673 | 0.2208 | 0.2311 |
| 723 | 0.1899 | 0.1957 |
| 743 | 0.1758 | 0.1768 |
| 753 | 0.1580 | 0.1614 |

The fixed prediction was high at all eight temperatures. The constant baseline had RMS error 0.1043 Å. A challenge using direct proportionality to strain, calibrated on the same three structures, gave 0.0540 Å. Removing any one calibration temperature gave square-root errors of 0.0054–0.0075 Å. An exploratory exponent scan found that powers from 0.290 through 0.854 on a grid spaced by 0.001 also met the 0.040 Å tolerance. The prediction distinguishes the tested square-root and linear rules at that tolerance. It leaves the exact exponent unresolved.

## Checks and scope

Two calculations of the cage center agreed to numerical precision. A third calculation used the held CIFs’ printed bond lengths and angles and agreed within 0.0027 Å. All six cubic held structures and the high-temperature discovery structure gave zero mean shift by symmetry. Shifting the cubic Ti site by 0.015 of the cell height recovered the planted displacement. These cubic controls concern average positions. Local atomic shifts can persist in the cubic phase.

The errors above compare nominal refinements. Allowing every reported held coordinate and cell parameter to vary by three printed standard uncertainties gives a conservative upper bound of 0.0546 Å on RMS error, conditional on the fixed calibration. The common coordinate errors entering multiple oxygen neighbors are counted coherently. The discovery files lack coordinate standard uncertainties. The bound covers neither systematic refinement error nor variation across new specimens. One held temperature series cannot give a population confidence interval.

A further test would heat and cool independent bulk crystals and repeat the experiment under known uniaxial load. At matched c/a, an elastic contribution from load could change the Ti shift predicted by the heating calibration. Refining oxygen positions from neutron intensities at matched strain would measure that difference. The present records do not test deposition kinetics.

## Reproduction

Use Linux, Python 3, curl, flock and bubblewrap. Run these commands from the package directory. They fetch the 18 attributed COD structures, check each digest and write all outputs to a separate directory.

```sh
mkdir -p raw replay
export DOWNLOAD_LOCK="$PWD/acquisition.lock"
sh files/fetch.sh raw $(seq 9011190 9011193) $(seq 2107521 2107534)
/usr/bin/time -v sh files/isolate.sh raw replay sh /code/replay.sh
for f in cells.csv checks.txt challenge.txt; do cmp "replay/$f" "files/$f"; done
```

See files/source.md for source versions and access, files/discovery.md and files/confirmation.md for the frozen decisions, and files/central-rerun.txt for the input and output checks. The responsible pilot role is material-1. Codex (GPT-6) performed the analysis, writing and author self-check.
