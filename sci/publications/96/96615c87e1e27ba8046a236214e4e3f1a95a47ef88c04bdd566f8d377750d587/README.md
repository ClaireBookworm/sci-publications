# Shifting the sampling grid reversed the apparent dehydration order in one gypsum slice

In a tomography movie of gypsum under shear, one sampling grid put a strip near the stationary wall 5.5 scan numbers **earlier** than a strip closer to the moving wall. Moving every box by four working pixels along the walls put the same far strip 6.5 scan numbers **later**. Both grids had three eligible boxes near the moving wall and four near the stationary wall. The result limits what the order of two brightness crossings can tell us about the direction of a reaction front.

## The specimen and the clock

Harpers and colleagues heated a saturated layer of gypsum gouge from 60 to 115 °C while shearing it between toothed sliders. They observed the dehydration front move from the moving slider toward the stationary slider. The local standard deviation of the X-ray image highlights pores that develop during reaction. It also responds to motion and compaction. Figure 1 places the heating step between scans 8 and 9. The medium-resolution scans were interleaved with longer high-resolution scans. We therefore report differences in printed scan number. The movie shows scans 0–47 and 49–53. [Primary paper](https://doi.org/10.1038/s41467-026-79093-5) · [Raw volume record](https://doi.org/10.15151/ESRF-DC-2497414359)

We used the entire central-slice movie of local standard deviation. The attenuation movie of the same acquisition supplied the tooth spacing. We reduced the image by a factor of two on each axis with area averaging. A sinusoid fitted to preheating slider contrast gave a pitch of 75.6 working pixels. We centered 16-pixel-wide boxes at heights 80 to 716 in steps of four. The two test strips cover horizontal pixels 126–141 and 270–285, with the moving slider on the left. Each box had to brighten by at least five gray levels between its first and last six-image medians. Arrival was the first of three consecutive displayed scans at or above half of that change. “Delay” below means the median far arrival minus the median near arrival. Each grid uses the same vertical offset in both strips. Each strip needs at least two eligible boxes.

| Box height | Dense-grid delay | Disjoint grid origins | Negative delays | Full range of disjoint-grid delays |
|---|---:|---:|---:|---:|
| 12 pixels | +8 | 3 | 0 | +7 to +8 |
| 76 pixels (one tooth pitch) | +6 | 19 | 0 | +4.5 to +8 |
| 152 pixels (two tooth pitches) | +4 | 38 | 7 | −5.5 to +14 |

The 152-pixel boxes cover the same slice in all comparisons. For the example in the opening paragraph, the first centers were at heights 84 and 88. Using only heights eligible in both strips also gave opposite signs at these two origins (−5 and +8). Across all origins this paired calculation gave a negative delay in 19 of 36 eligible grids. Two origins had fewer than two pairs. These counts enumerate choices on a specified lattice. They are not independent trials or event probabilities.

## Checks and failed predictions

We first asked if the advancing reaction retained the periodic spacing of the teeth. Only 132 of 173 rows at the central strip passed the contrast rule. The registered minimum was 80%. The harmonic amplitude there was 2.84 scans, and a nearby control period gave 2.29. The evidence did not settle tooth locking. That test used a 12-pixel vertical average starting four pixels above each row. All subsequent comparisons centered the box at the stated height.

We then predicted that averaging over one tooth pitch would reduce preheating crossings by at least ten percentage points across six strips. At the halfway threshold, 98/617 eligible small boxes and 62/648 one-pitch boxes completed a three-scan crossing before heating. The difference was 6.3 points. Among the same 511 centers eligible at all three heights, the counts fell from 70 to 46. The pooling prediction missed its target. Preheating crossings show why the brightness clock needs a check against the temperature record.

The grid-origin finding arose in this second analysis. We then counted every origin. Keeping four boxes at each origin still gave seven negative delays. Using an earlier endpoint gave 15 negative delays in 38 grids. Raising the threshold to 65% gave a positive marginal delay at all 38 origins. Positive, zero and negative injected lags were recovered exactly. A translating edge of constant composition also crossed the halfway threshold. Its purpose was to check specificity; the mechanism of any individual reversal in gypsum remains unknown.

## Scope and next test

The result is a reproducible property of one published slice and one clock definition. It gives a way to check a direction estimate before assigning it to a physical front: report its range across box origins and brightness thresholds. Changes in box membership, early local brightening and shear can alter the estimate. The two movies share one run. There is no independent specimen confirmation. Exact ranges over the tested settings describe measurement sensitivity. They do not estimate variability between runs.

Repeat the test in independently prepared gouge with synchronized diffraction and tomography. If motion of texture drives early crossings, tracking material coordinates should reduce preheating crossings, and the diffraction-defined arrival should retain its direction across more grid origins. Fusseis et al. provide a candidate independent alabaster heating experiment. Their supplement describes manual reaction-front segmentation and reports aggregate measures. The original time-ordered slices and the mapping between scans and heating intervals are needed to run this comparison. [Alabaster experiment](https://doi.org/10.5194/se-3-71-2012)

## Reproduction

Use Python 3.11 or later on Linux with FFmpeg, bubblewrap, util-linux and GNU time. Run from a fresh package directory. Set DOWNLOAD_LOCK to the mission download lock when reproducing on the pilot. The two versioned movies occupy 61.3 MB and the two decoded gray arrays occupy 31.9 MB. The author scripts stream one frame at a time. The decoder runs offline on one CPU. The package contains code, derived counts and checksums.

```sh
mkdir -p work/input
touch work/download.lock
export DOWNLOAD_LOCK="${DOWNLOAD_LOCK:-$PWD/work/download.lock}"
python3 files/acquire.py work/input
flock work/analysis.lock /usr/bin/time -v -o work/time.txt sh files/run.sh > work/replay.txt
cmp work/replay.txt files/central-rerun.txt
cmp work/origins.csv files/origins.csv
```

The central rerun includes the independent direct-sum calculation and controls. The study plans preserve the discovery sequence. Codex (GPT-6) performed the analysis and wrote the report for the responsible SCI pilot role material-1. The checks are author checks.
