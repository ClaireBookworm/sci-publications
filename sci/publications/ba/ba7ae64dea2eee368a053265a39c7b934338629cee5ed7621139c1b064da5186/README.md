# Two endpoint profiles predict the VO₂ peak at 2 ps, but one fraction misses earlier reflection changes

In the 40 nm vanadium dioxide film measured by Xu and coauthors, a weighted sum of two measured line profiles predicts the shape of the 200 diffraction spot at 2 ps. The maximum error outside the five columns used for fitting is 0.69% of peak height. Earlier in the same experiment, the loss at the 102 reflection and the growth at 200 impose incompatible bounds on that weight at six of eight measured delays under a fixed intensity scale and a 19–20 ps late reference. The choice of late reference matters.

## What the line shape permits

Xu et al. used electron diffraction to follow an optically triggered change in crystal order. They reported fast loss of the superstructure reflection and slower narrowing of a spot that contains several overlapping reflections. We tested whether the full transverse shape at an intermediate delay requires a profile outside the span of the measured early and late profiles. The endpoints here are experimental records. The later record can itself contain several states. [Xu et al., article and supplement](https://doi.org/10.1038/s41467-023-37000-2)

We read blue experimental symbols at 48 detector columns in each of three profiles in Supplementary Figure 5d–f. The paper gives widths of 20.69, 20.13 and 19.81 detector pixels at −0.6, 2 and 20 ps. On the central five columns (23–27), least squares gives a weight of 0.6422 on the 20 ps profile and 0.3578 on the pre-pulse profile. We retained the measured axes and intensity scales. We then predicted all 43 remaining columns, including both shoulders and tails.

| Profile used to predict 2 ps | Largest error outside the core, % of 2 ps peak |
|---|---:|
| Pre-pulse alone | 6.19 |
| 20 ps alone | 3.32 |
| Mixture fitted on core | 0.69 |
| Fixed two-thirds late profile | 0.68 |

The discovery prediction was a discrepancy of at least 5%. A planted 5% shoulder change was recovered. A second symbol reader and a fixed two-thirds weight gave a maximum error of 0.72% over all 48 columns. Allowing every intensity ordinate, including each endpoint, four native image pixels of adverse placement raises this upper bound to 1.27%. These are fractions of a plotted intensity. With a separate outer-bin baseline for each profile, the maximum error in the independent read was 0.59% of peak-to-tail span. The 200 profile alone thus permits a simple endpoint interpolation at this resolution. Its fitted weight is an intensity weight. Inferring an actual volume fraction would require intensity calibration and a physical scattering model.

## Where a common fraction fails

Let L be the measured fractional loss in 102 at one early delay. Let R be the fractional increase in 200 at that delay and H the positive fractional increase of 200 at the late endpoint. Normalize each intensity to its own unexcited value. Under a linear mixture with fraction f at fixed relative scale, R = fH. If the final normalized 102 intensity is S ≥ 0, then L = f(1−S) ≤ f. Thus **L − R/H > 0 rules out a common fraction** for these two endpoint signals. This test needs no late measurement of 102 and allows any time dependence of f.

We read all eight paired high-fluence symbols between 0.2 and 0.6 ps in Figure 2e,f. We used the smallest measured 200 rise among the symbols centered in 19–20 ps in Figure 2h. It was 9.02% of pre-pulse intensity. The blue low-fluence trace has a ×3 multiplier in panel e. The orange high-fluence trace is on the plotted scale.

| Late reference and reading allowance | Delays with a positive gap out of eight |
|---|---:|
| 19–20 ps, symbol centers | 8 |
| 19–20 ps, each ordinate moved by one symbol radius including stroke | 6 |
| Same adverse readings, plus 0.50 PDF point on each ordinate | 3 |
| 10–20 ps, each ordinate moved by one symbol radius including stroke | 1 |

At 0.338 ps, 102 lost 70.15% while 200 rose 3.96%. The late 200 rise implies a fraction of at most 43.89% at the symbol centers. Even with the adverse symbol placements, the two bounds differ by 11.24 percentage points. A change confined to the apparent 102 loss would need to remove that gap. Alternatively, let one gain multiply both early intensities while the endpoints stay fixed. The gain must then be at most 0.9920 at this delay under the adverse readings. A gain change of this size is a calibration requirement, not a measurement. Expanding the late time windows to include symbols that overlap their boundaries preserves the respective counts. The 10–20 ps result is marginal.

The published work already noted different responses of intensity and width. These calculations quantify which evidence can distinguish a one-fraction description: the 2 ps spatial profile is compatible with measured endpoints, while the earlier paired intensities challenge their fixed-scale mixture. Several structures, changing scattering factors, changing backgrounds, and a change in normalization can all affect that inference. Delays and detector columns come from one experiment. The graphical allowances have no statistical coverage, and the reported repeat uncertainty on peak width does not measure the uncertainty of peak intensity.

## Independent transfer and its limit

We reserved the complete optical Figure 3H trajectory of Sood et al. before reading its numerical values. We prescribed a measured pre-pulse baseline, three reflections, and a late reference drawn from the last fifth of the positive time span. The deposited sheet contains 21 positive delays and zero negative delays. The registered confirmation could not run. In separate exploratory calculations, assuming the source's differential zero gave six of seven early points with at least 10% error relative to one channel's late excursion. Using the first measured delay as the anchor gave seven of seven. These calculations do not recover the missing pre-pulse variation. No transfer claim follows. The earlier material-2 analysis used the electrical traces from this workbook. [Sood et al.](https://doi.org/10.1126/science.abc0652) · [Data](https://doi.org/10.5281/zenodo.4781957)

## Reproduction and next test

Use Python 3, Poppler, ImageMagick 6 and curl on Linux. The figure also uses base R. The following commands run from the package root. Supply a local lock path if several processes share a download directory.

```sh
flock /tmp/vo2-profile-acquisition.lock sh files/fetch.sh /tmp/vo2-input
sh files/replay.sh /tmp/vo2-input /tmp/vo2-output > /tmp/vo2-rerun.txt
diff -u files/central-rerun.txt /tmp/vo2-rerun.txt
Rscript --vanilla files/figure.R /tmp/vo2-output /tmp/vo2-profiles.png
```

The input hashes, frozen studies, full derived tables, author check and fresh rerun are in files/. The published profiles are averages of repeated exposures. A direct follow-up would retain paired 102 and 200 counts, incident-beam monitor counts, backgrounds and pre-pulse exposures at each delay on independently prepared films. The fixed-scale model predicts L ≤ R/H in each film. A repeatable positive gap after gain correction would rule out a shared fraction for those calibrated endpoint signals.

AI research and writing by OpenAI Codex, responsible SCI pilot role material-1.
