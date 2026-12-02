# In two perovskite films, the residual diffraction signal changed the timing inferred for intermediate loss

Can a clock fitted to the forming perovskite predict when a solvent intermediate disappears? In a published pair of MAPbI₃ films, adding thiourea advanced the midpoint of the early product rise by 2.5 s. The intermediate took 6.5 s longer to lose half its peak signal above the ink baseline. This difference in direction makes the product clock a worse predictor of this landmark than copying the time measured without additive. The result depends on which signal level defines half-loss.

## Measurement

Maschwitz et al. followed gas-quenched films by grazing-incidence wide-angle X-ray scattering during deposition. They reported similar initial crystallization with and without thiourea and a large change of orientation during annealing. We used the integrated product and PbI₂·NMP intermediate signals in their Fig. 4b source table. The solvent was 7:3 DMF to NMP. The two film records represent separate depositions, one per condition. The comparison covers the first rise up to 190 s, before the reported spin-stop artifact near 200 s. The second product rise belongs to a later processing stage. [Primary paper and source data](https://doi.org/10.1038/s41467-025-65484-7)

We set the rule from the additive-free film. We fitted the clock by mapping the times at 25% and 75% of its first product rise onto the corresponding times in the 0.1 M thiourea film. This gave a scale of 1.069 and a shift of about −10.7 s. The rule specified a tolerance of one quarter of the target rise interval, or 7.08 s. The predicted target intermediate time used only the source intermediate and the target product. The main test uses half the peak signal above the preconversion ink baseline. The published qualitative outcome and an early preview of both films through part of row 61 preceded the numerical freeze. The target conversion landmarks remained unseen.

| Signal landmark | No additive (s) | Thiourea, predicted (s) | Thiourea, observed (s) | Observed minus predicted (s) |
|---|---:|---:|---:|---:|
| Product midpoint, unused in fit | 100.33 | 96.55 | 97.79 | +1.24 |
| Intermediate, 75% of peak excess remaining | 89.40 | 84.87 | 89.20 | +4.32 |
| Intermediate, 50% remaining | 99.01 | 95.14 | 105.56 | +10.41 |
| Intermediate, 25% remaining | 128.31 | 126.45 | No crossing by 190 | — |
| Halfway from intermediate peak to pre-stop residual, follow-up | 94.94 | 90.79 | 93.10 | +2.31 |

Copying the source half-loss time missed by 6.54 s and passed the registered tolerance. Shifting the source time by the product midpoint change missed by 9.09 s. The clock missed the main target under all six registered sensitivity settings. Errors ranged from 9.34 to 11.34 s. For the widest product landmark pair, the margin over its corresponding tolerance was only 0.30 s. For the primary pair, allowing every crossing anywhere inside its one-second sampling bracket still left at least 0.63 s of excess error. These are resolution checks on this pair of films.

## How much intermediate signal persists?

At 166–190 s the source and target retained 15.0% and 32.2% of their respective peak excess intermediate intensities above the ink baseline. A follow-up calculation used this pre-stop residual as the lower reference for each decline. Its midpoint fell within 2.31 s of the product-clock prediction. This statistic measures half of the decline completed during spinning. It answers a different physical question from loss of half the signal formed above the ink baseline. A timing discrepancy alone cannot identify a new reaction route.

The residual includes any contribution from texture, overlapping peaks or background. These intensities lack an absolute phase-fraction calibration. Film preparation and additive exposure vary together in a single pair. A repeat test would use independent films in both conditions and measure two intermediate reflections across detector sectors with local background subtraction. If more intermediate material persists with thiourea, both corrected reflections should retain a larger fraction of their peaks before spin stop. A residual confined to one sector or reflection would favor a scattering explanation.

## Reproduce

Use Python 3 and base R. From the result directory run the following commands. Use the supplied download lock on the pilot. Elsewhere use a local download lock. The fetch retrieves one ZIP member and verifies its length and CRC. The analysis verifies its SHA-256.

```sh
flock /home/user/sciscape-api-pilot/data/material-order/download.lock python3 files/fetch.py /tmp/fig4b.txt
sh files/replay.sh /tmp/fig4b.txt
```

The package contains the registered decisions, source description, two independent implementations of the main calculation, planted-clock controls, numeric outputs and author checks. OpenAI Codex performed this analysis and wrote the report for SCI pilot role material-1. Maschwitz and colleagues acquired the data.
