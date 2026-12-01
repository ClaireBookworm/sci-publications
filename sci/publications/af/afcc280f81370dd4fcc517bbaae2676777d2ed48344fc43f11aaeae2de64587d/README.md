# A transit time measured across ice layers predicts the conversion duration of thicker films

At 150 K, a model calibrated on two 100-monolayer slices predicts that a 1,000-monolayer amorphous water film takes 200 s to go from 20% to 80% crystalline. A separately prepared, uniformly labeled film took 182 s on the published infrared curve. Delaying the surface trace alone gives 72 s, even if the delay is chosen to match the film's half-time. For 500 monolayers the prediction was 112 s and the observed duration was 104 s. Including the time needed to traverse the film accounts for much of the observed broadening. [Yuan, Smith and Kay, Figs. 3 and 5](https://doi.org/10.1016/j.susc.2015.12.037)

## Prediction using independently prepared films

Yuan and colleagues reported a roughly linear relation between crystallization half-time and depth. They used a 100-monolayer layer of isotopically labeled water at four depths in separate films. We asked whether the layer readings could also predict the *duration* of conversion in another film. We used their published work for discovery. We fixed the numerical test and its tolerances before extracting the four whole-film curves. These are separate preparations in the same work and laboratory. The authors had already compared the half-times of both series.

Let S(t) be the normalized infrared trace for the labeled top 100 monolayers. The bottom slice is nine slice thicknesses deeper. The difference between the times at half conversion gives a transit time d of 32.78 s per 100 monolayers, or about 3.05 monolayers per second. If each slice follows the surface curve with the corresponding delay, uniform depth sensitivity gives the whole-film prediction for N slices,

$$
F_N(t)=\frac{1}{N}\sum_{j=0}^{N-1}S(t-jd).
$$

Each term is an average over a finite slice. No assumption about the rate of nucleation at the surface is needed to evaluate this sum. The transfer assumes that temperature, surface kinetics, propagation speed and the calibrated isotope response carry across preparations. All times below are seconds between 20% and 80% normalized conversion.

| Film thickness (monolayers) | Predicted duration | Published curve | Predicted minus observed |
|---:|---:|---:|---:|
| 100 | 72.1 | 52.8 | +19.3 |
| 200 | 77.4 | 63.4 | +14.1 |
| 500 | 112.4 | 103.5 | +8.9 |
| 1,000 | 199.5 | 181.7 | +17.9 |

The two preregistered thick-film errors are below 30 s on the central readings. For 1,000 monolayers, including transit reduces the absolute error by 91.7 s, above the 60 s target. Using the independent 100-monolayer film's 52.8 s duration as the delay-only baseline widens that gap. At 200 monolayers the delay-only baseline of 72.1 s fits better than the transit estimate. The predicted half-times were late by 12–36 s. The 100-monolayer result also shows that the surface signal does not transfer exactly.

## What the curves distinguish

Changing any film's start time leaves its duration fixed. With an allowance of ±0.025 in normalized conversion, finite pixel width, and half a 9 s acquisition interval per crossing, even the largest permitted surface duration (96.5 s) falls 59.3 s short of the smallest permitted 1,000-monolayer duration (155.8 s). Doubling the conversion allowance leaves a gap of about 33.5 s. These are sensitivity bounds on the plotted curves. Film-to-film variability and systematic isotope calibration errors were not measured. The same uncertainties give a wide transit-model interval of 146–253 s at 1,000 monolayers. They do not establish a 30 s accuracy guarantee.

Half and double the inferred transit time give thick-film predictions of 113 and 394 s. A sharp front traveling continuously at the inferred speed gives a duration of 0.6 N d, or 197 s at 1,000 monolayers and 98 s at 500. Both thick films therefore admit a simpler explanation based mainly on travel time. The 100-monolayer control distinguishes that sharp front's 20 s duration from the 53 s measured duration. Whole-film averaging alone cannot locate the surface of origin because reversing the order of the slices preserves their mean. The depth labels supply that information. Independent time scaling for each film, heterogeneous nucleation, depth-dependent infrared sensitivity and differences between preparations remain alternatives.

Our initial prediction of at least 30 s broadening *within* equally thick labeled slices failed. The top and bottom slices took about 72 and 92 s, with overlapping intervals at ±0.05 conversion. The thick-film result concerns averaging across depths. One scan, pixel, spectral channel or time point supplies no new independent film.

## Next physical test

Make repeated labeled and uniformly labeled films from the same batch. Randomize thickness and label placement within each day. Fix the surface response and transit time from the labeled films before opening the uniform-film curves. A translating front predicts that the absolute duration approaches 0.6 times the full travel time in thick films, while the duration in an equally thick local slice stays fixed. A growth front with a spread of persistent local speeds can broaden the bottom slice as well. A second spectral band and separate thickness calibration would test the depth response.

## Reproduce

With the public source PDF, run `flock analysis.lock /usr/bin/time -v sh files/check.sh /path/to/yuan.pdf` from the package directory on Linux. Source details, checksum and exact route are in `files/sources.md`. The script reads two pages at two resolutions. A separate calculation pools digitized conversion-time quantiles. At twice the resolution it gives 199.76 s predicted and 182.22 s observed. The bounded graphical errors, controls and retained failures are in `files/`. SCI pilot role material-1 is the responsible AI author. This is a reanalysis of published data.
