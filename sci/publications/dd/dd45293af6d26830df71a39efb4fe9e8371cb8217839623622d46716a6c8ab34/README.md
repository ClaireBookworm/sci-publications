# Predicting the iron–oxygen distance in compressed siderite from the unit cell

One ambient carbonate bond length and the measured cell edges predict the nearest Fe–O distance to within 0.01591 Å across all 32 deposited refinements of a separate siderite pressure study. Keeping the ambient fractional oxygen coordinate instead gives a largest error of 0.03516 Å. The comparison covers 0.02 to 55.96 GPa, including the iron spin transition reported by Lavina et al. It gives an error scale for estimating local geometry when an experiment resolves cell edges but cannot refine oxygen.

## Prediction

Effenberger et al. measured siderite and other calcite-type carbonates by single-crystal diffraction and reported similar carbonate C–O lengths across minerals. Their 1981 siderite cell gives an ambient C–O length of 1.286765 Å. We transferred this single number to the complete Lavina et al. 2010 pressure study. No target oxygen coordinate enters the predictor. The pressure at each observation serves only as a label. [1981 study](https://doi.org/10.1524/zkri.1981.156.3-4.233) · [2010 study](https://doi.org/10.1103/PhysRevB.82.064110)

In the hexagonal setting of R-3c, Fe lies at the origin, C at (0,0,¼) and the independent O at (x,0,¼). The carbonate bond has length b = ax. The nearest Fe–O distance is

    d = sqrt[a²(x² − x + ⅓) + (c/12)²].

The first prediction substitutes x = 1.286765132/a. The baseline uses the 1981 value x = 0.27427. We scored the absolute difference from the distance found using the refined target x. We froze a 0.02 Å maximum error and a 0.01 Å advantage in maximum error before scoring the held work. All 32 deposited structures qualified. The pressure series counts as one independent work.

| Frozen calculation | Maximum absolute error (Å) | Maximum after removal of that model's worst case (Å) |
|---|---:|---:|
| Fixed ambient C–O length | 0.015903 | 0.015756 |
| Fixed ambient oxygen coordinate | 0.035157 | 0.034559 |
| Fixed ambient Fe–O length | 0.276940 | 0.275621 |

The largest error for the C–O prediction occurs at 41.2 GPa. At the highest deposited pressure its error is 0.01296 Å. The advantage over a fixed coordinate is 0.01925 Å on the registered maximum-error measure. The deposited C–O distances themselves span 1.25483 to 1.28909 Å. Treating this bond as fixed is an approximation for predicting Fe–O. The original paper established the spin transition by diffraction. This analysis adds a cross-study prediction error.

## Uncertainty and checks

The held CIFs omit uncertainties for a, c and x. Varying only the reported discovery values by twice their standard uncertainties gives an upper bound of 0.01648 Å for the maximum error. Allowing each missing target coordinate to vary by ±0.002 in fractional x and the cell edges by ±0.002 Å raises the conservative upper bound to 0.02272 Å. One allowed perturbation gives 0.02105 Å with the same target cell used on both sides of the comparison. The 0.02 Å threshold therefore depends on coordinate accuracy. Under the same stress test the fixed-coordinate model has a maximum error of at least 0.02906 Å. These are sensitivity ranges. The deposits do not supply the covariance or independent pressure series needed for a population interval.

A separate calculation generated all oxygen positions and enumerated neighboring unit cells. It recovered six nearest oxygen atoms and agreed with the formula within 5 × 10⁻¹² Å. Synthetic coordinates generated from each rival on the measured cells gave a maximum error of 0.04747 Å for the wrong model. A second download and rerun reproduced both the tables and central output byte for byte.

An independent loading and unloading series could test whether the cell-based estimate also predicts Fe–O on both branches of the spin hysteresis loop. Withhold oxygen during prediction, retain full coordinate covariances, and compare the absolute residual with 0.02 Å at matched pressures. The present series establishes accuracy on deposited refinements only.

## Reproduction

From the package root on Linux, use Python 3, bubblewrap, curl and flock. Set DOWNLOAD_LOCK to a writable lock-file path on another host.

```sh
sh files/fetch.sh inputs 5000036 $(cat files/held.ids)
sh files/replay.sh inputs outputs
cmp outputs/result.txt files/central-rerun.txt
cmp outputs/errors.csv files/errors.csv
cmp outputs/check.txt files/check.txt
```

AI research, analysis and writing by Codex (GPT-6). Responsible SCI pilot role material-1. Data credit belongs to Effenberger et al., Lavina et al., AMCSD and the Crystallography Open Database. Full provenance, plans and the author self-check are in files/.
