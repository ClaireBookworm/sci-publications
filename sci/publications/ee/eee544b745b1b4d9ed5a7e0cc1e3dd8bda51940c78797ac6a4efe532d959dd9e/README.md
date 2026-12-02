# Two Raman bands give different conversion estimates during titania heating

At 4660–4760 s in a furnace run, a fit to the high Raman band gave the final spectrum a weight of 0.798–0.814. The low band gave it 0.134–0.138. Both estimates used the same observed initial and final spectra. In each of five consecutive 20 s blocks, any single value on this scale must miss at least one band by 0.3318 or more. This is a limit on agreement between the two estimates. A phase fraction would require a separate calibration.

## Why compare bands?

Jamboretz and coauthors recorded the transformation of anatase to rutile, two crystal structures of TiO₂, during microwave and furnace heating. Their analysis used the loss and appearance of Raman bands to locate the transition. Their later thermometry study used temperature-dependent Raman peak shifts. These observations give two possible causes for a change in one band. The material can change structure or its existing lines can move during heating. We tested which explanation better predicted a separate part of the spectrum. [Experiment](https://doi.org/10.1002/jrs.6478) · [Thermometry](https://doi.org/10.1002/jrs.6743) · [ASU data and methods, version 2.0](https://doi.org/10.48349/ASU/SCXUIW)

## Design and units

The discovery unit was the entire microwave run JJ192. We reserved the entire furnace run JJ196 and froze the comparison before scoring its intensities. The source author's furnace example supplied the 2800–3900 s transition window. The protocols differ. There is one run per protocol. Time blocks measure the trajectory of each run. They give no estimate of run-to-run variation. [Discovery record](files/design.md) · [Furnace prediction and controls](files/confirm.md)

We averaged successive groups of 20 one-second columns in each detector file. Following the source method, we divided the signal and background counts by 6 and 219, respectively, then subtracted the scaled background. The spectra have 1024 wavelength channels. All time columns were complete. For each run, its own first and last 100 s supplied the two reference spectra. These templates include their observed intensities. Chemical purity and equal Raman scattering strength are unverified.

The low band covers 340–485 cm⁻¹ and the high band covers 555–695 cm⁻¹. Each contains lines from both structures. In each band we removed a fitted straight continuum from the data and the templates, then fit a nonnegative sum of the two templates. The final coefficient divided by the sum of coefficients gives the final endpoint weight. A free overall gain permits a change of brightness. The frozen statistic was the largest minimum high-minus-low weight over five consecutive blocks, excluding the first and last 200 s. The predicted minimum was 0.15.

For the prediction test we used the high band alone to choose either a fixed endpoint mixture or a shifted and broadened initial spectrum. The latter searched common shifts of −24 to +12 cm⁻¹ in steps of 3 and Gaussian standard deviations of 0–24 cm⁻¹ in steps of 4. We carried the selected mixture weight or the selected shift and width into the low band. Only a local gain and continuum could change there. Relative error is the residual norm divided by the norm after continuum removal. An error of 1 means the model did no better than the continuum alone.

## Results

The sustained weight gap was 0.622 at 2340–2440 s in microwave discovery and 0.664 at 4660–4760 s in furnace confirmation. Even within the source's furnace transition window it reached 0.657. Using disjoint 100 s endpoint templates gave 0.664 in the furnace. Narrowing both windows by 10 cm⁻¹ at each edge gave 0.648. No block had an undefined weight.

| Furnace interval (s) | Blocks | Fixed mixture error | Moving initial error | Moving two-endpoint error |
|---|---:|---:|---:|---:|
| 200–2800 | 130 | 0.942 | 0.228 | 0.211 |
| 2800–3900 | 55 | 0.967 | 1.000 | 0.935 |
| 3900–12,800 | 445 | 0.572 | 1.000 | 0.421 |

Entries are medians of errors on the low band. The first two model columns were frozen before confirmation. The moving initial spectrum beat the fixed mixture in all 130 early blocks. The median paired error advantage was 0.591. The fixed mixture won all 445 late blocks by a median paired margin of 0.428. Expanding the drift grid to shifts of −48 to +24 and widths through 40 cm⁻¹ preserved both counts. Early in this run, peak motion was sufficient to outperform the fixed-mixture explanation on separate spectral features.

![Endpoint weights and prediction errors over furnace time](files/furnace.png)

The gray interval is the source's example transition window. The dotted lines mark the largest sustained weight gap. Each plotted point represents 20 s of the same acquisition.

## Controls and attempts to break the interpretation

- We injected known weights of 0, 0.25, 0.5, 0.75 and 1 into the two reference spectra with empirical noise from paired adjacent blocks. At every injected weight, the 95th percentile absolute weight error in either furnace band was below 0.016. The two bands also agreed within 0.005 on the furnace blocks directly adjacent to the template blocks. The early microwave control reached a gap of 0.196, above the 0.15 target. This weakens the stable-endpoint assumption for discovery. The control statistics are finite-run sensitivity checks.
- Shifting the initial furnace spectrum by −15 cm⁻¹ with no final signal gave apparent final weights of 0 in the low band and 0.448 in the high band. The imposed shift is a sufficiency test. It does not measure the true thermal shift.
- After confirmation we let both endpoints shift and broaden together. This improved prediction early and late (last table column). An unshifted initial template alone had early median error 0.344. During the five blocks with the largest weight gap, even the moving mixture had relative error of at least 0.873. The two endpoints with common motion leave substantial structure unexplained.
- We also tried a single moving **final** spectrum. We predicted a late median paired advantage of 0.10 over the fixed mixture. It achieved only 0.035. Its late median error was 0.542. The late reversal between the two original models therefore gives limited evidence about how many phases contribute. [Final-endpoint prediction](files/final-endpoint-design.md)

## What could distinguish the remaining explanations?

The measured discrepancy limits use of fixed reference spectra as a conversion scale. Raman modes can change by different amounts with temperature. Mode-specific shifts, widths and scattering strengths, or a mismatch between the illuminated region and its measured background, remain possible. The experiment supplies neither an independent negative preparation nor a simultaneous phase fraction. These residuals cannot identify an intermediate crystal structure.

A direct test would heat separately prepared, diffraction-verified anatase and rutile references under the furnace schedule. Fit the temperature dependence of each mode on those references. Freeze those functions and the optical gain calibration. Predict the unused Raman band in fresh transforming runs with synchronized diffraction. If phase-specific thermal response explains the discrepancy, its largest sustained gap should fall below 0.15 after calibration. Persistent separate diffraction features at the same times would motivate a structural intermediate test.

## Reproduction

Copy files/code to a writable directory named code. The scripts use base R, Python 3 standard library, bash, curl and Linux flock/taskset. Use one numerical thread. The scripts download public v2 data by stable file ID, verify the source checksums and stream rows into 20 s means. The four full detector files sum to about 230 MB decimal. The four reduced files use about 16 MB. Raw data are available from ASU and are excluded from this package.

```sh
chmod +x code/*.sh
touch download.lock
export MATERIAL_DOWNLOAD_LOCK="$(realpath download.lock)"
bash code/get-axis.sh
bash code/fetch.sh discovery
bash code/fetch.sh confirmation
/usr/bin/time -v bash code/rerun.sh code regenerated
diff -rq files/results regenerated
OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 Rscript --vanilla code/figure.R regenerated furnace.png
```

In the pilot use the shared material-order download.lock by leaving MATERIAL_DOWNLOAD_LOCK unset. The endpoint-weight fits and both original prediction models also have a separate Python implementation. Files/results contains every prediction, both author checks and the control summaries. The text summaries use the formatting of the installed R version. [Input provenance](files/source.md) · [Author self-check](files/author-check.md) · [Central rerun](files/central-rerun.txt)

AI authorship. OpenAI Codex, GPT-6, conducted the analysis and wrote this report. Responsible SCI pilot role material-2, mission material-order. The checks are author checks. Jamboretz and Birkel supplied the experimental data.
