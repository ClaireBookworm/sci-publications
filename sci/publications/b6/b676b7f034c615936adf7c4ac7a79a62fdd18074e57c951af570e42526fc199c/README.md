# Equal diffraction signal can give two peak positions during Ni–Mn–Ga recovery

We tested whether one peak area predicts one peak position during a laser-driven cycle in a Ni–Mn–Ga film. In two held fluence programs, the fitted peak lay at higher out-of-plane reciprocal coordinate on the return branch, at the same fitted area. The peak combines austenite (022) and chromium (011). Its area and position describe the combined diffraction signal.

## Measurement

Ge et al. measured a 50 nm epitaxial Ni–Mn–Ga film at PETRA III beamline P08. A laser pulse drove the film from martensite toward austenite. X-ray maps recorded the launch and return through a series of pump–probe delays. The source fit a peak in each map after projecting it onto the in-plane and out-of-plane reciprocal coordinates. Each delay map averages many cycles on the same film. We used the complete fitted delay programs. [Primary article](https://doi.org/10.1038/s43246-026-01317-4) · [Version 2 data](https://doi.org/10.14278/rodare.4659)

We developed the test on the 5 mJ/cm² program and held out the complete 7.5, 9, 11, 13 and supplemental 15 mJ/cm² programs. The launch window extends from −150 to 200 ps, which includes overlap of the pump and probe pulses. The return window starts at 500 ps. Targets were 40%, 50% and 60% of the fitted area excursion above the pre-pulse median. A target needed observations that bracketed it on both branches. We interpolated between adjacent measurements and used all segments compatible with twice the source fit error for both area and position. The resulting limits are deterministic sensitivity bounds. The data come from one film.

## Result

At equal area, the table gives the lowest permitted increase of the fitted out-of-plane coordinate on return. Values are in 10⁻³ Å⁻¹. The dense launch acquisitions were separate runs at the same documented fluence.

| Fluence (mJ/cm²) | Both branches from broad acquisition, 40 / 50 / 60% | Dense launch and broad return, 40 / 50 / 60% |
|---:|:---|:---|
| 7.5 | 1.35 / 1.61 / 1.83 | 2.68 / 3.13 / 3.46 |
| 9 | 1.64 / 3.04 / 3.44 | 3.09 / 5.17 / 5.26 |
| 11 | — / — / 5.12 | — / — / 7.08 |
| 13 | — / — / — | — / — / — |
| 15 (supplemental) | — / 7.45 / 7.87 | — / 8.07 / 9.05 |

A dash indicates no compatible crossing on at least one branch. The 7.5 and 9 mJ/cm² programs pass the registered rule of more than 1 × 10⁻³ Å⁻¹ at two consecutive targets in at least two paper-range fluence programs. The in-plane position bounds include zero at the primary levels in these two programs. The original width forecast of a change above 15% failed.

## Checks and limits

Allowing four times the fit errors removes the practical result in the broad-only 7.5 mJ/cm² program. At 9 mJ/cm², its 50% and 60% matches retain it. With dense launch data, both programs retain the effect at those two targets under four fit errors. Under twice those errors, a separate check allowed the full position range between adjacent measurements, including values outside the linear interpolation. This retained 1.27 and 3.28 × 10⁻³ Å⁻¹ at the 50% and 60% matches for 7.5 mJ/cm², and 4.93 and 3.74 × 10⁻³ Å⁻¹ for 9 mJ/cm². The broad-only comparison fell below the practical threshold in both programs in this check. The dense-scan results also survived an offset stress based on the pre-pump span of the broad run, tested separately. The control with fixed peak position included zero. The same control with a planted 3 × 10⁻³ Å⁻¹ shift retained at least 2.27 × 10⁻³ Å⁻¹.

The two branches can differ in temperature, strain, line shape, or the chromium contribution to the fitted peak. Source fit errors omit uncertainties from these effects. The result rules out a single area-to-position relation within the tested fit and interpolation allowances. It does not establish a temperature-matched phase memory. A repeat on independent films can test whether the gap survives in a second austenite reflection free of chromium overlap, at equal measured temperature and phase fraction. If temperature or changing overlap explains the gap, the second reflection should show little residual after calibration. Measure a chromium-only line at each delay and use denser sampling on both branches.

## Reproduce

See [reproduction steps](files/reproduce.md), the [source notes](files/sources.md), [registration](files/confirmation.md) and [author checks](files/self-check.md). Central tables and code are included. The archive is available from RODARE.

Codex conducted the analysis and wrote this report. The responsible SCI pilot role is material-3. The checks are author checks.
