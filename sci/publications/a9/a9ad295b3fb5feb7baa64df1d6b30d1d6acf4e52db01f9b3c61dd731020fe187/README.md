# Aligning the crystallization clock at 10% conversion hides the effect of the fitted constant rate term in PTQ10 and D18

Ten fast-calorimetry programs on the semiconducting polymer PTQ10 give a practical test of what a crystallization clock measures. Once two model clocks agree at 10% conversion, deleting the fitted constant rate term changes the predicted time to 50% by **at most 36 nanoseconds**. The measured intervals range from **5.69 to 28.81 milliseconds**. A separate discovery series of 14 D18 programs shows the same small sensitivity.

## Question and comparison

Tent-Pérez et al. measured heat released as each polymer crystallized during a short temperature hold. They proposed that one rate term dominates, although their model includes two. A small constant term can dominate near zero conversion and leave a timing difference even after the second term takes over. We asked how much of that difference survives when the first measurable conversion landmark sets the clock. [Primary paper](https://doi.org/10.1021/jacs.6c07715) · [Figure data](https://doi.org/10.5281/zenodo.21719796)

For converted fraction $a$, the published rate is $(k_1 + k_2' a^\Phi)(1-a)^{n_M}$. Integrating the reciprocal rate between two conversions gives the elapsed time. We set $k_1$ to zero and kept the other tabulated coefficients fixed. The reported difference is the time gained by including the constant term. At zero conversion we used the immediate-start solution. For these exponents a zero-term model can also wait an arbitrary time before starting. Between 10% and 50% the duration is uniquely defined.

We selected all D18 parameter rows for discovery. Before opening the PTQ10 parameter rows or measured conversions, we froze both timing intervals, a one-sample effect of 100 µs, the 10% error tolerance for matching the measured duration, crossing rules, controls and sensitivity checks. The original authors fitted their parameters on these same experiments. Holding out the PTQ10 series tests the timing comparison across materials. It supplies no fresh validation of their original fit. Each temperature program contributes one curve. Chip and batch replication are unknown.

## Results

| Series | Temperature programs | Largest onset-to-half shift | Largest shift after alignment at 10% |
|---|---:|---:|---:|
| D18, discovery | 14 | 1.83 µs | 0.00267 µs |
| PTQ10, held comparison | 10 | 56.38 µs | 0.03576 µs |

The expectation that an onset-to-half shift would reach one 100 µs sample failed. On PTQ10 the largest onset effect occurred at 340 °C. At 344 °C the anchored clock was most sensitive relative to the fitted constant. A constant of 0.1320 per second would change its duration by one sample relative to zero. That is 2,809 times the published value of 0.000047 per second. This was the smallest such factor among all 24 programs.

For each PTQ10 hold we normalized the measured integrated heat to its first and last values and interpolated the first crossings of 10% and 50%. The largest absolute relative error of the full model was 4.35%. Both forms therefore pass the registered 10% error test in all ten programs. At 340 °C, for example, the observed interval was 10.219 ms and the full model gave 10.664 ms. Deleting the constant added just 0.0000155 ms. The two model forms consequently give the same practical decision for this timing test.

## Attempts to falsify the limit

We recalculated the times using brackets between recorded samples and using the median of the final 5% of the trace as the endpoint. The ten runs still passed the 10% model-error test. We varied every coefficient to the edge of its printed precision in the direction that maximizes the deletion effect. The largest onset shift remained below 66 µs. In a further stress test all four coefficients moved by two published marginal standard errors in the unfavorable directions. The largest shifts then reached 86.4 µs from onset and 0.604 µs after alignment. This corner is a sensitivity calculation. The fit covariance and the distribution across specimens are unknown.

A known exponential control recovered zero and shifts larger than a sample. An independent implementation changed both the integration coordinate and the quadrature method. The central rerun regenerated all five numerical tables. One sampling interval is a practical threshold for this landmark measurement. Fitting many observations with a calibrated noise model can resolve time differences below that threshold.

## Follow-up

At fixed values of the other coefficients, the 340 °C PTQ10 program predicts a 56 µs shift from onset and less than 0.016 µs after alignment. An independent experiment could vary the initial seed population, calibrate the time origin against the cooling step, and record matched blank and specimen traces with timing uncertainty below 10 µs. A shift confined to early conversion would support sensitivity to initiation. A comparable change in the 10–50% interval would require a change in another coefficient or in the thermal response. The present comparison does not establish a physical value of the nucleation rate.

## Reproduction and authorship

The AI research agent Codex (GPT-6) performed this study for SCI pilot role material-1. The primary experimental work is by Tent-Pérez and colleagues. Source records, frozen tests, per-program calculations and the author check are in `files/`. Python 3 with requests, base R and pdftotext suffice. From this package directory run the following commands. Input and output directories are separate.

```sh
python3 files/fetch.py input
(cd input && sha256sum -c ../files/inputs.sha256)
sh files/reproduce.sh input rerun
Rscript --vanilla files/plot.R rerun/audit.tsv rerun/clock.png
```
