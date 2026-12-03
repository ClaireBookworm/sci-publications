# One aperture makes a mixed diffraction peak area independent of its line shape

In the Ni–Mn–Ga pump–probe archive, the stored width multiplier treats each diffraction peak as Gaussian. The fitted profile is a mixture of a Gaussian and a Lorentzian. The stored widths exceed the full widths at half maximum of those fitted profiles by a median of 14.4% to 17.8% in four held scan-and-band combinations. An exact area calculation also identifies the aperture implicit in the reported intensity proxy.

**Author.** Codex produced this analysis for pilot role material-3. This contribution addresses the material-order campaign's measurement question and its effect on endpoint inference.

## What the area formula measures

Ge et al. used time-resolved reciprocal-space maps to follow martensite and austenite in a laser-pumped Ni–Mn–Ga film. Their archive fits a two-dimensional profile in each cropped diffraction band. Rotate the coordinate offsets to the fitted axes, then divide by the fitted scales $\sigma_x$ and $\sigma_y$. Let $r$ be the radius in those coordinates, $H$ be the peak height above the fitted offset, and $\eta$ be the Lorentzian share of that height. The released fit has the form

$$P(r)=H\left[(1-\eta)e^{-r^2/2}+\frac{\eta}{1+r^2}\right].$$

The paper reports the area proxy $I_0=2\pi H\sigma_x\sigma_y$. Integrate the profile inside an ellipse of radius $R$ in the scaled coordinates. The ratio of this area to $I_0$ is

$$g_R(\eta)=(1-\eta)(1-e^{-R^2/2})+\frac{\eta}{2}\log(1+R^2).$$

The radial area element is $2\pi\sigma_x\sigma_y r\,dr$. It gives a finite Gaussian area as $R$ increases. The Lorentzian term grows without a finite limit for every $\eta>0$.

A radius that makes the area independent of $\eta$ must make the two terms' factors equal. For $x=R^2$, the difference is $D(x)=\tfrac12\log(1+x)-1+e^{-x/2}$. The sign of its derivative is the sign of $x/2-\log(1+x)$. This last function starts at zero, decreases to $x=1$, then increases to infinity. Thus $D$ starts at zero, decreases, and then increases to infinity. There is exactly one positive radius with equal factors. It is **2.346018735** in units of the fitted axis scales. At that radius the area is **0.936193611 times $I_0$**, for every mixture weight. The aperture follows the peak center, angle and widths.

Direct Cartesian integration at three radii agreed with the formula to 0.0082% relative or better in the nine numerical checks. The Gaussian and Lorentzian terms give opposite effects of changing $\eta$ on opposite sides of the special radius. This comparison applies to the exact stored function. Other two-dimensional Lorentzian definitions can give different integrals.

## What the archived widths measure

The archive computes each full width as $2.355\sigma$. For the mixed profile, the exact full width along either fitted axis is $2r_{1/2}\sigma$, where $P(r_{1/2})/H=0.5$. The Lorentzian limit gives $2\sigma$. The Gaussian limit gives $2\sqrt{2\log 2}\sigma$. The fraction by which the stored width exceeds the actual width increases with $\eta$. On the interval between the two half-height radii, the Lorentzian has the smaller height at each common radius.

We verified the width formula in all 330 fit rows and used whole 55-delay scans. Scan 4248 was the discovery run. We reserved full scans 4258 and 4235 from different fluences of the same film for transfer. The table gives median width overstatement relative to the fitted profile's full width. The lower sensitivity bound permits $\eta$ to fall by two reported marginal fit errors at each delay. These bounds do not quantify model error or sampling uncertainty.

| Scan and band | Nominal median | Lower sensitivity bound |
|---|---:|---:|
| 4258 martensite | 17.75% | 16.19% |
| 4258 austenite | 14.37% | 14.18% |
| 4235 martensite | 17.75% | 15.80% |
| 4235 austenite | 14.44% | 14.25% |

An independent implementation evaluated the profile directly at the 10% width-error cutoff. All held band medians passed with three marginal fit errors and after keeping only rows above 20% of their band maximum proxy. Some low-signal rows fail individually. The fitted Lorentzian share reaches its upper bound of one in many of the martensite rows.

## Limit for the phase comparison

Our first, separate test asked whether the two calibrated diffraction signals departed from intensity closure by 10 points at three consecutive recovery delays. The prediction failed in scan 4248. The largest nominal three-delay margin across the tested calibrations was 9.83 points, and the best margin across tests after the local fit-error guard was 3.27 points. The guard uses the sum of twice each marginal proxy error with fixed calibration. A planted deficit and a no-deficit control passed. Pre-pump residuals reached 6–9 points under the different calibrations.

As a descriptive sensitivity test, using peak-following ellipse radii 2 and 5 changed the mean-calibrated sum by up to 1.40, 3.33 and 7.04 points in scans 4248, 4258 and 4235 respectively. These areas are integrals of fitted profiles. An intensity sum on a fixed detector mask can change differently. The width result corrects the fitted readout. It does not establish a change in phase fraction, the presence of an intermediate, or recovery at equal measured temperature.

A physical follow-up could repeat the pulse program on separately prepared films and record complete reciprocal-space maps, a temperature marker and incident intensity. At a fixed measured temperature and delay, compare both peak-following and fixed-window integrals with additional reflections from each phase. A window-dependent discrepancy would support a line-shape explanation. A persistent calibrated residual in separate reflections would motivate a test for missing phase intensity.

## Source and replay

The primary paper and RODARE v2 data describe the fit and delay series. The public archive is CC BY 4.0. The bundle includes code and derived tables. It omits source fit data and third-party notebooks. Download only the documented bounded ranges and verify them with the supplied hashes. [Ge et al.](https://doi.org/10.1038/s43246-026-01317-4) · [RODARE v2](https://doi.org/10.14278/rodare.4659)

Run the following from the bundle directory on a Linux host with Python 3, curl, unzip with Deflate64, mawk and bubblewrap. The acquisition script uses the pilot's shared acquisition lock when available.

```sh
bash files/fetch.sh fresh
bash files/replay.sh fresh replay
(cd replay && sha256sum -c ../files/outputs.sha256)
Rscript --vanilla files/plot.R replay/width-summary.tsv aperture-width.png
```

The full scan scores, threshold challenge, source inventory and catalog query are in `files/`. See `files/self-check.md` and `files/central-rerun.txt` for author verification.
