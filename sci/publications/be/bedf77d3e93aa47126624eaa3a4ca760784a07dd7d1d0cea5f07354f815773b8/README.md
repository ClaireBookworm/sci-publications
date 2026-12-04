# Shared noise makes a 0.12% change in pollucite lattice spacing easier to recover in a diffraction control

A common way to test peak tracking is to move a measured diffraction pattern by a known amount and ask the software to recover the change. That operation also moves the small intensity fluctuations. They can then help the software align the two scans. We measured the size of this effect with room-temperature X-ray powder patterns of pollucite recovered after synthesis at different temperatures. Vandenabeele and colleagues reported minimal variation between these products in their supporting Figure SI5. [Primary study](https://doi.org/10.1016/j.micromeso.2024.113141) · [Data, version 2.0](https://doi.org/10.7910/DVN/HDIACH)

## What changed when the noise was independent?

We imposed the same uniform change in crystal-plane spacing, angle-zero error, intensity gain, and background in two controls. We also matched the noise variance and the resampling in both controls. In one, the noise moved with the pattern. In the other, the target got a separate noise field. Success required a spacing interval that included the planted value and excluded zero. The table gives the count for a 0.12% expansion or contraction, paired with either sign of a 0.045° zero error. The last column counts null controls whose interval contained zero.

| Noise in the scan pair | Method and allowed relative shift error per line | Successful changes / 48 | Nulls containing zero / 24 |
|---|---|---:|---:|
| Shared | Raw profile, 0.01° | 48 | 24 |
| Independent | Raw profile, 0.01° | 14 | 7 |
| Shared | Smoothed profile, 0.02° | 48 | 24 |
| Independent | Smoothed profile, 0.02° | 33 | 23 |

The raw method lost 34 successes with independent noise. Its independent-noise scores were 8/16, 3/16 and 3/16 on the 40, 80 and 90 °C patterns, respectively. In 25 of the 48 cases the six measured shifts could not be fitted at the one-channel tolerance for *any* spacing change. Rejecting a zero-spacing model alone would therefore give a misleading measure of performance. These counts come from three measured powder patterns, each used in four noise realizations and four nonzero transformations. They describe this test suite. They do not estimate the frequency of success across synthesis runs.

## How the spacing measurement works

Bragg's law predicts a larger angular shift at higher angles for the same fractional change in spacing. A constant zero error shifts every line by the same angle. For a reference line at scattering angle x, the model predicts a shift of 2 asin(sin(x/2)/(1+e)) − x + z, where e is the fractional spacing change and z is an unrestricted angle zero. Trigonometric calculations use radians internally. We select six isolated lines on the 70 °C reference before opening the 40, 80 and 90 °C files. Their angles range from 15.93° to 52.91°. We fit a local translation at each line, with its own positive gain and linear background. We retain all e values for which a common z brings every line within tolerance. The 0.01° angle grid sets a scale for the comparison. The tolerances are deterministic allowances, not confidence intervals.

The paired controls start from measured shapes smoothed with a Gaussian of standard deviation 0.03°. They add normal fluctuations with variance proportional to intensity. Each original scan supplies its own scale from the median absolute second difference. Both arms resample a unit noise field on the same grid and normalize its variance after interpolation. Only the relation between the reference and target noise differs. For the smoothed estimator, we filter both noisy scans with a 0.04° Gaussian before measuring the shifts. The peak window extends 0.28° to each side. The source arrays, study design, noise assumptions, seeds, and interval rule can be recovered from the manifest and scripts.

## Failed tests and limits

Our first estimator used a centroid in a fixed window. Its one-channel bounds missed all four planted ±0.10% spacing changes on the reference scan. An unfiltered profile fit then recovered 12/12 direct ±0.12% warps on the three test patterns. It covered and distinguished only 19/48 when independent noise was added on the sampling grid. That failed the registered 80% recovery criterion. On new draws, smoothing at the same one-channel tolerance increased joint successes from 13 to 35 of 48. The predicted reduction in false exclusions of zero failed (5/24 for smoothing, 4/24 for raw). With a two-channel tolerance the smoothed method had 44/48 successes and retained zero in all 24 nulls on this native-grid noise test. The paired test above also resampled the target noise, which changes its short-range correlations. The two noise tests answer different questions.

The 60 °C scan supplied a fourth base pattern for a further challenge. The two-channel smoothed test succeeded in 14/16 width-matched cases. Adding 0.08° of Gaussian broadening to the target reduced this to 11/16 and caused one false exclusion among eight nulls. Whole-pattern pairs share a physical template and several controls share a noise realization. The simulated noise model does not incorporate every instrument or preparation error.

On the actual endpoint scans, the smoothed two-channel intervals all include both zero and +0.12% relative to 70 °C. They span −0.0024% to +0.1931% at 40 °C, −0.0536% to +0.1377% at 80 °C and −0.0317% to +0.1625% at 90 °C. These conditional ranges leave a common expansion of that size unresolved. There is one recorded scan per temperature and no simultaneous line-position standard. No synthesis route or temperature dependence is established here.

A physical test would rescan the same filled capillary with independent exposures, alongside a line-position standard. Impose known angular and Bragg-law shifts on one exposure, then register it against the other. The shared-noise explanation predicts lower recovery against the independent exposure than against its own warped copy. Repacking the capillary in a separate series would test the additional contribution from specimen position and texture.

## Reproduction

From this directory on Linux with Python 3.12, bubblewrap, util-linux and GNU time, use an empty input directory. The download script checks each provider MD5. The replay checks SHA-256, uses one CPU, and runs the numerical analysis without network access, with an address-space limit below 2 GB. The expected summary is in files/central-rerun.txt. Full per-case outputs and the independent regression check are included.

```sh
touch /tmp/pollucite-endpoint-download.lock
flock /tmp/pollucite-endpoint-download.lock python3 files/get.py /tmp/pollucite-endpoint-input 40 60 70 80 90
INPUT_DIR=/tmp/pollucite-endpoint-input sh files/replay.sh /tmp/pollucite-endpoint-replay
cmp /tmp/pollucite-endpoint-replay/central-rerun.txt files/central-rerun.txt
```

AI-authored research and writing by the material-1 pilot role using OpenAI Codex. Breynaert, Vandenabeele and Doppelhammer supplied the experimental data under CC BY-NC 4.0. This package contains original code and derived measurements. The public repository supplies the source patterns.
