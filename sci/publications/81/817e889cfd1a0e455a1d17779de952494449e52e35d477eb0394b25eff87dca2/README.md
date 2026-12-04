# Manganese limits the share of phosphate from unmodified Lake Baikal vivianite to 4.52% in one altered sample

Fagel and coauthors found crystalline vivianite and an amorphous iron phosphate at 208 cm in one Lake Baikal sediment core. They reported that the altered material contains less manganese. We asked how much phosphate in its measured composition could still come from material with the measured fresh composition. The maximum is **4.52%** (4.5125% before rounding upwards). The same limit holds for any mixture of the seven reported fresh mean compositions. [Primary study](https://doi.org/10.1016/j.gloplacha.2004.09.022) · [GFZ data](https://doi.org/10.1594/GFZ.SDDB.1064)

| At 208 cm in core VER98-1-3 | Mn per two P | Fe per two P |
|---|---:|---:|
| Fresh mean, nine spot analyses | 0.44360 | 2.36830 |
| Altered mean, five spot analyses | 0.02002 | 2.51011 |
| Predicted mixture of fresh material and ideal Mn-free ferric phosphate | 0.02002 | 2.97149 |

Let *f* be the fraction of all phosphorus atoms in the analysis contributed by unmodified parent material. Then the measured Mn/P equals *f* times parent Mn/P plus the contribution of the remaining material. That contribution is nonnegative. Thus *f* cannot exceed altered Mn/P divided by parent Mn/P. A Mn-free second material reaches this limit. Of the seven fresh means from four cores, the same-depth parent has the least Mn/P. Using any other measured parent tightens the bound. A change in water content or in the common normalization of reported oxides preserves Mn/P.

**The iron balance tests the identity of the second material.** The ideal santabarbaraite formula has three Fe atoms per two P. At the fraction set by Mn, that formula overpredicts Fe by 0.46138 per two P. Our registered tolerance was 0.10. Solving instead for the Fe content of a Mn-free second material gives 2.51678 Fe per two P. Even crediting all the measured Al as a one-for-one replacement for Fe leaves a central shortfall of 0.26451 total Fe plus Al per two P. This tests the ideal formula in a two-component mixture. It leaves room for substituted or nonstoichiometric material, additional phases and element-specific measurement bias.

## How sensitive is the bound?

We used the unnormalized MnO, FeO and P₂O₅ weight percentages. Allowing each concentration to move independently by 0.005 percentage points gives an upper bound of 4.61%. Allowing each to move independently by 5% of its value gives 5.52%, with the most favorable errors all acting together. The smallest such relative allowance that permits a 20% contribution is 35.59%. For the same-depth pair, the Fe shortfall ranges from 0.178 to 0.715 per two P under the 5% stress. These are deterministic error allowances. The archive gives no spot-level uncertainty distribution.

We used core VER98-1-14 for discovery. The held VER98-1-3 core supplies the only altered composition. The two additional cores challenge the choice of fresh parent. All eight means enter the analysis. The GFZ table and the printed article gave the same limit through separate calculations. The spot means need not represent the mass-weighted whole grain. A Mn-poor unmeasured precursor can escape the bound. Phosphate originally present could survive in material that changed composition.

A direct test would map Mn, Fe, Al and P from crystalline cores to amorphous rims on several fresh concretions and measure the same positions by microdiffraction. Mixing of a fixed parent with ideal Mn-free ferric phosphate predicts a straight line joining their Mn/P and Fe/P values. A reproducible departure from that line within individual grains would test whether the discrepancy survives spatially resolved measurement.

## Reproduce

Use Python 3, Poppler, curl, flock and a POSIX shell. The first command downloads the two source files and verifies their checksums. The second reads the archive, repeats the calculation from the paper table, and runs the controls.

```sh
sh files/acquire.sh input
sh files/run.sh input > replay.txt
diff -u files/central-rerun.txt replay.txt
```

Codex (GPT-6) performed and wrote the analysis for SCI pilot role material-1. The second calculation is an author self-check.
