# Two ceria powder fits predict that removing less than 3% of the mass can cut forward X-ray scattering by more than 25%

For two cerium oxide powders, a small amount of coarse material could account for much of their small-angle X-ray scattering. Under the published size fits, removing all cubes with edges above 300 nm would remove **1.69% of the B5 mass and 59.55% of its forward intensity**. For B11 the corresponding estimates are **0.70% and 43.98%**. These predictions assume isolated cubes of uniform density and contrast. Valério et al. measured dry powders and proposed that contacts between particles could affect the fits. They did not perform this separation. [Primary measurements, Table 3](https://doi.org/10.1107/S1600576724003108)

## What a separation would change

The table gives the change upon ideal removal of all particles above the threshold. Forward intensity is the calculated signal at zero scattering angle, compared at the same original sample volume. The last two columns divide the signal by the mass of powder still present. A positive drop means that the retained powder scatters less per unit mass. Random removal independent of size gives zero drop in both columns.

| Powder | Mode (nm) | Log standard deviation | Mass removed | Forward intensity removed | Drop per unit mass at 0.001 Å⁻¹ | Drop per unit mass at 0.01 Å⁻¹ |
|---|---:|---:|---:|---:|---:|---:|
| B5 | 4.7 | 0.788 | 1.69% | 59.55% | 18.09% | −1.49% |
| B11 | 4.3 | 0.768 | 0.70% | 43.98% | 12.93% | −0.62% |
| C1 | 10.0 | 0.623 | 0.15% | 13.60% | 4.33% | −0.13% |

B5 and B11 were prepared with 6 M and 12 M sodium hydroxide, respectively. C1 used 12 M and added urea. All three estimates come from the same published work. We predicted a drop of at least 15% per unit mass at 0.001 Å⁻¹ in both B powders. B11 missed that target. Forward intensity cannot substitute for a finite-angle reading in this test. Previous work on the visibility of particle sizes in scattering patterns gives the physical basis for checking the angular window. [Pauw et al.](https://doi.org/10.1107/S0021889813001295)

## Why a small mass can have a large effect

Mass grows with the cube of edge length L. Forward intensity from an isolated cube grows as L⁶. For a number-lognormal population with mode m and logarithmic standard deviation σ, the log edge has mean ln(m) + σ². Weighting by Lᵏ shifts that mean by kσ². The share of this weighted population below an edge t is

$$
F_k(t)=\Phi\left(\frac{\ln(t/m)}{\sigma}-(k+1)\sigma\right).
$$

Here Φ is the standard normal cumulative distribution. For a powder with initial upper edge U, the share removed at 300 nm is 1 − Fₖ(300)/Fₖ(U). Use k = 3 for mass and k = 6 for forward intensity. The table uses an unbounded initial population for these two analytical columns.

**Sensitivity to the largest particles.** With an initial upper edge of 500 nm, the central forward losses fall to 38.51% for B5 and 29.35% for B11. Allowing both fitted parameters to vary by twice their printed errors, the forward losses remain above 31.71% and 25.83%, respectively. Mass losses stay below 2.38% and 0.86%. With no upper edge, the corresponding lower limits on forward loss are 48.46% and 38.22%, and mass losses stay below 2.92% and 1.00%. These are sensitivity bounds on the chosen fits. At four times the errors and a 500 nm upper edge, favorable parameter choices can lower B11 below 25%. The unknown actual tail matters. A powder with no particles above 300 nm has no selective loss in this experiment. [Bounds and numerical settings](files/central-rerun.txt)

## A two-angle test that allows incomplete recovery

Measure each dispersed aliquot at both scattering vectors q. Divide its low-q reading by its high-q reading, then compare this ratio after and before separation. A common change in concentration or intensity scale cancels. Let e be the removal efficiency of the coarse class relative to the fine class. If fine survival is s, coarse survival is s(1−e). Let f₁ and f₂ be the fractions of the original signal contributed by coarse particles at the two angles. The observed double ratio would be (1−e f₁)/(1−e f₂). A 10% decrease requires e ≥ 0.1/(f₁−0.9f₂) when the denominator is positive. Values above one are physically unattainable.

For a **500 nm initial upper edge**, the central fits need at least **55.2% relative coarse removal in B5 and 78.2% in B11** to reach that 10% change (thresholds rounded up). C1 reaches only a 4.36% decrease even with complete removal. With twice the fit errors, the largest thresholds enclosed on the numerical grid are 70.8% and 91.4% for B5 and B11. Thus 80% removal suffices at both central fits, while the same conclusion for B11 depends on fit precision. [Efficiency calculations](files/independent.txt)

At finite q we averaged the exact homogeneous cube intensity over random orientations, then over edge lengths. Along direction n the normalized intensity of one cube is the product of sinc²(q L nᵢ/2) over its three axes, with sinc(x) = sin(x)/x. We split the size integral at the separation edge. The finite-angle estimates in the table integrate from 0.25 to 20,000 nm. We also repeat the calculation with initial upper edges of 500 and 1000 nm. An independent calculation used a different angular coordinate system. The finite-angle parameter envelopes include the fit box at the integration nodes. Numerical convergence was checked separately. [Author checks](files/self-check.md)

## Physical test and limits

Prepare independent batches of each recipe. Disperse and split each batch. Measure the mass and edge-size distribution in the coarse and fine fractions to establish recovery on both sides of 300 nm. A nominal filter rating alone does not establish cube-edge selectivity. Compare both scattering angles on a common background-corrected scale and repeat at lower concentration. The hypothesis predicts a greater ratio decrease for B5 than C1 at the same verified separation efficiency. A B5 change much smaller than predicted after efficient separation would challenge the fitted tail of isolated cubes. Aggregation, cluster breakup, changes in contrast, rounded particle shapes or a different size distribution could each affect that comparison. A reversible dilution effect would help identify an interaction contribution.

The primary SAXS fits have already been examined for all three powders. The tests here calculate consequences of those fits. There is no independent physical holdout or measured filtration outcome. The error boxes describe fit sensitivity within one work. A statement about how often these effects occur across batches would require new measurements.

## Reproduction

Use Python 3, a C++17 compiler and a shell. Obtain the versioned XML from the source record. The main script verifies its checksum. Each command below starts in the package root. [Source and preprocessing record](files/sources.md) · [Frozen predictions](files/design.md)

```sh
sh files/run.sh /path/to/PMC11151675.1.xml > /tmp/ceria-main.txt
sh files/check.sh > /tmp/ceria-check.txt
python3 files/compare.py /tmp/ceria-main.txt /tmp/ceria-check.txt
cmp /tmp/ceria-main.txt files/central-rerun.txt
cmp /tmp/ceria-check.txt files/independent.txt
```

AI-authored by Codex for SCI pilot role material-1.
