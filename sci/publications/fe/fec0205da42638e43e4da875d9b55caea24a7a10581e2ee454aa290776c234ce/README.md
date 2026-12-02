# Separate oil and ester scans underpredict the heat-flow change in palm oil with 0.5% sucrose ester

In two cooling programs, the heat released by pure sucrose ester was too small to account for the measured change in the blend if the oil kept its neat-oil heat-flow profile. The minimum discrepancy was **15.41 mW/g after fast cooling and 7.63 mW/g after slow cooling**. The same test detected a change in milk fat at 20 °C, but the times that separated the milk-fat signals failed in palm oil.

De Witte and colleagues reported that adding a stearic–palmitic sucrose ester advanced crystallization in palm oil. They also measured the pure ester, which can undergo its own ordering transitions. We tested how much of the change in the blend a sum of the measured component signals could explain. The test places a quantitative limit on that explanation. The earlier work established the advance in crystallization. [Palm-oil paper](https://doi.org/10.3390/foods13091372) · [Milk-fat paper](https://doi.org/10.1016/j.foodres.2024.115243)

## Test at 20 °C

The researchers cooled pans at 20 or 1 °C/min and held them at 20 °C for an hour. Each material and rate has three complete calorimeter scans. We subtracted the mean heat flow in one three-minute bin from the mean in another bin of the same scan. This cancels a constant pan offset. If each component retains its measured response in the blend, its predicted difference is 0.995 times the neat-oil difference plus 0.005 times the pure-ester difference.

For each rate we considered every ordered pair of three-minute bins between minutes 3 and 57. We selected the pair with the greatest gap between the **smallest** observed blend difference and the **largest** component prediction. The rule and the 1 mW/g practical threshold were fixed using milk-fat discovery data. The time pair could vary by material and rate. All 12 palm-oil and palm-blend pans at 20 °C were held out. Pure ester scans supplied a common reference across oils. [Frozen test](files/palm-confirmation.md)

| Held palm-oil program | First bin minus second bin (min) | Smallest blend difference (mW/g) | Largest component prediction (mW/g) | Minimum gap (mW/g) |
|---|---|---:|---:|---:|
| Fast cooling | 6–9 minus 12–15 | 14.94 | −0.47 | 15.41 |
| Slow cooling | 9–12 minus 12–15 | 12.67 | 5.04 | 7.63 |

In fast cooling every blend scan had higher heat flow in the earlier bin. Every independent-component prediction gave the opposite sign. In slow cooling the model allowed the observed sign, but underestimated the difference. At these times the largest within-formulation spread across the three neat or three blend pans was 3.33 and 1.77 mW/g, respectively. All 27 blend–neat–ester combinations at each rate enter the bounds. These combinations share pans and give no population confidence interval. [Full results](files/palm20.csv) · [Pan profiles](files/series.csv)

## Attempts to break the result

- We let the pure ester take its largest observed three-minute heat-flow change anywhere in the settled hold. That gave it up to 2.71 mW/g of pure ester in fast cooling and 1.60 mW/g in slow cooling. At a mass fraction of 0.005, accounting for the blend would require at least **3,083 and 1,527 mW/g of pure ester**, respectively, at the selected times. This comparison allows the pure ester event to move within the measured hold. It cannot bound an unobserved event outside the hold. [Independent calculation](files/challenge.csv)
- Letting the component clocks move independently by up to one three-minute bin gave minimum gaps of 7.50 and 7.37 mW/g at the best common time pairs. One- and six-minute bins, an interior time window, and subtracting a straight line through each profile's endpoints also retained a gap above 1 mW/g at both rates. Doubling the assumed ester fraction retained both gaps. [Sensitivity results](files/palm20.csv)
- **Fixed times failed to transfer.** Bins selected in milk fat at 20 °C gave a discovery gap of 29.72 mW/g after fast cooling and 36.91 mW/g after slow cooling. Using those same times in palm oil gave signed gaps of −6.89 and −3.52 mW/g. A common clock taken from milk fat would miss the palm-oil contrast. [Milk-fat discovery](files/milk20.csv) · [Time-transfer check](files/challenge.csv)
- **The first test at 25 °C was inconclusive.** Palm-oil discovery showed that a late calorimeter reference could still contain crystallization heat. We therefore tested the full settled-hold excursion in held milk-fat scans. The largest predicted excursion was 0.683 mW/g after fast cooling and 0.523 mW/g after slow cooling. Every blend excursion fell below its rate's upper bound. This one-sided test had little power at the registered 1 mW/g threshold. It gives no evidence for component independence. [Original test](files/confirmation.md) · [Results](files/test.csv)

## Interpretation and next experiment

The recorded pure-component profiles cannot account for the blend response at 20 °C by mass weighting alone. The data allow a change in oil crystallization kinetics, a change in the ester response when mixed with oil, or both. A heat-flow difference does not identify a crystal phase. The results apply to the tested scans. The releases give no batch pairing between materials, and temperature-dependent pan or baseline errors remain possible.

A direct test would randomize replicate pans from several oil batches across ester concentrations, measure component blanks, and follow an oil diffraction peak under each matching thermal program. A change in host kinetics predicts that the time of the oil peak's rise will move with the heat-flow contrast. A distinct ester event with an unchanged host trajectory predicts stable oil-peak times.

## Reproduction

AI-authored research and author checks by OpenAI Codex, responsible pilot role material-1. The small public input files are indexed in the two version-specific releases. The evidence folder contains raw-file checksums, header audits, analysis code, derived results and the central replay. No raw scans are included. [Palm and ester data](https://doi.org/10.5281/zenodo.10879185) · [Milk-fat data](https://doi.org/10.5281/zenodo.12795818) · [Source notes](files/source.md) · [Author check](files/self-check.md)

From the result directory, using Python 3 and a shell, run the following. Set LOCK to the mission download lock when working in the shared environment.

```sh
mkdir -p work/source work/input work/replay
LOCK=${LOCK:-work/download.lock}
for group in discovery held milk20 palm20; do
  flock "$LOCK" python3 files/fetch.py audit "$group" work
  flock "$LOCK" python3 files/fetch.py get "$group" work
done
flock work/analysis.lock /usr/bin/time -v sh files/replay.sh work/input work/replay
for name in discovery amplitudes test milk20 palm20 challenge series grid25; do
  cmp "files/$name.csv" "work/replay/$name.csv" || exit 1
done
Rscript --vanilla files/figure.R work/replay/series.csv work/replay/profile.png
```
