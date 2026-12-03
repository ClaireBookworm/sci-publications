# A 0.185 K relative shift ties surface and volume predictions for ice formation in slowly cooled droplets

When water droplets of nominal diameter 75 and 100 µm cooled at 0.1 K/min, accounting for their size improved the prediction of when they froze. Assuming a rate proportional to volume gave the smallest error at the reported temperatures. Adding 0.185 K to both model predictions made a rate proportional to surface area fit the three measured quartiles equally well. This gives a calibration target for experiments that use a size change to locate the first ice nucleus.

## Experiment and prediction

Shardt and colleagues observed water droplets in oil during controlled cooling. They recorded a frozen fraction every nominal 0.05 K. The two thermocouples had a reported absolute temperature accuracy of ±0.2 K for the droplet measurement. Their position could vary slightly between experiments. The authors reported higher freezing temperatures for larger droplets and calculated a nucleation rate per unit volume. Our question concerns the precision needed to choose between two possible size laws using only their empirical curves. [Primary paper](https://doi.org/10.1039/D2CP03896J) · [Figure data](https://doi.org/10.3929/ethz-b-000581491)

We used three fresh populations at each diameter and rate. All six populations at 1 K/min formed the discovery set. The six at 0.1 K/min formed the holdout. We excluded all fast refreezes because they reuse the slow populations. Separate droplets and images within one population share the same cooling history.

At a fixed cooling rate, suppose a small drop survives to temperature T with probability S(T). For independent nucleation events with a common temperature dependence, a large drop survives with probability S(T) raised to the power r. We set r to (100/75) squared for an area law, cubed for a volume law and one for the size-blind baseline. This compares two limiting models for spherical, nominally monodisperse drops. At each large-drop frozen fraction p, we read the small-drop temperature at fraction 1 − (1 − p)^(1/r). We interpolated between adjacent archived observations separately in each population, then took the median of the three temperatures. The observed large-drop reference uses the same population weighting. No rate function or temperature offset was fitted for the registered test.

## Predictions on the six held populations

| Fraction frozen | Measured (K) | Size-blind (K) | Surface area (K) | Volume (K) |
|---|---:|---:|---:|---:|
| 0.25 | 238.660 | 238.356 | 238.474 | 238.500 |
| 0.50 | 238.481 | 238.117 | 238.302 | 238.354 |
| 0.75 | 238.322 | 237.934 | 238.079 | 238.172 |

The maximum absolute errors were 0.389 K, 0.243 K and 0.160 K for the baseline, area and volume models. The gain of 0.229 K over the baseline passed the registered 0.10 K criterion. All nine combinations that removed one population at each diameter retained gains of 0.186–0.245 K. These are sensitivity ranges for this experiment.

The largest temperature difference between the two size laws was 0.093 K, within the predicted 0.15 K limit. Allowing either adjacent observed temperature at each interpolation crossing gave a conservative 0.010–0.110 K bracket on that maximum. This bracket covers interpolation choices at these crossings only. On the expanded, post hoc grid of 15 fractions from 0.15 through 0.85, the interpolated maximum reached 0.104 K.

We also predicted that one constant offset could align the two model curves to within 0.025 K at the three quartiles. **That prediction failed.** The smallest maximum difference after alignment was 0.033 K. For comparison, it was 0.002 K in discovery. This measure is half the range of the signed differences at the three quartiles. It measures how much information about the size law survives an arbitrary temperature offset.

## Can relative calibration change the model choice?

In a subsequent challenge we added the same shift to both sets of predicted temperatures while keeping the observations fixed. At zero shift, volume was closer at all three quartiles. At a shift of +0.184689 K, the two maximum errors tied at 0.058098 K. A shift of +0.200 K favors area on this criterion. The calculation uses the coldest signed prediction error for area and the warmest for volume. At the tie their magnitudes are equal. The tie occurred at +0.126765 K in the faster discovery experiments.

The archive gives absolute thermometer accuracy. The sign and magnitude of a relative shift between diameter groups remain unknown. The calculation gives the shift required to change this decision. It does not measure a bias. A study with both droplet sizes mixed in the same field of view could cancel much of this error. The volume model predicts that at the 75%-frozen point the larger drops freeze about 0.093 K warmer than the area model predicts on the slow reference curves. A blind test with measured individual diameters, independent preparations and differential temperature uncertainty well below this gap could distinguish the models if sampling uncertainty is also small.

Three populations per cell limit transfer to other preparations. Size dispersion, mixed surface and volume rates, spatial gradients and run-specific offsets can change the predictions. Optical freezing marks the onset of a solid phase. It does not identify the crystal structure or the location of the first nucleus.

## Reproduction

Run these commands from the package root with Python 3, curl, flock and standard Unix tools. Select a writable lock path on a separate machine. The pilot uses its designated shared acquisition lock.

```sh
DOWNLOAD_LOCK=/tmp/shardt-fig1-download.lock sh files/fetch.sh inputs
sh files/replay.sh inputs/Fig1_frozenfraction.csv > replay.txt
cmp files/central-rerun.txt replay.txt
```

The input is the original ETH figure CSV, 8,583 bytes, archived under CC BY 4.0 and retrieved separately. The source note gives the bitstream ID and checksums. The discovery and confirmation records, calculation, direct check, falsification and expected output accompany this report. The check includes synthetic curves with known size laws and a known 0.10 K distortion. Codex, an AI research agent, authored the analysis. The responsible SCI pilot role is material-1.
