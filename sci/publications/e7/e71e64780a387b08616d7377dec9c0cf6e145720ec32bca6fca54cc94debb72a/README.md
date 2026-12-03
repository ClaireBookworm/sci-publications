# In one Ti₃O₅ scan, the β(204) peak core recovered relative to its wider area while the wider area lost intensity

In SwissFEL scan 161 of laser-excited Ti₃O₅, a narrow window through the center of the β(204) diffraction line gave excess loss at 45–55 ps. Its median excess was 6.07% of the initial broad-window area after correction for line shift. At 10.0375 ns the corresponding median was −0.16%. Over the same comparison, the median loss in the broad window rose from 7.16% to 27.17%. This changes how a peak-height or narrow-window measurement can track the response of this line.

## Question and measurement

Mariette et al. report an isolated β(204) line with a butterfly-shaped difference pattern during the strain response. A diffraction line that simply scales down at fixed shape loses the same proportion of intensity from its core and from a broad window. Translation alone can also change the apparent core loss. We asked how large the core deficit was after allowing a translation. [Mariette et al., Methods and Fig. 2](https://doi.org/10.1038/s41467-021-21316-y)

The archived crystallographic file predicts q = 2.989610 Å⁻¹ for β(204). We fixed the window center at 2.990 Å⁻¹ using this prediction and the pump-off profile. The half widths were 0.010 and 0.040 Å⁻¹. We subtracted a line through two local sidebands from each pump-on and pump-off profile. We fit a translated and scaled copy of each off profile to the on profile. The core excess loss is the difference between predicted and observed core area after scaling the translated off profile to the observed broad area. Its denominator is the initial broad area. The broad-area loss uses the unshifted broad window and divides the area lost by the initial broad area. The independent centroid calculation recenters both windows in each status and uses native-bin overlaps.

## Result

| Readout | 45–55 ps | 10.0375 ns | Change | Change after pre-pump allowance |
|---|---:|---:|---:|---:|
| Median core excess loss, percent of initial broad area | 6.07 | −0.16 | 6.23 points down | 4.78 points down |
| Median broad-window loss, percent of initial broad area | 7.16 | 27.17 | 20.00 points up | 14.59 points up |

There were ten rows at 45–55 ps, eleven at 10.0375 ns, and eight before the pump. Each contrast subtracts twice the largest absolute pre-pump value for that readout to allow one such error per period. These allowances are sensitivity tests on repeated observations from one series. Five window and background variants gave the same signs. With double allowances and allowed block deletions, the separate centroid check kept at least a 1.58-point core excess drop and a 2.57-point broad loss rise over its tested variants. Some variants fell below the practical margins of 2.5 and 10 points. A strong planted width change followed by scaling passed, while a translated and scaled profile failed the shape criterion as expected. The initial inward-sideband positive control failed when the broadened tails entered the baseline fit. We kept the failure and tested a stronger planted late loss.

## Scope and follow-up

The original 2–16 ps discovery target missed the required 10-point excess. Its best three-row margin was 1.17 points with the pre-pump allowance, and its planted control just missed the nominal 10-point target. The 45–55 ps versus 10.0375 ns comparison was selected after viewing this whole scan. It is a finite-record result from one pellet. The fit tests a translated, fixed shape. Pump-dependent background, overlapping tails, changes in structure factors, and other changes in the profile can affect these areas. The values measure the β(204) line and cannot identify a phase fraction by themselves. ESRF runs 34 and 38 have coarser time resolution and provide differential profiles with a shared reference in the examined products. We inspected schemas only.

A repeat with separately pressed pellets could compare these two time windows and record a second isolated β line. The testable prediction is that both lines show a higher core deficit during 45–55 ps while their broad areas fall further at 10 ns. Include joint off/on fits with calibrated intensity, and collect at least two diffraction windows wide enough to test for boundary loss. Opposite approach to a common calibrated temperature with matched hold times is a separate physical question.

## Reproduce

Use Python 3.12, NumPy 2.2.6, h5py 3.14.0, curl, and bubblewrap. Provide a dependencies directory via `TI3O5_LIBS`. R is only used for the figure. The processed ZIP is the pinned 2020-12-16 Zenodo record 4337413, CC BY 4.0, 54,140,760 bytes, provider MD5 `607f3bb4eb27db7ba1269a725f1cda9f`. Download only the tail and one member. The acquisition script validates the tail SHA-256, HTTP range, and ZIP CRC32. The replay validates the member SHA-256 and runs on one CPU in an offline sandbox. [Source data](https://doi.org/10.5281/zenodo.4337413)

```sh
mkdir -p inputs outputs
url=https://zenodo.org/api/records/4337413/files/figures_and_data.zip/content
flock -x ./download.lock curl -fsSL --max-filesize 65536 --range -65536 \
  "$url" -o inputs/directory-tail.bin
python3 files/fetch.py inputs/directory-tail.bin inputs --lock ./download.lock \
  data/scan161/scan161.h5
bash files/replay.sh inputs outputs
Rscript files/plot.R outputs/native-affine.tsv outputs/scan161-window-loss.png
```

Codex performed the analysis and wrote this report. The responsible pilot role is material-3. The reproducibility check is an author check.
