# A diffraction change in amorphous ice was concentrated in the first of three melts

Does a second or third melt repeat the change that follows the first melt of vapor-deposited ice? An equal change after each pulse would give three similar steps. A change specific to the first melt would give a large first step and small later steps in that direction. This distinction matters when a single diffraction measure is used to track the history of a glass.

We learned the direction of the first change from 16 fresh films measured on 24 February 2022. We kept all seven settings on the next day for the test. Each of the 127 held films was measured cold before heating and after each of three melts. The starting thickness was nominally 263 nm. A separate experiment gave a test of the first step in 69 nominally 100 nm films. Full methods, checksums, source credits and data links are in files/source.md.

## What the measurements showed

Each row gives medians within a complete held setting. The last column counts individual films in which both later changes along the first-melt direction were smaller than half their own first change in magnitude. A unit step corresponds to moving by the discovery template itself.

| Setting | Films | First step | Second step | Third step | Both small |
|---|---:|---:|---:|---:|---:|
| S1 | 15 | 0.248 | −0.045 | +0.014 | 6/15 |
| S2 | 19 | 1.221 | +0.012 | −0.142 | 19/19 |
| S3 | 15 | 1.311 | +0.039 | −0.085 | 15/15 |
| S4 | 31 | 1.350 | +0.009 | +0.081 | 31/31 |
| S5 | 17 | 1.275 | −0.043 | +0.052 | 17/17 |
| S6 | 10 | 1.195 | −0.098 | −0.065 | 10/10 |
| S7 | 20 | 1.084 | −0.053 | −0.064 | 20/20 |

Six settings passed the predeclared first-step control of 0.30 units. In those six, all 112 films passed the individual half-size check. Taking absolute changes before computing each setting median gave later changes of 6.4–13.4% of the first. Measuring the length of the entire change in the same diffraction band gave 51.9–64.8%. In the weak setting those lengths were 93–94%. The first-melt score therefore gives a useful measure of one part of the film history. Other changes remain visible in the cold spectra.

Discovery also suggested that repeated melting might undo at least 25% of the projected first change. We predicted this in five or more held settings. None reached 25%. The combined return ranged from −3.0% to +12.8% over all seven. Negative return means further motion in the first direction. Omitting one film at a time gave a total range of −3.2% to +21.5%. The separate December experiment gave a positive first change in all 69 eligible films. Setting medians were 1.82, 2.21 and 2.12 discovery units. This checks the direction of the first change on a third acquisition day. The December films had one melt each.

## Measurement and challenges

We interpolated the cold structure profiles on 61 points between 2.65 and 3.85 inverse angstroms. We subtracted each profile's mean and divided by its standard deviation. At each point we took the median first change among the discovery films. We projected each paired change onto this fixed template and divided by the template's squared length. Zero is the baseline for a stable score. Within each setting the combined return is the negative median paired change from the first to the third endpoint divided by the median first step. The rows describe films nested in settings on one confirmation day. We report setting and deletion ranges for that day.

All 127 held films had four eligible cold spectra. Restricting the range to 2.75–3.75 inverse angstroms kept every setting below 25% return. Using the corrected profiles on their original scale put S1 just above 25%. Using standardized integrated intensity before background correction gave returns above 25% in five settings. The return estimate depends on the source background treatment. The change in the entire corrected band includes measurement noise.

A rigid shift of the momentum axis can mimic part of the signal. Allowing shifts up to ±0.12 inverse angstroms left 55–64% of the original root-mean-square difference at the median in the six settings with a clear first step. The best median shifts were +0.020 to +0.028 inverse angstroms under our convention. Local calibration changes, thinning, deposition between pulses, and pulse order remain possible contributors. These spectra alone cannot identify a unique glass structure or distinguish an irreversible structural change from those effects.

A physical test would compare independently prepared vapor-deposited and previously melted films at matched measured thickness. Measure a diffraction reference and local thickness at each endpoint, randomize the pulse histories across fresh films, and include cold repeated exposures without a melt. If preparation history explains the first-step contrast, a fresh vapor-deposited film should retain the larger step at matched thickness and dose.

## Reproduction

Use Python 3.12, a POSIX shell and curl. From the package root, run the command below in a fresh output directory. Set SCI_DOWNLOAD_LOCK to an existing shared lock file when sharing a cache. For an offline replay append the absolute paths of the verified February and December input directories. The script checks 11 input files and ten derived outputs. The independent calculation checks 381 later-day steps and 69 external steps from intensity, background and momentum. Use Rscript files/plot.R OUTPUT/derived cycles.png to rebuild the figure, replacing OUTPUT with your output directory.

```sh
sh files/replay.sh /tmp/ice-cycle-replay
```

Codex (GPT-6) performed the analysis and wrote this report for SCI pilot role material-1. The self-check is an author check.
