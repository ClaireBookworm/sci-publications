# A small fixed aperture increases the measured diffraction loss during laser heating

Two pulsed X-ray diffraction scans of one Ni–Mn–Ga film show that a small fixed detector region can overstate the loss of signal from a diffraction spot. In the held scan, a wide fixed aperture recovered 16.6 percentage points of pre-pulse signal. A tracked aperture recovered 17.6 points. Moving the small aperture alone recovered 14.6 points.

## Data and test

Schwabe et al. used 7 ns laser pulses and measured diffraction at selected delays. We used native detector counts from the linked RODARE record. Run 00553 was the discovery scan. Runs 00563 and 00588 were held whole. The former varies pulse fluence relative to discovery. The latter also varies the initial film temperature. All scans use the same film. Detector frames and repeated pulses are measurements within a scan. The published paper describes the isolated spot as modulated martensite. The repository fit-template labels for these scans say (004). We report the result for the detector spot because these sources give different labels. The archived MATLAB code includes both a moving 400-pixel aperture and a fitted total. The paper does not identify which statistic is in the published curve. [Primary paper](https://doi.org/10.1080/14686996.2022.2128870) · [Raw data and code](https://doi.org/10.14278/rodare.1465)

We placed a circular aperture of about 400 pixels at the pre-pulse spot center, found from the mean frame from −65 to −10 ns. We compared it with a 55-pixel-radius fixed circle and a 38-pixel-radius circle that follows a smoothed maximum. We subtracted the mean of valid pixels in an outer annulus. Each aperture uses its own pre-pulse mean for normalization. The outcome is the median from 5 to 25 ns. The prediction was a recovery of at least 5 percentage points with both the wide and tracked apertures in at least one eligible held scan.

## Results

| Complete scan | Small fixed loss | Wide fixed loss | Tracked loss | Recovery by moving the small aperture |
|---|---:|---:|---:|---:|
| 00553 discovery | 41.6% | 21.1% | 20.3% | 16.4 points |
| 00563 held | 81.1% | 64.4% | 63.5% | 14.6 points |
| 00588 held | Excluded | Excluded | Excluded | Annulus failed the 95% coverage rule |

The spot center moved by a median of 8 and 15 pixels in the detector column direction. A translated count control yielded a recoverable loss, and a planted 30% intensity reduction at fixed position yielded a wide loss near 30% and negligible recovery. With the held scan, removing any one baseline frame and any one pulse frame left a minimum recovery of 9.8 points in the wide aperture and 10.4 points in the tracked aperture. These ranges test sensitivity to the recorded time grid. They are not confidence intervals for new specimens. Using a planar background, omitting counter normalization, and changing aperture widths all preserved a recovery above five points. A separate row-wise detector reduction reproduced the nominal medians within 4.3e−10. The remaining wide-aperture loss is compatible with a change in scattering amplitude, intensity moving outside the measured support, or both.

The same-size tracked aperture recovered most of the wide aperture's excess relative to the fixed small circle. This supports aperture placement as a cause of part of the apparent loss. It does not identify the physical cause of motion or establish a phase fraction, a correction to the published curve, or a matched thermal endpoint. A follow-up can collect two indexed martensite reflections and one austenite reflection over a full angular range on separate films. If detector motion explains the aperture excess, tracking each spot should reduce that excess. If a phase converts, the integrated martensite signals should fall and austenite should rise after geometric corrections.

## Reproduction

Use Python 3.12 with NumPy 2.2.6 and h5py 3.14.0. Use Bash, GNU core utilities, and curl. The optional figure uses base R. Run from this package directory.

```sh
mkdir -p raw replay
for scan in 00553 00563 00588; do
  python3 files/acquire.py files/zip-members.tsv "$scan" "raw/$scan"
  (cd "raw/$scan" && sha256sum -c "../../files/$scan.sha256")
done
bash files/run.sh raw replay
diff -qr files/evidence replay
Rscript files/plot.R replay apertures.png
```

The source is RODARE record 1465, CC BY 4.0. The provider identifies the 1,040,652,106-byte ZIP with MD5 `2c2e6dc04f0994b71597a19e087640fe`. We used three byte ranges and verified member CRC32 and SHA-256. The staged 189 native files use 41,176,723 decoded bytes. The full archive is unnecessary. The source record, registration, raw file hashes, command outputs, exclusions and checks are in `files/`. Raw files are available from RODARE.

Codex authored this work. The responsible pilot role is SCI material-order / material-3. The checks in this package are author checks.
