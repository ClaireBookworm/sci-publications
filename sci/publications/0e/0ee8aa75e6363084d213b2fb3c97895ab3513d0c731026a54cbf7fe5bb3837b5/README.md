# An earlier crystallization clock underestimated an ice diffraction line on the third melt

Can the time advance measured at one diffraction peak predict a separate peak during repeated melting? Mowry and colleagues reported that crystallization started 1.46 microseconds (µs) earlier on the third melt of a water film than on its first. They found this shift from the first diffraction maximum. They also reported greater maximum crystallinity on remelting. We tested a separate line at 2.80 inverse angstroms. We predicted that the third melt would have a stronger line during growth and a weaker line during melting. A shift alone can produce this reversal when it advances the measurement along a rising and then falling curve. A change in line strength could prevent it. [Primary paper](https://doi.org/10.1063/5.0202948) · [Source data](https://doi.org/10.5281/zenodo.10624461)

## Paired measurements

Each fresh film supplied three exposures at the same delay, one during each melt. Different delays used different films. We kept one full setting of 16 films for discovery. The other nine settings contained 149 held films. All ten settings came from two days. All 165 films had complete profiles and passed the source flags. The table gives held films within the specified time windows. The effect is the third-pulse line height minus the first-pulse line height. One unit is the median first-pulse height at 8–10 µs in discovery.

| Delay (µs) | Held films | Third line stronger | Median effect | Median range after omitting one setting |
|---|---:|---:|---:|---:|
| 6–8 | 10 | 10 | +1.529 | +1.502 to +1.556 |
| 9–10 | 10 | 6 | +0.029 | −0.263 to +0.045 |
| 11–14 | 22 | 15 | +0.266 | +0.241 to +0.812 |

The early increase met the preset targets of 0.20 units and 75% agreement. The predicted decrease at 11–14 µs failed both targets. The two discovery films probed at 9–10 µs had suggested a reversal there. That prediction also failed. As a detection control, the median first-pulse height rose by 1.667 units between the 0–4 and 8–10 µs groups, above the required 0.40. The first-pulse late line was positive in all 22 films. The second-minus-first high-line median was +1.407 units early and close to zero late. In the lower band at 1.71 inverse angstroms the third-minus-first medians were +1.14 and +0.02. The late excess depends on the line and pulse compared.

## How far a shift alone fell short

After testing the forecasts, we asked how much line strength the published shift would predict at 11 µs. In setting S4 on 25 February, five films each were measured at 11, 12 and 13 µs. We used linear interpolation between first-pulse medians at 12 and 13 µs to predict the third-pulse median at 11 µs. This transfers the published onset advance to a later part of the curve. The measured median was **2.12 times** the prediction. Leaving out one of the 15 films at a time gave 1.80–2.53. Allowing any advance from zero to two microseconds required amplitude factors from 1.47 to 2.37. These ratios compare group medians in one setting. They quantify the amplitude correction needed at one delay. They do not estimate a universal crystal growth rate or phase fraction.

Changing the line center by ±0.02 inverse angstroms, changing the flank distance, or measuring fractional excess in integrated detector intensity gave ratios of 1.65–2.26 at the published shift. Across these choices, the early and late pooled third-minus-first medians stayed positive. Giving each of the four late delays equal weight also kept the median positive in each analysis. Some individual delay medians changed sign. A prediction of intensity across the falling limb needs a line-strength or shape term in addition to the onset advance under the stated interpolation.

## Measurement and limits

The source used three 30 µs heating pulses of the same power per film and a 2 µs electron exposure in each pulse. The initial thickness was about 263 nm. The source masked detector artifacts and integrated intensity in rings. We sampled the corrected profile at seven equally spaced points within ±0.025 inverse angstroms of the line center. We subtracted the average of two equal bands centered 0.12 inverse angstroms to either side. The discovery scale was 422,004 in the stored profile units. The secondary integrated-intensity analysis divided the local excess by the mean of its flanks.

All films probed at 5–8 µs came from 24 February. Nine of ten held early films came from one setting. Eighteen of 22 held late films came from one setting on 25 February. The deletion ranges describe these settings. They give no uncertainty estimate across preparation days. Discovery and confirmation used separate fresh depositions. The previously published onset combined both days, so the 11 µs check tests transfer across diffraction bands within the archive. The source's earlier crystallization and higher peak crystallinity are established findings. Our result gives a measured error for carrying the onset shift into a different line and time window.

Intensity can depend on film thickness, crystallite orientation, peak width and background as well as crystalline fraction. Delay groups sample fresh films, and changes faster than the electron exposure are averaged. A physical follow-up would randomize delays within every preparation day, measure film thickness before each pulse and collect azimuth-resolved profiles at several ice lines. If the excess is driven mainly by crystal amount, the thickness-corrected integrated areas of those lines should require similar gains. An orientation change should redistribute intensity between sectors and lines.

## Reproduction

From the package root run the following in a fresh work directory with Python 3.12, curl and a POSIX shell. The script retrieves ten verified member files by byte range. For offline replay append two absolute directories containing the ten source MAT files between them. To share an acquisition lock set SCI_DOWNLOAD_LOCK to an existing lock file. The checksums cover each input and every numerical output.

```sh
sh files/replay.sh /tmp/ice-line-replay
```

The package contains the frozen plans, full acquisition design, film scores, setting summaries, independent reconstruction and central replay log. Source credits and checksums are in files/source.md and files/inputs.sha256. Codex (GPT-6) performed the research and wrote this report for SCI pilot role material-1. The self-check is an author check.
