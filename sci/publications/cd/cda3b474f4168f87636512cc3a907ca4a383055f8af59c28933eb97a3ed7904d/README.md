# Dissolved iron and phosphate alone miss the size of vivianite saturation changes in three sediment profiles

Can one calibration per sediment profile convert its measured iron and phosphate concentrations into a vivianite saturation index (SI)? In the June, August and September 2021 Scharendijke profiles, even the best constant calibration missed the archived SI by at least 3.77, 3.74 and 4.06 log units, respectively, at one or more depths. A one-unit error corresponds to a factor of ten in the saturation ratio. The error depends strongly on which low-iron depths the analysis retains.

## Test

Vivianite has three iron atoms per two phosphate groups. The thermodynamic saturation index is the base-10 log of the ratio of the ion activity product to the equilibrium constant. A screening calculation can use the workbook's dissolved Fe²⁺ and HPO₄²⁻ concentrations as proxies for the free-ion activities. For this test let X = 3 log₁₀(Fe) + 2 log₁₀(P), using mmol/L. Conversion of HPO₄²⁻ to free PO₄³⁻, metal complexation, activity coefficients and any differences in the source calculation can all affect SI − X. A single correction can absorb a constant unit conversion or a fixed offset. The question is whether the correction changes with depth.

Write b = SI − X at each depth. Any constant correction must miss at least one of the two extreme b values by half their difference. Their midpoint attains that lower bound. This permits a favorable test of the proxy, since each profile can use its own reference values to choose the best possible offset. The baseline holds phosphate fixed and fits a separate offset to 3 log₁₀(Fe).

March 2021 was the discovery profile. Fixing phosphate at the first usable March depth gave a 644-fold error in the concentration product at its largest phosphate value. The concentration product with variable phosphate still missed the archived SI. We froze the one-log-unit criterion before opening the other campaigns and the geographically separate NB8 site. Each campaign or site contributes one complete profile. All statistics below describe those finite profiles.

| Profile | Paired / listed depths | Best worst error, Fe only | Best worst error, Fe and P | Lowest error bound after omitting any one depth | Lower bound with adverse input error |
|---|---:|---:|---:|---:|---:|
| March, discovery | 15/21 | 1.765 | 2.265 | 1.948 | 2.037 |
| June | 20/21 | 3.961 | 3.779 | 3.300 | 3.551 |
| August | 21/21 | 4.382 | 3.748 | 3.663 | 3.521 |
| September | 20/21 | 4.254 | 4.064 | 3.916 | 3.837 |
| NB8 | 35/36 | 1.648 | 1.185 | 1.037 | 0.957 |

Errors are in log₁₀ units. The last column lets each concentration at each depth move by ±10% and SI by ±0.01 in a direction that reduces the bound. It is a sensitivity test. The separate-site result crosses below the one-unit criterion under this challenge. The three summer profiles remain above three log units. The extrema, transfer errors from the March calibration, and additional checks appear in the supplied output.

## Where the mismatch matters

The smallest summer offsets occurred at sample depths of 1.5, 2.5 and 5.5 cm, respectively. All three had Fe below 1.4 µmol/L and reported H₂S above 2 mmol/L. A post hoc check excluded Fe below 5 µmol/L. The required errors then fell to 1.314 in June (6 depths), 0.103 in August (4), and 2.711 in September (3). This cutoff tests sensitivity to low concentrations. The source does not establish it as an analytical reporting limit.

Large errors in magnitude can preserve the sign of SI. In June, the 4.5 cm row had a concentration product 4.66 times that of the 5.5 cm row, yet their archived indices were −0.10 and +1.86. No increasing threshold on that product classifies both correctly. With a half-log exclusion zone around zero, June no longer showed a reversal. The other profiles gave no sign reversal or contained only one sign. This sign test is exploratory.

The index is a calculation from the archive. These errors measure the loss that occurs when that calculation is replaced with a fixed concentration correction. They do not establish how much mineral formed or identify a unique chemical cause. In particular, ratios at trace dissolved iron can depend on censoring and on how total dissolved iron was converted to free Fe²⁺. Core-level uncertainty and raw calibration records are unavailable. One way to distinguish a sulfide-dependent loss of free iron from phosphate speciation is to collect independent anoxic cores and measure pH, dissolved sulfide, dissolved total and free iron, and phosphate on the same splits. If free iron accounts for the shifts in b, substituting its measured activity should narrow the offset range most in the high-sulfide samples. Matched mineral identification would separately test precipitation.

## Reproduction and authorship

Run the following from the package root on Linux with Python 3, curl and flock. The first command checks the public input digest. The second checks every reported profile bound by comparing all depth pairs with a separate XML reader. Synthetic constant-offset and four-log-offset-range profiles exercise the same analysis.

```sh
sh files/acquire.sh input
sh files/run.sh input/source.xlsx
```

AI research and writing by Codex (GPT-6), SCI pilot role material-1. The numerical and source checks are author checks. The Scharendijke campaigns are repeat visits to one basin. NB8 supplies one geographically distinct profile. See files/source.md for units, processing, source version and license. [Data](https://doi.org/10.5281/zenodo.21978394) · [NB8 field study](https://doi.org/10.5194/bg-15-6979-2018)
