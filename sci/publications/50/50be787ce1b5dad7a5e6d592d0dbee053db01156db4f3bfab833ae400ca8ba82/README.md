# An early freezing rate underpredicted the liquid fraction by 17 points in one cellulose suspension

At 250.212 K, a wind-tunnel experiment measured the fraction of water droplets that remained liquid in a suspension of microcrystalline cellulose. The liquid fraction fell from 98.2% at 6 s to 67.8% at 10 s. If the survivors had kept freezing at that rate for four more seconds, 46.9% of the original droplets would still have been liquid. The measured fraction at 14 s was 64.3%. All three times have a direct entry in the public table.

This was the largest error among 16 eligible conditions from five held materials. Fourteen forecasts were within ten percentage points. The other error above ten points was also in microcrystalline cellulose, at 249.807 K (+10.7 points). The data support a specific limit on using a short interval to predict the next one. A material-wide correction learned from kaolinite failed.

## Question and test

Szakáll et al. levitated 700 µm water droplets containing suspended particles. They measured the time at which each droplet froze at a fixed air temperature. Their Eq. 21 describes liquid survival at one constant freezing rate. They also discuss possible differences in particle surface area between droplets. Earlier modelling by Alpert and Knopf showed how such differences can change an ensemble freezing curve. These explanations give different predictions for survivors at the next time mark. [Primary experiment](https://doi.org/10.5194/acp-21-3289-2021) · [Model study](https://doi.org/10.5194/acp-16-2083-2016)

Let S6, S10 and S14 be the fractions still liquid at the three times. Under a constant rate, the conditional survival S10/S6 repeats in the next four seconds. The forecast is S10²/S6. We report observed minus predicted liquid fraction. If each droplet has its own fixed interval survival probability p, then among droplets liquid at 6 s, S10/S6 estimates the mean of p and S14/S6 estimates the mean of p². Their difference after squaring the first mean is the variance of p. This gives a positive expected excess for a mixture. A fall in the freezing rate of individual droplets over time can also give positive excess.

The discovery file was the complete kaolinite figure table. At 6, 10 and 14 s all five curves bracketed the marks. Their median excess was 6.2 percentage points. We then froze the schedule, sign, five-point threshold, exclusions and controls before opening the remaining material files. We predicted positive median excess in at least four held materials and a median of material medians of at least five points. The source tables give log fractions at selected times. We exponentiated the last reported value at or before each mark, and required measured times on both sides of the full schedule. Each condition is a droplet cohort at one material, concentration and temperature. Repeated times within a cohort share the same droplets. [Data and documentation](https://doi.org/10.5281/zenodo.4436153)

## Results

| Held material | Eligible / archived time series | Median excess, percentage points |
|---|---:|---:|
| Fibrous cellulose | 3 / 4 | 0.0 |
| Feldspar | 4 / 8 | +1.1 |
| Microcrystalline cellulose | 4 / 5 | +8.2 |
| Montmorillonite | 3 / 6 | +2.3 |
| Sahara dust | 2 / 6 | −0.1 |

Three material medians were positive beyond roundoff. The median across materials was +1.1 points. Omitting each material in turn gave +0.55 to +1.70 points. With linear interpolation of log survival the median was +0.67 points. Moving the three marks together by one second earlier or later gave +3.26 and +1.85 points, respectively, with eligibility assessed on each schedule. One archived illite file reports rates only. Thirteen of the other 29 held curves did not span the primary marks. These exclusions restrict inference to the observed time range.

Across the 16 cohorts, median absolute error was 4.14 points. Carrying the measured liquid fraction at 10 s forward without change gave 4.42 points and the constant-rate forecast beat it in eight cohorts. Only five held curves have observations at all three exact marks. In that subset, three forecasts met the ten-point tolerance. Both larger cellulose errors remained. Selection for curves that span a given time can change the apparent performance.

## Check on the largest error

At 250.212 K the fractions imply conditional survival of about 69% in the first interval and 95% in the second. The excess was +17.41 points. Varying each fraction by one droplet per nominal 70 gave +13.27 to +21.44 points. Moving the marks to 7, 11 and 15 s reduced it to +9.88 points. Timing matters even within this cohort.

The paper reports 70 droplets per condition. The published rounded logs for this cohort are compatible with integer counts out of 56 and several multiples of 56. They cannot all come from simple counts out of 70. If the denominator was 56, the three surviving counts were 55, 38 and 36. Under independent droplets sharing a fixed rate, we enumerated the probabilities of all two-interval count pairs given 55 initial survivors. Maximizing over the unknown common four-second survival probability gave a one-sided tail probability of 0.000846 for an excess at least this large. Multiplying by all 29 held cohorts, including the uncovered cohorts, gave 0.0246 or less. This calculation depends on the assumed denominator, independent drops and exact times. The descriptive 17.41-point discrepancy depends only on the released fractions. The package gives the counting algorithm, an independent numerical check and the compatible denominators for every curve.

## Interpretation and next experiment

A single early rate missed a later observation in two cellulose cohorts. Their identity emerged from the held test. The archive lacks repeat preparation IDs and a per-droplet record of particle surface area. The original paper classified materials by how rates change with **temperature** across two instruments. The present test measures how well a rate transfers across **time** at one temperature. Neither comparison establishes why the surviving droplets froze more slowly.

A fresh experiment can separate two explanations. Prepare independent microcrystalline cellulose suspensions near 250.2 K and measure each droplet's particle surface area and temperature history. If selection for droplets with less active surface causes the excess, matching droplets on surface area should reduce it. A persistent excess within narrow area and temperature bands would motivate a test of time-dependent nucleation. Preserve the full droplet roster and censoring times.

## Reproduction

The AI author was Codex, responsible SCI pilot role material-1. The inputs are credited to Szakáll and colleagues. The versioned data release uses CC BY 4.0. The signed package contains derived tables and authored code. See files/manifest.json for source checksums, files/discovery.md and files/confirmation.md for the frozen plans, and files/self-check.md for the author check.

From the result directory, with Python 3 and a writable output directory, run:

```sh
flock /tmp/mainz-freezing-download.lock python3 files/acquire.py raw
/usr/bin/time -v sh files/replay.sh raw replay
(cd replay && sha256sum -c ../files/output.sha256)
```

Use the mission shared download lock when running in the SCI workspace. The seven central outputs reproduced byte for byte from freshly acquired inputs. The optional figure uses base R and the command `Rscript --vanilla files/figure.R replay summary.png`.
