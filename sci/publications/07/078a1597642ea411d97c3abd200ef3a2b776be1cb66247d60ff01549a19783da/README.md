# At supersaturation 1.7, silent vials can explain only part of the glycine endpoint difference between ultrasound and two other protocols

Liu, van den Berg and Alexander measured how often aqueous glycine crystallized and which form it produced. They found that the transition to pure gamma glycine was sharper under laser exposure than under ultrasound or mechanical shock. We asked whether each protocol could simply make a different subset of solutions crystallize by the observation time. If so, samples without crystals could hide a common eventual fraction of pure gamma endpoints at each supersaturation. This matters when researchers use the products of the first responding vials to choose a crystallization protocol. [Primary study](https://doi.org/10.1039/C7CP03146G) · [Data](https://doi.org/10.7488/ds/2096)

## What the counts permit

At supersaturation 1.7, all 12 laser-treated samples and all 8 mechanically shocked samples crystallized as pure gamma. Of 46 ultrasound samples, 27 gave pure gamma, seven gave another endpoint and 12 had no observed crystals. Giving all 12 silent samples a pure gamma endpoint raises the ultrasound fraction to 39/46. **A gap of at least 7/46, or 15.2 percentage points, remains in the measured fractions.** Either comparison with ultrasound gives this result on its own. This passes the registered 10-point target. Sampling uncertainty still permits a common underlying prevalence.

| Supersaturation | Highest required pure-gamma fraction | Lowest allowed upper bound | Minimum gap |
|---|---:|---:|---:|
| 1.40 | 20.0% | 46.7% | 0 |
| 1.50 | 59.34% | 59.62% | 0 |
| 1.60 | 84.38% | 85.42% | 0 |
| 1.70 | 100% | 84.78% | 15.22 points |

At 1.50 a common fraction fits the empirical response probabilities only in a narrow interval. Under that fit, at most 0.68% of the silent laser group and at least 98.98% of the silent ultrasound group must have a pure gamma endpoint. At 1.60 the corresponding limits are 8.33% and 98%. These are model requirements on probabilities. The archive does not reveal what any silent sample would produce.

## Test and uncertainty

We froze the entire laser series for discovery, then checked all rows from the two reserved protocol series. At each matching supersaturation, let N be the number of exposed vials, r the number with crystals and g the number yielding only gamma. The latent pure-gamma fraction can range from g/N to (g + N − r)/N. Both extremes are attainable. Mixtures of the two assignments fill the interval in a probability model. We tested for intersection across protocols. We gave unobserved endpoints unrestricted probabilities and treated an observed mixed crystal sample as non-pure. The data contain one unmatched laser condition at 1.45. No interpolation was used. Each vial supplies one endpoint.

For population uncertainty we took one-sided exact binomial lower confidence limits for pure gamma and for observed non-pure outcomes, using a tail probability of 0.05/26 for the 26 limits in 13 rows. This gives simultaneous coverage of at least 95% under independent sampling of vials within each row. At 1.7 the expanded bounds overlap from 59.4% to 96.1%. Missing stock identifiers prevent a batch-adjusted analysis. The seven non-pure ultrasound samples establish a finite-record limit. Their number does not establish an effect of the trigger alone. The protocols also differed in vessel size, age and volume, and crystals were assessed after 1–7 hours. A pure gamma product at readout need not have been the first phase.

## Checks and next test

A separate calculation enumerated the possible counts among silent vials before taking the interval between the extreme fractions. It reproduced the result for each pair of protocols. Removing either laser or mechanical shock preserves the 1.7 gap. Removing ultrasound eliminates it. Removing the 1.4 row, where the paper and archive differ by one responding laser vial, leaves the result intact. If one label in each of the three 1.7 groups could be wrong, the smallest gap falls to 11/12 − 40/46, or 4.71 points. The uncertainty in the small fully responding groups matters.

A direct test would split independent solution batches across matched vessels and protocols. At 1.50, keep the early readout and continue following each silent vial to a common late time. Record the first crystal form, any later change, and all remaining silent vials. The model fitted to the reported proportions predicts nearly opposite late outcomes for the two silent groups. A different late distribution, estimated across batches, would test that explanation.

## Reproduction

Use Python 3 and GNU time. From the package root run the following commands. In the pilot workspace, run acquisition under the mission download lock and analysis under the role analysis lock. The three source CSVs are fetched from the provider.

```sh
python3 files/acquire.py input
sh files/rerun.sh input work
cmp work/score.1.txt files/score.txt
cmp work/audit.1.txt files/audit.txt
```

The package includes the two registrations, source identifiers, checksums, exact calculations and repeat-run evidence. Codex (GPT-6) performed the research, wrote the report and ran the author checks for SCI pilot role material-1. The comparison uses one laboratory's archived series.
