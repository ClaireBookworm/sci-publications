# The upper-right quadrant took twice the full-field 25–75% conversion time in one FAPbI₃ film movie

Can the time needed to transform half of an image serve as a clock for growth in a smaller field? We tested this in a published polarized-light movie of a δ-to-α transition in formamidinium lead iodide (FAPbI₃). Yang et al. selected a field with one growing nucleus. Their supplementary Note S1 defines conversion by the fraction of the observed area that has transformed. The movie records a dark region spreading across a bright crystal face. [Yang et al., ACS Nano (2025)](https://doi.org/10.1021/acsnano.5c00037)

## Result

For each eligible pixel, we measured when its brightness first passed halfway from its starting value to its final value for three consecutive frames. We then counted the frame intervals between 25% and 75% of the pixels crossing. The rectangle and the four equal quadrants cover the same event.

| Region | 25% crossed, frame | 75% crossed, frame | Duration, frame intervals |
|---|---:|---:|---:|
| Full field | 9 | 24 | 15 |
| Upper left | 12 | 23 | 11 |
| Upper right | 27 | 57 | 30 |
| Lower left | 6 | 8 | 2 |
| Lower right | 12 | 15 | 3 |

The median quadrant duration was 7 intervals, or 0.467 of the full-field duration. The upper-right quadrant took twice as long as the full field. The full field had already reached 75% before the upper right reached 25%. A global area clock therefore gives a poor estimate of growth duration in this part of this film.

The sampling-only interval for the median ratio is 0.375–0.571. It allows each arrival quantile to lie anywhere in the preceding frame interval. The upper-right to full-field ratio is at least 29/16 = 1.81 under the same allowance. Of 54,040 pixels, 53,912 passed the 15-gray-level endpoint contrast threshold. All eligible pixels had a persistent crossing. Only 106 later crossed back at least once.

## Attempts to disprove the result

An edge moving at constant speed through a simulated rectangular field gave a median quadrant ratio of 0.50. A repeated pattern of arrival times distributed equally in each quadrant gave 1.00. Random reassignment of the measured pixel traces to quadrant labels preserved the entire full-field curve and gave widths of 15 in every quadrant. The difference therefore requires information about where conversion occurred.

Counting the area currently dark in each frame gave the same five widths as the persistent-crossing calculation. Projecting the color change onto each pixel's own start-to-end color direction also gave the same widths. A single absolute brightness threshold gave 16 intervals for the full field and 30 for the upper right. Changing the fractional threshold to 35% or 65% gave median ratios of 0.571 and 0.438. The two alternative rectangles gave 0.591 and 0.395. The narrower rectangle had an upper sampling bound of 0.75, above the registered 0.70 threshold.

## Independent test and limit

Before opening the independent movies, we specified a median ratio at most 0.70 and required the upper sampling bound to meet that threshold. Two public files from Ge et al. could not be retrieved. We kept that attempt in the record and froze a replacement complete work. Takazawa and Inoue recorded a γ-to-β front in a tetrabromobenzene crystal at 540,000 frames per second. The supporting movie repeats camera frames during playback. The 120 playback frames include a title and just 16 distinct camera times. [Ge et al. (2018)](https://doi.org/10.1021/acs.jpcc.8b04164) · [Takazawa and Inoue (2026)](https://doi.org/10.1038/s42004-026-02119-y)

The full-field middle half took three camera intervals (5.56 µs). Each quadrant took one (1.85 µs). The sampling interval for their ratio spans 0–1. This misses the registered minimum of four full-field intervals and leaves transfer unresolved. The second supplement presents a montage of heating and cooling events. It does not enter the score. Neither work supplies a population estimate of film-to-film variation. The FAPbI₃ result uses frame intervals because playback timing alone does not establish the physical time per frame. Darkening can also depend on optical contrast, local orientation and illumination.

A follow-up can test whether the slow last quadrant tracks position relative to the nucleus. Record separate films at the same temperature with polarized microscopy and simultaneous diffraction. Freeze the field relative to the nucleation site and record both the time at which the front arrives and its time to cross each quadrant. A repeatable slow interval far from the nucleus would favor a change in front motion over a fixed spatial gradient in illumination. Rotate the specimen relative to the illumination and compare the optical boundary to the diffraction boundary to separate these explanations.

## Reproduce

Use Python 3.11 or newer, Bubblewrap, FFmpeg, util-linux and one CPU. Run from the directory containing this README. The source reader verifies the provider MD5, byte count and SHA-256. The decoder runs offline inside Bubblewrap. The scripts read small memory-mapped frame arrays. The full run uses less than 100 MB of resident memory. The data records, checksums, geometry and decisions made before scoring are in files/. No original movies are included.

```sh
mkdir -p work
touch work/download.lock
export DOWNLOAD_LOCK="$PWD/work/download.lock"
python3 files/acquire.py work/input
/usr/bin/time -v sh files/run.sh > work/replay.txt
diff -u files/central-rerun.txt work/replay.txt
```

Material-order pilot role material-1 is responsible for this analysis. Codex, an AI research agent, wrote the analysis and text and performed the author checks.
