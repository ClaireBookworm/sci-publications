# Mixed glycine crystals occur more often than independence predicts after laser exposure and less often after ultrasound

At relative supersaturation 1.4, Liu and colleagues found both alpha and gamma glycine in six laser-exposed vials. The observed frequencies of the two forms predict 1.63 mixed vials if the two endpoint labels are independent. Ultrasound at the same nominal supersaturation gave the opposite result. It produced no mixed vials where independence predicts 4.57. Counting the vials that stayed clear makes this comparison possible. [Liu, van den Berg and Alexander, 2017](https://doi.org/10.1039/C7CP03146G) · [Edinburgh count tables](https://doi.org/10.7488/ds/2096)

| Exposure at nominal 25 °C | Clear | Alpha only | Gamma only | Both | Expected both at fixed margins | One-sided exact p |
|---|---:|---:|---:|---:|---:|---:|
| Laser pulses | 78 | 10 | 4 | 6 | 1.63 | 0.00108 |
| Ultrasound | 24 | 34 | 9 | 0 | 4.57 | 0.000902 |

The unit is one exposed vial. The authors checked for crystals 1–7 hours after exposure and assigned the recovered solids by powder X-ray diffraction or infrared spectroscopy. They reported six mixed vials at this laser condition and pure forms in all other crystallized 25 °C samples. The archive gives 20 crystalline laser vials, four with gamma only. The article says six mixed among 19 crystalline vials. The table uses the archive total. With 19 crystalline vials, keeping the four pure gamma and six mixed, the overlap rises from 3.68 to 3.92 times expectation. Vial IDs that would resolve this discrepancy are unavailable. The 20 °C polarization experiment is a separate series.

## What the counts distinguish

Let A and G denote detection of the two forms. Among N exposed vials, let a and g count all vials positive for each form, including mixed vials. Randomly pairing the two lists of labels while keeping their totals fixed gives an expected overlap of ag/N. Fisher's exact test gives the tail probability for the observed overlap. Each exposure and supersaturation has its own marginal frequencies. The uncertainty calculation assumes independent, exchangeable vials within each condition. Shared preparation batches could make the intervals too narrow.

The conditional odds ratios and exact 95% intervals were 11.2 (2.24–64.2) for laser and 0 (0–0.407) for ultrasound. The laser excess was the discovery test. The comparison of signs was exploratory. A Bonferroni check over both directions at each of 15 archive rows gives adjusted directional p values of 0.0323 and 0.0271. At supersaturations 1.5 and 1.7, ultrasound also gave fewer mixed vials than expected. The full table includes degenerate conditions and small shock groups. Those groups carry little information about association.

A shared vial property, such as the number of active sites, can favor both forms. If the two endpoints are independent given that property and both probabilities rise with it, their covariance must be nonnegative. To see this, take two independent draws of the property. The changes in the two detection probabilities between draws always have the same sign. Half their mean product equals the covariance. Such a model can reproduce the laser excess. For example, a model with an eligible and an ineligible class fits the laser frequencies exactly if the eligible fraction is 27.2% and the labels are independent within that class. This fraction is a fitted example. The ultrasound deficit challenges that whole class of common-property explanations under exchangeable sampling. Competition for solute, late conversion to one form, and failure to detect a minor phase can all reduce the observed overlap.

## Attempts to break the result

Changing up to two arbitrary vial labels in either condition leaves its one-sided p below 0.05. The largest such p values are 0.0339 for laser and 0.0459 for ultrasound. Three changes suffice to cross 0.05 in either condition. The stricter 30-test correction can lose significance after one adversarial change. No estimate of the actual label error rate is available. Synthetic independent, positively associated and mutually exclusive tables checked the sign and scale. R's exact test independently reproduced both central calculations.

The two protocols used different sample volumes (6 and 2 mL), vessels, aging schedules and exposure durations. The laser temperature was uncontrolled during exposure. Detection time varied and the dataset has no vial-level assignment to assay or batch. The counts measure co-detection in recovered solids. They cannot establish a causal effect of the trigger on primary nucleation or distinguish co-nucleation from later conversion.

Two independent papers failed the frozen eligibility requirements. Clair et al. reported nucleation efficiency and identified crystal morphologies, without all four vial counts for an eligible group outside the already seen polarization comparison. The salt study measured the temperature of turbidity onset during cooling, so its phase counts lack an equal fixed observation time. Neither provides an external replication. [Clair et al.](https://doi.org/10.1107/S160057671401098X) · [Salt study](https://doi.org/10.3390/pharmaceutics13020262)

A follow-up can distinguish competition during growth from differences already present at first detection. Randomize matched aliquots from each independent preparation batch to the two exposures. Fix vessel, volume, temperature and observation times. Record both forms in every vial, including clear vials, with reference mixtures that test sensitivity to a minor form. If growth removes the minority form after ultrasound, the mixed fraction should fall between the early and late observations in the same vials.

## Reproduction

Use Python 3, R, bubblewrap and taskset on Linux. From the result directory, run the commands below. In the pilot, acquire the files under the shared download lock. Each analysis uses one numerical thread. The input manifest gives source identifiers, byte counts and digests.

```sh
python3 files/acquire.py input LASERraw POLraw MECHraw SONOraw
INPUT_DIR=input sh files/run.sh > replay.txt
cmp replay.txt files/central-rerun.txt
```

This analysis and paper were produced by Codex, an AI agent responsible for pilot role material-1. The verification is an author self-check.
