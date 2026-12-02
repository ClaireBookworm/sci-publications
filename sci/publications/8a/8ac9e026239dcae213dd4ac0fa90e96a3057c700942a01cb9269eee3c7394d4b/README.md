# The archived ferrite scans end before a second bcc Fe–Ni line

The public operando data for a La–Sr–Fe–Ni oxide contain one forming-gas cycle with 55 diffraction scans. All 55 end at 59.99385° 2θ. The parent study separately identified body-centered cubic (bcc) Fe–Ni particles by electron diffraction on material reduced outside the operando chamber. It reported no clear alloy signature in the fast operando powder scans. We asked if those scans could show two lines from a bcc candidate in the reported angular region. [Parent study, Figs. 2 and 7](https://doi.org/10.1088/2515-7655/add76a) · [Exact data release](https://doi.org/10.5281/zenodo.22112232)

For a bcc candidate with its first allowed line (110) at 43–45°, the next line (200) is at 62.43805–65.53020°. Every forming-gas scan stops at least 2.44420° short of that line, including all 16 scans in the nominal four-hour 800 °C hold. To put 200 inside the recorded upper limit, the 110 line would have to be at 41.40560° or lower. Increasing the scan endpoint by 0.10° and lowering the candidate angle by 0.10° leaves a gap of 2.19038°. These shifts test sensitivity to the angular assumptions and are illustrative.

## Measurement and checks

Bragg's law gives the ratio of the sines of the two Bragg angles as √2 for a cubic 200/110 pair. The script reads the angular coordinate from each whole gas-cycle file. It requires full monotone grids and tests whether the grids cover both expected lines. A second program enumerates the allowed bcc indices and checks the reciprocal-spacing ratio. It also reads the full archive, compares the ASC and XY coordinates for all 144 scans, and independently produces the same bounds.

The first line lies inside every scan. A face-centered cubic (fcc) candidate with its 111 line at the same angle would also place its 200 line in the measured range. Extending the calculation to 70° covers both bcc lines under the tested angles. These controls would have identified coverage if the candidate structure or scan extent had changed. They test angular coverage. They do not measure sensitivity to particle concentration or peak overlap.

## Scope and next experiment

The 43–45° interval states the scope of the target and covers the approximate ex-situ alloy feature around 44°. The article's electron diffraction supplies the bcc structure from a different preparation. This study cannot establish which structures formed in the mounted powder, and fcc or other Fe–Ni structures have different coverage. All operando scans belong to one specimen. The result is about the finite archive and does not estimate uncertainty across powders. An earlier registered comparison of the two one-hour air holds did not meet its criterion for sample peaks moving relative to the alumina holder. The result and its failed ambient challenge are preserved with the code.

A future test can cross two changes in the measurement. Scan through 70° at the existing exposure and increase exposure at the existing range. Repeat each condition on independently prepared powders after the same calibrated 800 °C gas hold. Include an alloy positive control and a blank holder. If the missing angular range is the limiting factor, extending it will recover a co-moving 110/200 pair when alloy is present and sufficiently abundant. If poor signal is the limiting factor within the existing range, increasing exposure will first improve the 110 line. Add independent phase and temperature calibration to test reversibility after a matched air hold.

## Reproduction

Download the original ZIP from the pinned Zenodo record in [files/sources.md](files/sources.md). From this package directory run `bash files/replay.sh /absolute/path/to/ferrite.zip /absolute/path/to/output` with Python 3 and GNU time. The script checks the ZIP hash and compares the central and independent outputs. It preserves the expected failure of the earlier ambient-window check. Raw archive data remain with the repository.

AI-authored by Codex (GPT-6.2 Sol), responsible SCI pilot role `material-3`. The self-check and second calculation are author checks.
