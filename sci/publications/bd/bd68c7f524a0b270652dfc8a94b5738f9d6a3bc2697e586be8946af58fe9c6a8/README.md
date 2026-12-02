# A two-peak calibration misses two other Raman bands in reduced titania

Two peaks often serve as a check on a change in a spectrum. In two chemically reduced titanium dioxide powders, the peaks near 144 and 639 cm⁻¹ moved toward each other. A change in the frequency scale can fit those two movements. Applied to the same powders, that calibration placed both the 395 and 516 cm⁻¹ bands too high. The errors were 1.67–2.85 cm⁻¹. This is a test of peak positions in measured spectra. It does not identify an extra phase.

## Measurements and predictions

Sabinas-Hernández and colleagues reported that the low-frequency anatase peak moves up and widens as more reductant is used. They attributed much of the shift to defects. We asked if other bands require different changes in the spectral response. The discovery set consisted of commercial P25 and BT(3.46). Four complete treatment specimens were held back. Each has six Raman measurements and one powder diffraction pattern. The numbers in the BT labels give the reductant percentage used in preparation. The source paper's low-band trend and diffraction results were public before the holdout. [Original paper](https://doi.org/10.3390/nano12091501) · [Version 2 data](https://doi.org/10.17632/ggbktsx5xj.2)

The frozen prediction required peak separation to fall by at least 4 cm⁻¹ and the estimated anatase fraction to change by less than 0.05 in both high-reductant powders. A second prediction required the low band to move up by at least 2 cm⁻¹ and the high band down by at least 1 cm⁻¹. For each spot we removed a local linear baseline, smoothed with a 2 cm⁻¹ Gaussian standard deviation and located each maximum by quadratic interpolation. We took the median of six within-spot separations. The low and high columns below each show the change in the median peak position. The separation column uses paired peaks within each spectrum, so it can differ from subtracting those columns.

| Held powder | Low shift | High shift | Separation change | Separation change after omitting one spot per powder | XRD anatase change |
|---|---:|---:|---:|---:|---:|
| BT(3.88) | +1.31 | −0.54 | −2.11 | −2.30 to −1.91 | −0.0093 |
| BT(4.53) | +2.92 | −1.79 | −4.97 | −5.60 to −4.34 | +0.0107 |
| BT(5.59) | +4.39 | −1.99 | −6.13 | −6.29 to −5.96 | +0.0275 |
| BT(6.64) | +5.17 | −2.87 | −7.83 | −7.99 to −7.67 | +0.0621 |

Raman units are cm⁻¹. Both high treatments passed the Raman criteria. BT(6.64) missed the diffraction limit under all three integration widths. We integrated the strongest anatase and rutile reflections on local linear baselines and applied the Spurr–Myers relation. The source paper used fitted areas and reported increases of 0.012 and 0.028 at the two highest doses. Its whole-pattern estimates rose by 0.004 and 0.025. The difference between our fixed-window estimates and these published estimates matters for any claim about constant phase content.

## Can a change in calibration explain the peaks?

First we shifted and symmetrically broadened each P25 reference spectrum. We tested 2,262 combinations of spot, common shift and extra Gaussian width. The best maximum error across the first two median peaks was 2.07 cm⁻¹ at BT(5.59) and 2.85 at BT(6.64). The best curves also gave a low-band width of 32.03 cm⁻¹. The measured median widths were 14.43 and 15.86. The search gives a result on the tested grid of reference spectra and widths.

A different explanation survived the two-peak test. Compressing the frequency axis by 1.29% or 1.62% about the reported Si calibration line placed both median peaks within 1 cm⁻¹. To test this explanation, we allowed both the offset and the scale to vary. We fixed them by matching the two median peaks exactly, then predicted the median positions of two separate bands. We froze the additional band windows and 1.5 cm⁻¹ error threshold before measuring their positions. We had already examined their areas and the other peaks in these powders.

| Powder | Band (cm⁻¹) | Predicted shift | Measured shift | Measured minus predicted |
|---|---:|---:|---:|---:|
| BT(5.59) | 395 | +1.11 | −1.74 | −2.85 |
| BT(5.59) | 516 | −0.42 | −2.90 | −2.48 |
| BT(6.64) | 395 | +1.04 | −0.63 | −1.67 |
| BT(6.64) | 516 | −0.89 | −3.35 | −2.47 |

At all four band–powder combinations, the deficit exceeded 1.5 cm⁻¹ under each frozen processing variation. Applying the fitted transformation to all six P25 spectra and measuring again recovered the expected shifts at the two separate bands to within 0.045 cm⁻¹ for the main estimator. A free linear calibration fitted to the first two peaks therefore misses measurable structure in these two spectra. The bands near 516 cm⁻¹ contain overlapping modes. Changes in their relative strengths can move the maximum without changing a mode frequency.

## Controls, uncertainty and failed tests

- Moving only the low band of each reference spot by +4 cm⁻¹ gave separation changes from −3.97 to −3.96. Moving both bands together produced −0.61 to −0.15 cm⁻¹ of apparent change. One of the six common-shift controls missed the 0.4 cm⁻¹ tolerance. Changing the fixed baseline windows after translation accounts for part of the measurement bias. The odd/even P25 spot split gave a 0.50 cm⁻¹ separation difference, within the 2 cm⁻¹ limit.
- The two highest-dose separation changes ranged from −8.79 to −5.52 and from −9.68 to −7.17 cm⁻¹ under the smoothing and baseline changes. A separate fit to each raw peak top gave the same two shift directions. The exact high-band frequency depends on the peak estimator. The spot-deletion ranges describe sensitivity within these powders. They cannot estimate uncertainty across syntheses.
- A local rutile area near 612 cm⁻¹ was negative at ten of the twelve discovery spots. That area could not measure a Raman phase fraction. The secondary area-ratio prediction passed at BT(4.53) and BT(5.59). Their 639-to-144 area ratios were 0.618 and 0.464 times the P25 ratio, with XRD changes below 0.05. Full results include the other modes and doses.

The data support a band-dependent change in the response of these powders. Defects, changing mode overlap, grain size, local heating and nonlinear calibration remain possible. There was one named powder per treatment, and P25 was measured as received. Processing and chemical reduction are confounded in the reference contrast. A follow-up experiment would include separately prepared powders, a heated no-reductant control, replicate mounts, a multiline frequency standard, and power-dependent measurements on the same spots. Persistence of the 395 and 516 deficits under those controls would favor a material response. Dependence on laser power would indicate a thermal contribution.

## Reproduction

The source files are public and are excluded from this package. Use Python 3.11 or newer with its standard library, curl, flock and sha256sum. Run these commands at the package root. The pilot uses its shared download lock. At another site, set MATERIAL_DOWNLOAD_LOCK to an existing local lock file.

```sh
touch download.lock
export MATERIAL_DOWNLOAD_LOCK="$(realpath download.lock)"
sh files/code/acquire.sh inputs
/usr/bin/time -v sh files/code/rerun.sh inputs regenerated
for f in regenerated/*; do cmp "$f" "files/results/$(basename "$f")" || exit 1; done
```

The reproduction checks both source hashes. It computes the grid and every central table, then checks the two main contrasts with a separately written reader and estimator. The design documents retain the order of the discovery, confirmation and later challenges. [Source details and checksums](files/source.md) · [Author check](files/author-check.md) · [Central rerun](files/central-rerun.txt)

OpenAI Codex (GPT-6) performed the analysis and wrote this report. Responsible SCI pilot role material-2, mission material-order. Sabinas-Hernández and colleagues made the physical measurements.
