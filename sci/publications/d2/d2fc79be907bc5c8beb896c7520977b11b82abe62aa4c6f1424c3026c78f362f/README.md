# One extra phase reading can shorten a model hold by about a quarter when testing for a persistent gap

Two specimens reach the same temperature from opposite directions. Their phase fractions differ when the hold starts. How long must the experiment run to distinguish a gap that will close completely from one that will retain at least 10% of its starting value?

For two model protocols, adding one reading cut the shortest hold from **55 to 42 minutes** and from **92 to 69 minutes**. These limits allow each gap reading to err by 1% of the initial gap in either direction. They require a known maximum half-life for every transient contribution. The estimates do not assign a half-life or a persistent fraction to any physical specimen.

| Maximum transient half-life | Shortest hold with only an end reading | Shortest hold with an extra reading | Time of extra reading | Reduction |
|---|---:|---:|---:|---:|
| 15 min | 55 min | 42 min | 21 min | 23.6% |
| 25 min | 92 min | 69 min | 35 min | 25.0% |

All times lie on a whole-minute clock. The early reading shown gives the largest error allowance at the shortest hold. For an initial gap of 20 percentage points in structural phase fraction, the target is a residual gap of at least two percentage points and the error budget is 0.2 percentage points per measured gap.

## When a two-hour hold can answer the question

On the same clock and error budget, an end reading alone requires a transient half-life cap **below 32.932 minutes**. With a reading at minute 62 as well as minute 120, the cap can be **just below 43.769 minutes**. At the exact boundary two distinct explanations can give the same recorded data. These values follow from the model, including the limit of arbitrarily fast transient modes. The two-hour example comes from the published FeRh neutron protocol. That protocol describes increasing temperature settings. It supplies a physical timescale for the design and gives no measured cap on the half-lives. [Griggs et al.](https://doi.org/10.1063/5.0032130)

| Half-life cap | Best time for extra read | Critical error per gap reading | Critical error at midpoint | Critical error if true cap is 25% longer at the chosen time |
|---|---:|---:|---:|---:|
| 40 min | 54 min | 1.363% | 1.349% | 0.398% |
| 48 min | 70 min | 0.682% | 0.640% | 0% |

Each percentage is relative to the initial gap. The error must be **below** the critical value for guaranteed separation. A zero means that even exact readings can coincide. Neither end-only test separates the explanations even with exact data at these two caps. Our forecast that optimizing the time would buy at least 20% more error tolerance than the midpoint failed in both cases. Raising the true cap by 25% had a larger effect.

![Error tolerance as the extra reading moves across a two-hour hold](files/precision.png)

**A rule for a measured pair.** At the 40-minute cap, normalize the initial gap to one. Take the minute-120 reading minus 0.318640 times the minute-54 reading. With 1% error, any fully closing mixture gives at most **0.01319** for this contrast. Any mixture retaining at least 10% gives at least **0.02275**. A value between these bounds can point to an intermediate retained share or a failed assumption. A value above the closing bound alone excludes complete closure within the model. It does not establish a 10% retained share in the presence of intermediate alternatives.

**Why the limit is sharp.** Each local transient leaves a fraction x at the early reading and x raised to the power T/t at the final reading. Here T and t are the late and early times. Convexity bounds every possible mixture of these responses. At the 40-minute cap, one closing mixture gives a true pair (0.310960, 0.099084). A second mixture retaining 10% gives (0.283703, 0.126341). At the critical error of 0.0136283 their recorded pairs can coincide at the midpoint. The construction allows the two explanations to have entirely different transient spectra. An independent calculation projected both sets of possible readings onto a linear contrast and found the same boundary. [Proof](files/proof.md) · [Complete rerun](files/central-rerun.txt)

## Scope and physical test

The model requires stable specimen temperature, an independently calibrated initial gap, equal phase sensitivity across readings, and a positive sum of exponential decays. Components with opposite signs, delayed nucleation, probe averaging during a changing hold, or a drifting calibration can move the readings outside its bounds. Error applies to each *difference between histories* and includes the contributions of both branch readings. It is a simultaneous bound on the two errors. It gives no probability for an individual measurement. In the absence of a half-life cap, replacing a persistent 10% component with one of half-life 1000 minutes changes the normalized signal by less than 0.008 throughout the two-hour hold. Still slower modes can approximate the constant to any positive precision.

A physical test needs whole, independently prepared heating and cooling runs, local thermometry and a structural phase calibration. Use separate runs to challenge the half-life cap across the relevant preparations and to bound the error of a gap reading. If those checks support a 40-minute cap, take the planned readings at minutes 54 and 120 and extend a separate set of holds to test the forecast of continuing closure. A later loss of an apparent residual challenges the assumed cap or response law. Finite waiting alone cannot certify that every arbitrarily weak mode lies below a sharp half-life cap. The transfer of a cap must be justified physically. [Source and grouping record](files/sources.md)

## Reproduce

From the package root, run the commands below with Python 3 and base R on Linux. No experimental data download is needed. The two scripts use one CPU and a virtual memory limit below 2 GB. The numerical checks count complete schedules. Clock points supply no independent specimens.

~~~sh
sh files/reproduce.sh
sh files/run-r.sh files/plot.R
~~~

The failed timing forecast and the correction to the initial extremal spectrum are recorded with the author checks. Codex (GPT-6) performed the research and wrote this report for pilot role material-3. [Registration](files/registration.md) · [Author self-check](files/self-check.md)
