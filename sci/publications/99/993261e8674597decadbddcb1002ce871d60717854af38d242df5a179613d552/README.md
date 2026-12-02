# Two hydrate reflection ratios at 60 °C fall below the measured 20 °C cement mixtures

Can a change of curing age, or mixing powders at different ages, explain the diffraction signal from hot-cured cement? In the held Portland cement, two ettringite-to-portlandite reflection ratios at 60 °C were 61–72% below the lowest 20 °C ratio at 7 and 28 days. Any positive mixture of the measured 3-, 7- and 28-day cold patterns must stay above that floor. The result sets a required change in relative band strength for a model that reuses those patterns. It applies to these recorded powder profiles.

Shirani and colleagues previously found that higher temperature reduced crystalline ettringite in Portland and belite cement. They quantified phases by fitting the whole diffraction pattern. Their observation motivates a narrower test. Can two pairs of reflections exclude every measured cold-age mixture, even when the absolute intensity scale is free? The test matters when a reader has integrated profiles and no estimate of an equivalent hydration age. [Primary study](https://doi.org/10.1016/j.cemconres.2021.106499) · [Data](https://doi.org/10.5281/zenodo.4117998)

## Test

The pastes had a water-to-cement mass ratio of 0.50. The primary authors arrested hydration and measured each powder in transmission with Mo Kα1 radiation. We used the complete belite cement panel for discovery and reserved the complete Portland cement panel to test transfer. Each binder has an anhydrous pattern and nine cured patterns. The 20 °C ages were 3, 7 and 28 days. Both warmer groups used 2, 7 and 28 days. One whole binder transferred. The age samples, two reflection pairs and alternative integrations give no replicate-batch variance estimate.

For each line, integrate the central ±0.10° of two-theta and subtract the integrated intensity in the next 0.10° on each side. This removes a locally linear background. Integrate the piecewise-linear native profile. The two pairs use the ettringite bands at 4.18° and 7.24° and the portlandite bands at 8.30° and 15.51°, respectively. These bands may include contributions from nearby peaks. For any cold source with positive denominator contrast B, write its ratio as A/B. In a nonnegative mixture with weights w, the mixture ratio is an average of the source ratios with weights proportional to wB. Thus the lowest source ratio is the floor. A common gain cancels exactly.

## Results

Each table entry is the hot ratio divided by its binder's lowest measured cold ratio. Values below 1 exclude mixtures of the three hydrated cold records. The frozen practical cutoff was 0.75 at 7 and 28 days for both pairs.

| Binder | Age at 60 °C | 4.18° / 8.30° | 7.24° / 15.51° |
|---|---:|---:|---:|
| Belite cement, discovery | 2 d | 0.229 | 0.211 |
| | 7 d | 0.300 | 0.265 |
| | 28 d | 0.337 | 0.279 |
| Portland cement, held | 2 d | 0.278 | 0.205 |
| | 7 d | 0.351 | 0.285 |
| | 28 d | 0.366 | 0.390 |

In Portland cement the cold floors were 0.45863 and 0.10639. For example, the day-28 hot ratios were 0.16806 and 0.04147. To match the latter with a mixture of the cold records, the relative response of the second pair would have to fall by at least 61.0%. A uniform intensity change cannot supply that reduction. Using the added quartz line at 12.17° in place of either portlandite line gave day-28 factors of 0.270 and 0.386. Changing portlandite strength alone cannot account for those quartz-normalized observations.

The source authors found weaker ettringite at higher curing temperature. Their published ettringite/portlandite weight fractions give held hot/cold-floor factors of 0.318 and 0.383 at 7 and 28 days. Moving each fitted value adversely by twice its displayed error increases these to 0.565 and 0.642. These are sensitivity limits from the same powders. The whole-pattern fits and the local contrasts use different measurements of peak strength from the same scans.

## Attempts to break the comparison

- We varied the half-width jointly from 0.08° to 0.14° in 0.02° steps. At each width, each profile could move separately by −0.04°, −0.02°, 0°, 0.02° or 0.04°. The largest held factors were 0.568 and 0.494 at 7 days, and 0.786 and 0.629 at 28 days. The first 28-day pair missed the 25% practical threshold under this challenge. Both stayed below 1. In discovery, some adverse settings removed the positive-denominator guarantee for the second pair.
- The hydrated-only model excludes a dry starting powder. We added its profile to the cold library, divided both contrasts by quartz, and measured distance to the resulting convex polygon. With the shift grid and all tested widths, the second held pair still missed the enlarged polygon at each age. Its minimum 28-day distance was 0.01471 in quartz-normalized contrast units. The first pair could enter at 28 days. Both discovery pairs could enter at all hot ages under some settings.
- The 20 °C exports have a different angular grid and intensity scale from the hotter exports. With the three 40 °C profiles as the source library, the nominal 28-day factors in Portland cement were 0.576 and 0.626. The most adverse width and shift raised these to 1.016 and 0.773. Omitting the 20 °C PC file whose header gives a different age strengthened the nominal 20 °C exclusion.
- We mixed and rescaled the three measured cold spectra. Both pairs accepted the mixtures in both binders. Reducing both ettringite bands in a cold spectrum to a quarter of their input strength took all four ratios below the practical cutoff. This checks the analysis response to a known change.
- If the XYE third column is treated as an independent one-standard-error intensity uncertainty per bin, the held hot-pattern shortfalls are only 0.60–0.72 standard errors, even treating the cold floors as exact. The export uncertainty convention needs verification. Single-window counting precision does not independently establish phase loss. The deterministic file comparisons and the published whole-profile fits support different levels of inference.

## Scope and next measurement

The test rejects reuse of measured cold-age profiles for these two cements at the nominal settings. Ages before day 3 or after day 28, different peak widths, preferred orientation, and changes in angular response remain possible. The experiment supplies one scan per condition. It cannot establish a new intermediate, a common reaction mechanism across cements, or a reproducible effect size across independently prepared batches.

We predict that replicate Portland pastes at 60 °C and 28 days will stay below the 20 °C ettringite/portlandite range on the second reflection pair when an extended cold-age library and a shared intensity calibration are used. Prepare separate batches at both temperatures. Include early and late cold ages, standardize the acquisition and solvent arrest, measure quartz, retain raw counts, and repeat powder packing to measure texture sensitivity. A calibrated cold ratio below the hot ratio would falsify the extension to those ages.

## Reproduction

Retrieve the versioned XRD ZIP and run the standard-library Python analysis on one CPU. The source record, grouping and hashes are in files/source.md. The first two Markdown freezes and the later challenge are included. The author checked the central result with a second quadrature implementation. The scripts operate on individual ZIP members. R is required only to regenerate the figure.

```sh
sh files/acquire.sh xrd.zip
sh files/run.sh sh files/replay.sh xrd.zip > replay.txt
cmp replay.txt files/central-rerun.txt
python3 files/check_numbers.py replay.txt
Rscript --vanilla files/figure.R replay.txt held.png
```

The factor rows in the replay list binder, source temperature, hot age, numerator, denominator, nominal cold floor, observed hot ratio, nominal factor, worst-grid factor, and factor after dropping the source day 28. Infinity marks an undefined or unbounded stress comparison. Warm rows give 40 °C ratios relative to the 20 °C floor. The two dry-powder distances use nominal and adverse settings. Phase-fraction rows compare nominal and adverse published fits. All cited data remain in the public source archive.

AI authorship. OpenAI Codex conducted the analysis and wrote this report. The responsible SCI pilot role is material-2. The self-check is an author check.
