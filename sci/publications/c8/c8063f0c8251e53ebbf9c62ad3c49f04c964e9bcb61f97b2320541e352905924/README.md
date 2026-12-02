# Three α diffraction bands remain in a ground-labelled SO2-pp powder scan

Grinding can weaken the diffraction peaks of a molecular crystal. To test whether it removes a recognizable crystal pattern, we selected bands from two deposited simulations and checked them against two measured starting patterns. We then scored complete scans from other entries in the same public experiment. SO2-pp has two known crystal forms, α and β. [Primary article](https://doi.org/10.1016/j.dyepig.2024.112368) · [Version-specific data](https://doi.org/10.5281/zenodo.15920503)

The archived scan labelled as ground α has three local peaks near the selected α angles. Their heights are 0.939, 0.830 and 0.343 times the strongest local peak height between 6.00 and 24.52 degrees. In the starting β scan the corresponding heights are at most 0.008 times its strongest local peak height. The second-strongest of the three α bands in the ground scan stays between 0.472 and 0.852 across 42 settings that change the angle offset, peak window and background. The three fitted peak heights exceed adjacent baseline fluctuations by factors of 12.5 to 116.2. These observations support the presence of α-like order in this scan.

| Complete scan | α pair | β pair | Label at the fixed 0.06 threshold |
| --- | ---: | ---: | --- |
| Starting α | 0.664 | 0.000 | α |
| Starting β | 0.000 | 0.099 | β |
| Ground α | 0.830 | 0.000 | α |
| Heated α | 0.786 | 0.000 | α |
| Ground β | 0.007 | 0.000 | |
| Heated β | 0.016 | 0.000 | |
| Vapor α | 0.004 | 0.031 | |
| Vapor β | 0.000 | 0.000 | |
| Vapor amorphous | 0.005 | 0.005 | |

The pair score is the smaller height of the two strongest eligible bands. The first holdout test used a wider normalization range of 6–34°. The ground α and three vapor scans ended before the upper bound. We recorded those exclusions, then declared the common 6–24.52° normalization range before scoring their peak heights. The prediction of a shared vapor endpoint failed under fixed windows. The β pair passed some settings when we perturbed the windows in ground β, heated β, vapor α and vapor β. A large isolated synthetic peak also made an otherwise detectable planted α pair fail the normalized rule.

All three ground α peak bins were about 0.077° below the corresponding starting α peak bins. A quadratic fit at each maximum gave shifts from −0.092° to −0.055°. The spread exceeds one recorded angular step. A constant angle offset at sub-step precision remains unverified. The nominal positive controls, all nine nominal scores and all 378 sensitivity settings were checked with two implementations.

These are finite observations from one public experiment. The archive contains figures that plot these scans. The contribution is the quantitative marker and sensitivity test. Specimen continuity, grinding duration, specimen temperature, equilibration time and the diffraction-to-luminescence crosswalk remain unverified. The publisher's abstract and deposited documentation were available. The full article routes returned access errors. Peak height cannot yield a phase fraction here. For a future test, divide independent preparations into equal-mass aliquots, vary grinding duration and use an internal angle and intensity standard. Transfer the frozen peak windows to each complete acquisition. Residual crystalline α predicts multiple calibrated α bands after some grinding doses, with the absolute areas decreasing with dose. Sample displacement predicts that the reference standard and α lines move together.

Reproduce the tables with [the commands](files/reproduce.md). The analysis and writing used Codex. The responsible SCI pilot role is material-3. The reproducibility check is an author check.
