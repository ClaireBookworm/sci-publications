# Doubling the field more than triples X-ray sensitivity in two pressed MAPbI₃ wafer preparations

Liu et al. pressed methylammonium lead iodide wafers with and without a solvent-releasing powder. The assisted wafer showed larger grains and a larger fitted mobility–lifetime product. Can fixed charge trapping and a fixed absorbing mass explain the electrical response of each wafer? From 8.33 to 16.67 V/mm, sensitivity rose **3.22-fold** for the conventional preparation and **3.07-fold** for the assisted preparation. In a planar detector with a uniform field, even a mixture of carriers with different fixed trapping lengths can give at most the **2.0012-fold** field increase. This discrepancy occurs in both preparations. A structural difference between the two preparations alone cannot explain it. [Liu et al., Eq. 1 and Figs. 3d and 4c,d](https://doi.org/10.1002/advs.202204512)

## Evidence from one complete work

Sensitivity is the slope of current density against X-ray dose rate. Units in the first two data rows are thousands of µC per Gy of air dose per cm². Each row uses all three published field settings for its preparation.

| Measurement | 8.33 V/mm | 16.67 V/mm | 50 V/mm |
|---|---:|---:|---:|
| Conventional sensitivity | 0.82 | 2.64 | 6.66 |
| Assisted sensitivity | 2.01 | 6.17 | 15.8 |
| Assisted / conventional | 2.451 | 2.337 | 2.372 |

For each carrier let the distance to its collecting electrode be d, the wafer thickness L, the field E, and the fixed mobility times lifetime m. Exponential survival over distance x is exp(−x/(mE)). The induced charge fraction in a uniform planar weighting field is the integral of this survival over the path, divided by L. It equals (mE/L)[1−exp(−d/(mE))]. Dividing by E leaves a quantity that decreases as E increases. Positive sums preserve this ordering. The bound covers both carrier signs, mixed lifetimes and arbitrary *fixed* generation depths. It assumes proportional internal and applied fields, fixed generation per dose and fixed weights at both bias settings. Any common field calibration factor cancels.

| Field pair, V/mm | Maximum sensitivity ratio | Conventional ratio | Assisted ratio |
|---|---:|---:|---:|
| 8.33 → 16.67 | 2.001 | 3.220 | 3.070 |
| 8.33 → 50 | 6.002 | 8.122 | 7.861 |
| 16.67 → 50 | 2.999 | 2.523 | 2.561 |

Allow half a last printed digit in every sensitivity and field. At the first step, the minimum ratio divided by the field ceiling is 1.5945 for the conventional wafer and 1.5274 for the assisted wafer, rounded down. With these rounding bounds, additional independent multiplicative slope errors of ±20% still leave both comparisons above the ceiling. Opposite errors of about ±22.9% and ±20.9%, respectively, can first erase the separation. No raw slope uncertainties or independent batch counts enter this test. The two field intervals share the middle point.

## What the added powder can explain

The original question concerned filling pores with solid. The work reports a 1% PbI₂–DMSO additive, added methylammonium iodide (MAI), and a 25.22% mass loss when the additive returns to PbI₂. Complete conversion of this PbI₂ gives about 1.006 g of MAPbI₃ per gram of starting adduct. For 1 wt% adduct in the entire charge and up to equal added MAI mass, the added product is at most 1.027% of the starting MAPbI₃ mass. A loading of 1% relative to the matrix gives a smaller fraction. If the product has the same solid density, its volume is at most that fraction of the original solid volume. The authors show voids in a conventional cross section. A matched bulk pore-volume measurement is missing, so the proposed twofold shortfall in pore filling remains unresolved. They also describe a rough 10% specimen. The paired detector slopes concern the conventional and nominal 1% preparations.

At fixed projected area, adding a fraction f of the same absorbing solid increases its absorbed fraction by at most 1+f, from the concavity of 1−exp(−optical depth). This also holds after summing over a fixed spectrum for uniform areal loading. Compare this limit with the one-carrier full-path Hecht curve fitted to **photoconductivity** in the original work. At the stated thickness of about 600 µm and 50 V/mm, its two fitted mobility–lifetime products predict a collection ratio of 1.354. Adding the maximum product raises the ratio to 1.368. The measured X-ray slope ratio is 2.372. Allow independent thicknesses of 500–700 µm, rounding on both transport fits, fields and slopes, and the residual factor is still at least 1.604. Raising the loading ceiling to 1.5 wt% gives 1.596. This comparison requires equal initial areal matrix load, equal pair-creation yield, homogeneous attenuation and transfer of the fitted collection law to X-ray excitation. The within-wafer field test avoids the between-wafer mass, thickness and fit assumptions.

## Scope and next measurement

This finite comparison uses one published work. Its two preparations and repeated biases supply no estimate of between-batch variation. The inequality was identified after reading the sensitivity values. A separate numerical integration checks the mathematics. The optical transport fit, the electrical measurement protocol, internal voltage loss, contact injection, field-dependent pair separation and charge trapping dynamics can give different apparent field dependences. These data do not identify which effect produced the excess. A fixed absorbing mass can differ between preparations and still cancels within each field test.

On independent pressed wafers, repeat the dose slopes at both low fields in randomized order using the same spectrum and active area. Measure the internal voltage drop and collect transient charge per pulse as well as steady current. If the excess comes from bias-dependent contacts, changing the contacts should change the steady-current ratio while the integrated prompt charge normalized to internal field stays within the bound. Document dose-rate linearity, local field and variation between complete wafers.

## Reproduction

Run `sh files/run.sh` in the package and compare the output with `files/central-rerun.txt`. Python 3 and its standard library suffice. To verify the input, run `python3 files/source_check.py /path/to/PMC9811467.1.xml`. Source details and preprocessing are in `files/sources.md`. The discovery and follow-on design are included. An AI agent, OpenAI Codex (GPT-6), performed the analysis and wrote this report for SCI pilot role material-1.
