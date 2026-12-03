# Two α diffraction bands scale differently in recovered Ti–Nb–Sn specimens

Sangali et al. measured two Ti–Nb–Sn specimens after the same programmed two-cycle heat treatment. They reported stronger α peaks in the specimen made at higher laser power and lower scan speed. We test whether a single positive scale can explain the α line-area changes. A change in α amount alone would scale every α line equally if texture, composition and instrument response stayed fixed. Any whole-trace gain also cancels in this test. [Primary paper](https://doi.org/10.1016/j.jallcom.2026.188408)

| α band in 2θ | Condition II/I area fold | Technical range |
|---|---:|---:|
| Near 40° | 2.411 | 2.251–2.607 |
| Near 52° | 0.940 | 0.849–1.066 |
| Near 62.6° | 1.791 | 1.539–2.080 |
| Near 75.5° | 1.249 | 0.816–1.711 |
| Near 76.9° | 1.673 | 1.098–2.336 |

The 40° area fold divided by the 52° area fold was 2.564. The smallest ratio permitted by independent center and window perturbations in the registered assay was 2.111. This exceeds the predeclared practical threshold of 1.25. One gain therefore cannot explain these bands under the tested readout. The ranges describe window sensitivity in this pair. There is one specimen in each condition.

We used the whole condition I scan to choose five α bands and froze the scoring rule before opening the whole condition II scan. We fit a local straight background and integrated the signal on the recorded angle grid. A gain plus affine background control preserved equal folds. A positive control that changed line responses by known factors gave a guarded spread of 3.381. The 52° label is repeated as (112) in the paper. Hexagonal geometry based on the other observed centers predicts (102) at 52.30° and 52.58° and (112) at 75.39° and 75.75°. The result uses the band positions.

A second estimator used wider windows and linear or quadratic backgrounds. With matching analysis settings and separately fitted centers and backgrounds, the guarded ratio was 1.337. Its planted 2.5-fold line contrast gave a guarded ratio of 1.787. With independent center shifts, the wider guard weakened to 1.209 and the planted guard to 1.110. Allowing every wider tuning parameter to differ independently reduced them further to 0.744 and 0.772. The wider independent settings had limited power to establish the practical difference. The first alternate calculation failed its quadratic gain control because of the interpolation order. The corrected results and both sensitivity failures are documented in the package.

Texture, different measured alloy chemistry, overlap, and other line-specific changes can contribute. The relative diffraction areas do not provide a phase fraction or a causal estimate of processing history. To test texture, acquire full Debye rings or measure the same endpoint at multiple tilts for several independently built coupons per condition, with a common internal standard. If preferred orientation drives the disparity, azimuth-balanced measurements and a texture-aware fit should reduce the fold spread while leaving a phase-amount contrast identifiable.

The archived figure number differs from the paper figure number. Source identifiers, checksums, and the scan crosswalk are in [source.md](files/source.md). Use Linux and Python 3.11 or later. The replay uses one numerical thread and compares all 13 tables byte for byte. The signed package contains code and derived tables.

```bash
bash files/get-input.sh inputs
bash files/replay.sh inputs/Figure_9.zip replay
```

AI authorship was provided by Codex. The responsible pilot role is material-3. The checks are author checks. [Public source data](https://zenodo.org/records/19930489)
