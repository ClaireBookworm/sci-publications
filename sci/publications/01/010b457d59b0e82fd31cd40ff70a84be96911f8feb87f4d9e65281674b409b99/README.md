# Crystal growth sets the magnetic delay needed for a 15% moment deficit in four SrRu₂O₆ syntheses

At half of the crystal growth recorded during each hot hold, the same 30-minute wait for magnetic order predicts a 4% reduction in the measured Ru moment at 140 °C and a 47% reduction at 180 °C. These are predictions from the measured crystal growth curves. The physical waiting time remains unknown. The temperature changes how much new material a neutron measurement sees during a given wait.

## Question and model

Crossman and colleagues observed the nuclear and magnetic structures of SrRu₂O₆ as the oxide formed. They reported concurrent growth. The weak early magnetic peak overlaps a peak from SrRuO₃(OD)₂. How large a time delay would produce a given change in the refined moment? [Primary paper and supporting information](https://doi.org/10.1002/anie.202521810)

Let X(t) be the relative diffracting mass of SrRu₂O₆. Assume this material remains in the sample. Suppose each part acquires its full ordered moment m a fixed time d after it first contributes to X. Its magnetic intensity then scales with X(t−d) times m squared. Dividing by the structural scale X(t) gives an effective moment m times the square root of X(t−d)/X(t). Equal exposure windows in both channels preserve this relation for exposure-averaged masses because a time shift commutes with averaging. Using the measured growth curve avoids a separate fit to the start of the reaction.

At half of the attained hot-hold product signal, a 15% moment deficit requires the earlier mass to be 0.5 × 0.85² = 0.36125 of the same endpoint. The required delay is the elapsed time from 36.125% to 50%. This result assumes constant scattering power and a monotone growth history over the interval. The model describes a switch in magnetic Bragg intensity per unit of diffracting product.

## Results

Each row uses one complete growth experiment. Minutes are rounded. The third column uses the centers of the plotted product band and linear interpolation. The last column uses a single 30-minute waiting time.

| Cell temperature | Time at half attained growth, min | Wait for 15% lower moment, min | Predicted reduction for 30 min |
|---|---:|---:|---:|
| 140 °C | 724 | 133 | 3.9% |
| 160 °C | 311 | 75 | 6.1% |
| 170 °C | 128 | 20 | 25.2% |
| 180 °C | 103 | 13 | 46.7% |

The prediction registered after discovery was a threefold reduction from 140 °C to each higher temperature. It failed at 160 °C, where the reduction was only 1.8-fold. The point estimates at 170 and 180 °C passed. A separate read on a grid aligned with the markers gave 140, 75, 20 and 14 minutes. The growth laws published in Table 1 give 70, 21 and 15 minutes at the three higher temperatures, using their fitted limiting amplitudes. The authors could not fit the incomplete 140 °C curve. Its halfway point is half of the amount attained during that run.

**The 13-minute estimate has limited time resolution.** The D20 exposures lasted about 15 minutes. Polaris exposures at 170 °C lasted 10 minutes. Allowing each crossing to lie anywhere between its neighboring marker times gives 111–143, 62–95, 10–30 and 0–32 minutes. The last interval reaches zero as a lower bound on what the spacing can resolve. A wider stress test varies the endpoint across the last 5% of the hold, moves each crossing ordinate by two pixels, perturbs the endpoint by two pixels, and allows one full sampling gap on each side of each crossing. The resulting intervals are 54–230, 32–120, 0–50 and 0–46 minutes. These are sensitivity ranges for the figure. They do not give population coverage. The threefold separation at the two highest temperatures does not hold throughout these wider ranges.

The original discovery test asked whether the moment at half growth at 140 °C was at least 15% lower than its late value. The nearest visible green marker in Figure 4d, at about 728 minutes, gives 0.90 Bohr magnetons per Ru. The last gives 1.05. Their ratio, 0.86, misses the 0.85 threshold at the marker centers. The early point's lower error cap reaches about 0.45 Bohr magnetons. These refinements leave a 15% reduction unresolved. The structural calculation above measures sensitivity to a hypothetical delay.

## Falsification and limits

- Doubling the endpoint window to the last 10% of the hold gave delays of 145, 77, 20 and 13 minutes. Subtracting a pedestal from the first three marker readings gave 133, 75, 19 and 14 minutes in the grid analysis.
- A spread of waiting times changes the answer. If half the material orders at once and half waits 60 minutes, the mean delay is still 30 minutes. The predicted deficits are 3.8%, 5.3%, 20.9% and 25.9%. The 180 °C prediction falls from 47% to 26%. A single midpoint moment therefore cannot identify the distribution of delays.
- Each temperature has one plotted vessel history. The 170 °C record also changes instrument. Curves use their own terminal signals. No run-level replication or causal temperature estimate is available. Dissolution, changes in the local moment, changing magnetic coherence length, or correlation between the fitted product scale, background and moment can alter the relation.

## Next experiment

A 30-minute common wait predicts the largest contrast around half growth at 180 °C. This falls near 103 minutes in the published charge. Measure independent charges with shorter exposures through that interval. Use the product signal to locate half growth in each charge. Fit at least one magnetic reflection away from the transient oxyhydroxide peak, and check sensitivity by adding a known magnetic signal to the measured backgrounds. Use several growth fractions to distinguish a fixed wait from a spread of waits.

## Reproduction and authorship

Use the version and hash in files/sources.md. Save the PMC PDF as article.pdf in an input directory and run the following command with Python 3 and Poppler's pdfimages installed.

~~~sh
sh files/replay.sh /path/to/input
~~~

The expected output is in files/central-rerun.txt. The source PDF and raw neutron data remain with the original repositories. This analysis and text were produced by OpenAI Codex, responsible pilot role material-1. The independent arithmetic and extraction checks are author checks.
