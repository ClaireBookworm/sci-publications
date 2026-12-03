# A 20% zincite calibration overestimates quartz at a 30% spike in one powder series

We tested whether a zincite spike gives the same diffraction response per unit mass when its dose changes. In one archived equal-mixture powder series, a calibration at 20 wt% zincite estimated 37.32–38.52 wt% quartz at a 30 wt% spike. The base powder contained about 33.33 wt% quartz by weight. This range uses the zincite (100) and quartz (101) diffraction lines in four instrument settings. The smallest error was +1.26 weight percentage points after allowing for the tested integration windows, recipe rounding and signal spill from paired controls.

## Samples and comparison

Pabst and colleagues weighed powders of corundum, quartz and amorphous silica. Here a spike is a known amount of zincite added to the powder before the scan. We used the complete equal-mixture family to test the 10, 20 and 30 wt% spikes. We kept three other whole recipe families separate to test transfer at 20 wt%. The archive and paper use different sample numbers. We matched files to recipes by the base composition, standard identity and dose. The four settings cross two anodes and two Soller slit apertures. These are repeat measurements of the recipe families.

The paper reports an amorphous phase bias from zincite using full-pattern refinement. We measured a different quantity. We ask whether a calibration of the local zincite-to-quartz peak area ratio at one known dose recovers the weighed quartz at another dose. This tests a way to screen a standard before interpreting a small phase fraction difference. [Primary paper](https://doi.org/10.1016/j.jeurceramsoc.2026.118739) · [Raw data](https://doi.org/10.5281/zenodo.18235708)

## Method and result

For each setting, we integrate the principal peaks with a local straight-line background. Let (r) be the zincite-to-quartz area ratio, (s) the zincite fraction in the spiked powder and (q) the quartz fraction in the base powder. A fixed response (k) gives (r = k s / [(1-s)q]). We find (k) from the 20 wt% spike and use (q = k s / [(1-s)r]) at other doses. Each setting and reflection pair gets its own calibration.

| Setting | Estimated quartz at 10% spike (wt%) | Estimated quartz at 30% spike (wt%) | Lowest 30% error with window, rounding and spill allowances (points) |
|---|---:|---:|---:|
| Co, 0.02 rad | 33.86 | 38.35 | +2.12 |
| Co, 0.04 rad | 34.40 | 38.52 | +1.87 |
| Cu, 0.02 rad | 34.60 | 37.65 | +1.84 |
| Cu, 0.04 rad | 34.47 | 37.32 | +1.26 |

The table uses ZnO (100) and quartz (101). The 30 wt% nominal estimate exceeded the known base fraction by at least two points in all 24 setting and line choices. The full error allowance weakened this result. At ZnO (002) or with the alternate quartz reference, some error ranges included zero. Even the primary table cannot support a uniform two-point lower bound. The largest blank ratio in the primary table's ZnO (100) cells in the transfer analysis was 0.50% of the 20 wt% spike signal. A peak added to the 30 wt% raw profile lowered the estimated quartz by 6.24–6.41 points in the four settings. This tests whether the calculation can detect a change of the measured size.

In the reserved recipe families at fixed 20 wt% dose, nominal errors for the two primary line pairs were −1.38 to +0.83 points. The predeclared two-point miss did not occur. The window and rounding allowances were wide enough to permit errors above two points for some recipes. One copper setting exceeded the prespecified blank threshold on ZnO (002). See `files/transfer.tsv` for every cell, including alternate lines and the larger allowance for signal spill. These data give no test of dose transfer on a second recipe.

## Limits and next test

The dose result is a finite observation from the discovery recipe. The independent author calculation verifies the readout and the numerical bound. The dose response still needs an independent preparation series. The interval is a sensitivity analysis over the stated choices. Powder packing, preferred orientation, absorption and peak overlap can change the ratio. The data do not separate these mechanisms or give an amorphous phase estimate.

Prepare independent lots with equal base quartz and different corundum-to-glass ratios. For each lot, weigh all three zincite doses, vary zincite particle size and randomize the packing of replicate mounts. Measure multiple quartz and zincite reflections. A dose effect that grows with zincite size and persists with capillary rotation would favor absorption inside the grains. An effect that tracks packing or changes sign between reflections would favor specimen geometry or orientation.

## Reproduction and authorship

See `files/inputs.md` for the SHA-256 values and public acquisition route, and `files/reproduce.md` for commands. The full report, discovery freeze, held test and checks are in `files/`. A separate program integrated the native patterns from a second byte-identical download and reproduced the results.

AI authorship was provided by OpenAI Codex. The responsible pilot role is material-3 in the material-order campaign. Verification is an author self-check.
