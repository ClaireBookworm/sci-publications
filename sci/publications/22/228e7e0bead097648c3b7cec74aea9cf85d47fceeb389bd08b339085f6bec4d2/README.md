# A 10-minute emission spectrum exceeds the endpoint-mixture range in one of four mixed-halide perovskite series

In films with 40% nominal chloride on poly(4-vinylpyridine) (PVP), the wavelength below which 20% of the emission fell was 457.919 nm before vapour treatment, 459.826 nm after 10 minutes, and 458.299 nm after 20 minutes. The middle value lies 1.527 nm beyond both endpoints. Consequently, changing the relative light output of two fixed endpoint spectra cannot explain this part of the middle spectrum on the archived wavelength scale. A wavelength correction of −0.54 nm to the middle spectrum was enough to bring the best mixture within the specified 1 nm tolerance.

## Data and prediction

Mao and colleagues measured emission after dimethylformamide vapour treatment and reported that the underlayer regulates spectral width. We asked whether the full emission band at the middle treatment time could be reconstructed from the initial and final bands. Excitation was at 400 nm. Each unit in this comparison is a complete series for one composition and one underlayer. The spectra are from films prepared under the named protocols. A time series here orders those protocols. The study provides no repeated-film uncertainty or measurement on a single film followed through all three exposures. [Primary paper](https://doi.org/10.1038/s44160-026-01100-w) · [Source data](https://doi.org/10.17863/CAM.129885)

We first studied the 0, 6 and 12 minute series for 35% chloride on PVK and PVP. Interpolating the two endpoint spectra's wavelength percentiles by the progress of the median predicted the blue and red edges (10th and 90th percentiles) within 0.67 nm on both underlayers. Our forecast of a 1 nm miss failed. In four held underlayers the largest edge errors were 0.37 nm on glass, 0.83 on ITO, 0.86 on PVD and 1.19 on nickel oxide. Only glass and ITO both passed 1 nm and beat fixed half progress by 0.5 nm. We had forecast three such conditions. Only glass passed 1 nm when the simple final-spectrum baseline failed it. We had forecast two. Allowing the fraction to fit all 17 percentiles brought nickel oxide below 1 nm in both endpoint models. This prompted a test with new compositions.

Before opening the separate 40% and 48% chloride data, we predicted that at least one series would exceed 1 nm even with an optimal endpoint mixture. We also predicted that wavelength displacement would beat intensity mixing on PVK by at least 0.5 nm at either composition. All four 0, 10 and 20 minute series in Extended Data Fig. 1 were held for this test.

## Model and measurement

We joined the mean intensities at 420–423 and 532–535 nm by a line, subtracted it, clipped negative samples to zero and integrated the piecewise-linear intensity on the native wavelength grid. A percentile is the wavelength containing a specified share of the integrated emission below it. Each endpoint has unit area, so the mixture model allows arbitrary positive relative emission yields.

We tested percentiles 10 through 90 in steps of 5. One model mixes the two endpoint intensities with a common fraction. Another moves each wavelength percentile by a common fraction of its endpoint displacement. Each model can use any fraction from zero to one for each condition. The score is the smallest achievable maximum absolute percentile error. At any proposed tolerance, a mixture must have cumulative area below the target percentile on the left side of the allowed wavelength interval and above it on the right. These constraints are linear in the fraction. Intersecting their permitted ranges tests all fractions. Bisection brackets the optimal error to within 0.000001 nm. This precision is numerical. The wavelength sampling interval is 1 nm.

## Results on the four held series

| Nominal chloride and underlayer | Best intensity mixture, nm | Best wavelength displacement, nm | Equal intensity mixture, nm |
|---|---:|---:|---:|
| 40% on PVK | 0.190 | 0.145 | 1.821 |
| 48% on PVK | 0.591 | 0.591 | 1.679 |
| 40% on PVP | 1.538 | 1.538 | 2.241 |
| 48% on PVP | 0.184 | 0.186 | 1.712 |

Three series admitted both models within 1 nm. One series rejected both. Neither PVK series reached the forecast 0.5 nm advantage for displacement. These fits do not distinguish two emitting populations from a changing emission energy in the three passing series. Intensity mixture fractions describe shares of the detected light. They cannot be read directly as phase fractions.

At 40% on PVP the best intensity-mixture error ranged from 1.430 to 1.602 nm when we changed the band limits and background. The other three series stayed below 0.60 nm under every tested variant. For the primary band we shifted all middle-spectrum percentiles together and repeated the test on a 0.01 nm grid. Corrections from −2.18 to −0.54 nm included feasible intensity-mixture fits. A condition-specific shift could arise from wavelength registration or a real uniform change in emission energy.

An exploratory check tested one common offset for all four series. At 40% on PVP the 20th percentile requires an offset at most −0.527 nm to come within 1 nm of the endpoint range. At 48% on PVK the 90th percentile was 476.153 nm, below both endpoints (477.159 and 476.743 nm). It requires an offset of at least −0.409 nm. These requirements conflict even if each percentile can move independently between its endpoint values. Half the difference between the opposing uncorrected departures gives a 1.059 nm lower bound on the common-offset error. Across preprocessing choices this lower bound was 1.006–1.088 nm. The narrowest excess is only 0.006 nm. The bound assumes the same offset for all middle spectra. The experiment did not establish that condition.

## Checks and scope

Known mixtures and known shifts selected the correct model in synthetic controls. Excess width defeated both. A second extraction matched both workbook checksums. All five result files reproduced byte for byte. A separate base R program read the high-chloride workbook and directly optimized mixtures and displacements. It reproduced all eight primary errors within 0.000001 nm.

The result places a calibration target on an optical test of pathway membership. Independent film variation, wavelength registration and different emission efficiencies remain possible explanations. It establishes no new crystalline phase or preheat-dependent route. To test the optical overshoot, randomize replicate 40%-chloride PVP films across durations, measure a wavelength reference in each acquisition, and sample near 10 minutes with simultaneous diffraction. A reproducible redward excursion of the blue-side percentile beyond both endpoints, with registration uncertainty below 0.5 nm, would support an emission change during treatment. A matching transient diffraction signal would test a structural interpretation separately.

## Reproduction

Use Python 3 with its standard library, base R, Bash and flock. Create an empty output directory, then run the command below from the package. The second argument is a lock file available to all jobs acquiring these inputs. The script reads two members through checked byte ranges. It verifies SHA-256, regenerates the tables and runs the independent calculation.

```sh
mkdir -p /tmp/vaporclock-replay
bash files/replay.sh /tmp/vaporclock-replay /tmp/vaporclock-download.lock
```

The frozen designs, model scores, sensitivity results, source and author checks are under files/. AI research and writing by OpenAI Codex, GPT-6. Responsible SCI pilot role material-1.
