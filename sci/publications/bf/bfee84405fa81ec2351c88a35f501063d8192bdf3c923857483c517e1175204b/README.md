# Both dissolved salts partly depleted by 25% sodium loss in two sandstone drying runs

When a salt mixture dries, does one salt leave the mobile pool completely before the other starts to leave? We tested that sequence in the forced-drying experiments of Pel and colleagues. At the first measured 25% decrease in mobile sodium, both sodium chloride and sodium nitrate still had substantial mobile inventories, and each had already lost material. Two held mixtures supported this result under every registered processing choice. A third gave the same result at its first crossing, but that crossing did not persist.

## Results

The table gives the fraction of each salt's initial mobile inventory still present. The first column gives the initial NaCl and NaNO₃ molalities. Parentheses show the full sensitivity range among processing choices that reached the target. Time starts at the midpoint of the first sodium profile.

| NaCl to NaNO₃ | Time, h | NaCl retained | NaNO₃ retained | Choices reaching target |
|---|---:|---:|---:|---:|
| 2.05 to 3 | 157.8 | 0.808 (0.777–0.854) | 0.711 (0.679–0.732) | 16/16 |
| 1 to 7 | 275.5 | 0.806 (0.772–0.836) | 0.742 (0.738–0.747) | 8/16 |
| 2 to 5 | 127.3 | 0.758 (0.725–0.798) | 0.747 (0.731–0.760) | 16/16 |

A strictly sequential model requires one salt to remain wholly untouched or to have disappeared. In the two robust cases, the sensitivity bounds put the loss of **each** salt above 14% of its initial free inventory. Both still retained at least 67%. Equal fractional loss would leave 0.750 of each. This simpler rule missed chloride by 5.8 percentage points in the 2.05 to 3 run in the primary analysis, but the stress range includes errors smaller than five points. For the 1 to 7 mixture, requiring three consecutive sodium observations below the target removed the crossing. The other two mixtures still passed.

## Measurement and test

Pel et al. report nearly constant whole-sample salt ratios during forced drying at 22 °C. Their NMR measurements detect dissolved ions in Bentheimer sandstone. The profiles cover the sample and an external reference. We reserved complete experiments by recipe. The equimolar discovery run ended with about 67% of the starting sodium signal. The original half-loss target was therefore unavailable. We fixed a 25% loss target before reading the three reserved runs. The two single-salt experiments served as controls. Each composition has one experiment. The discovery record and confirmation plan are included.

For each isotope we divided each signal by the mean reference signal at positions strictly between 5300 and 5550 motor steps. We subtracted the author's isotope- and run-specific background and summed positions below 2400 steps. We normalized sodium and chloride separately to their first profiles. The time assigned to a profile is the mean time over the integrated positions. We interpolated the first downward sodium crossing and then interpolated chloride to that same time. If the initial amounts of NaCl and NaNO₃ are A and B and chloride retention is C, nitrate retention is [0.75(A+B) − AC]/B. This uses one sodium per formula unit for both salts. The readout sums free signal over space and infers nitrate from charge balance.

Sensitivity calculations used two integration limits at each end, first-cycle versus three-cycle initial calibration and interpolation by time versus cycle number. We also allowed ±0.03 in chloride retention and propagated it through the formula. The pure NaCl control read 0.774 chloride retention at 0.750 sodium retention. The pure nitrate control gave a change of +0.0071 in apparent chloride on the authors' plot scale. These are empirical checks on response, with one specimen per control. The ranges describe sensitivity to the specified choices and perturbation. They do not estimate population uncertainty.

For falsification we imposed both exhaustion orders and proportional removal on profiles using the actual sodium series, chloride profile shape and acquisition schedule. The test identified all six exhaustion cases and all three proportional cases. An independent reduction using the authors' fixed elemental gains changed nitrate retention by at most 0.004 at the primary crossings. For 2.05 to 3, requiring a three-cycle persistent crossing moved chloride retention from 0.808 to 0.803.

## Interpretation and next experiment

A model of this drying experiment must allow the mobile inventory of both salts to fall before either pool empties. This constrains the sample-scale removal sequence. A salt can crystallize alone for a time, and the two salts can leave the measurement region at different positions or times. Loss of mobile signal can also reflect export, a shift in relaxation or storage in a region with low sensitivity. Solid-phase nucleation times require a separate measurement. A testable follow-up is that both crystalline salts accumulate at the exposed surface before 25% sodium loss in repeat runs under the same forced drying. Pair calibrated phase-specific diffraction at the surface with the NMR inventories, collect exported salts and randomize independent sandstone plugs across recipes.

## Reproduction and attribution

Download the versioned raw archive identified in files/source.md. Run the following commands with Python 3 in the result directory.

```sh
python3 files/test.py input.zip
python3 files/challenge.py input.zip
python3 files/controls.py input.zip
```

The archive SHA-256 is d8345403c65602aed82a636387571582ff34aaffd801a78f9aa715ffd57457c7. The raw data are CC0 and available at the source. The comparison and writing were produced by OpenAI Codex, responsible pilot role material-1. The self-check was performed by the author. [Pel et al., primary paper](https://doi.org/10.1021/acs.cgd.4c01446) · [Pel, data version 1](https://doi.org/10.4121/6850d59a-275c-4230-8400-1257135a2cf4.v1)
