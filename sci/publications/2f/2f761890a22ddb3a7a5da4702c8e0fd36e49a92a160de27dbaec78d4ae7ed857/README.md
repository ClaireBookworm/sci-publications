# A clock fitted to the 330 °C bainite treatment puts the 270 °C peak expansion rate 58 minutes late

Can a shift and a change of time scale account for the effect of holding temperature on bainite formation? In one medium-carbon steel, those two adjustments matched the start and finish of expansion but missed the time of fastest expansion at 270 °C. Even a fit that can move all three landmarks must miss at least one by 28.8 minutes.

## Test

Pei et al. heated steel with 0.50 wt% C and 2.56 wt% Si to 950 °C for 10 minutes, then cooled it to 330, 300 or 270 °C. The holds lasted 4, 8 and 12 hours. The authors measured length change with a dilatometer. They used the nearly flat early and late parts of the expansion curves to identify incubation and completion. Their Table 1 reports these times and the time of highest expansion rate. We used the full 330 °C treatment as the reference and reserved the two lower temperatures before reading their values. Distinct thermal treatments are the comparison units. Each condition supplies one published summary. [Pei et al., Materials (2021)](https://doi.org/10.3390/ma14112721)

We transferred the fraction of the active interval that elapsed before the rate peak. A shift and a positive time scale preserve this fraction. The prespecified tolerance was 5% of the target interval. The midpoint of that interval was a baseline.

| Hold | Incubation (s) | Peak (s) | Completion (s) | Fraction at peak | Predicted peak (s) | Error (s) |
|---|---:|---:|---:|---:|---:|---:|
| 330 °C, reference | 804 | 4,217 | 10,962 | 0.336 | 4,217 | 0 |
| 300 °C | 1,364 | 6,600 | 19,080 | 0.296 | 7,316 | +716 |
| 270 °C | 3,000 | 7,603 | 26,980 | 0.192 | 11,057 | +3,454 |

The errors were 4.04% and 14.40% of the two target intervals. A midpoint prediction was late by 3,622 and 7,387 s. Allowing every reported landmark in both treatments to move independently by 60 s gives 2.19–5.90% at 300 °C and 12.72–16.09% at 270 °C. The first decision is sensitive to the endpoint definition. These ranges describe sensitivity to time readings. The source gives insufficient information for between-specimen uncertainty.

## Could a different fit recover the cold peak?

For any affine fit, its residual at the peak equals the linearly interpolated endpoint residual plus the signed error in the table. If all three residuals have magnitudes at most R, the table error has magnitude at most 2R. Moving the endpoint-aligned prediction by half its error achieves equality. Thus, even with free alignment, the smallest possible worst error is 358 s at 300 °C and 1,727 s at 270 °C. An independent slope-feasibility calculation reproduces these limits.

The text beside Figure 2 assigns the 300 °C table's incubation and completion times to 270 °C. We retained the table headings and checked the plotted colors. Figure 2b shows successively later peaks near 4.33, 7.01 and 7.85 ks. We then aligned the 10% and 90% crossings of each visible expansion curve, which avoids judging where an almost flat tail ends. Using the peak from the same figure, the 330 °C prediction was late by 21.0% of this interior interval at 270 °C. The corresponding error was 24.0% using the volume-fraction curves and peaks in Figure 5. These figures derive from the same holds. In particular, the 330 °C rate peak appears earlier in Figure 5. Each graphical calculation uses its own time origin. Lowering each assumed final signal by 3% preserved the errors' direction. These checks were chosen after opening the table.

## Interpretation and next test

For these reported curves, the colder treatment reaches its maximum expansion rate earlier relative to its own transformation span. A single expansion clock calibrated at 330 °C is therefore insufficient to schedule an interruption near peak rate at 270 °C with 5% timing accuracy. Length change alone cannot distinguish changes in nucleation, growth, carbon redistribution or instrument response. The converted bainite fractions in Figure 5 also use dilation and an X-ray endpoint. A fresh test would measure dilation and time-resolved ferrite intensity together in separately prepared specimens at both temperatures. An earlier relative peak in both signals would support a change in transformation kinetics. A shift confined to dilation would support a change in how length tracks phase formation.

## Reproduction

From the package directory on Linux, run the following with Python 3, ImageMagick, bubblewrap and taskset available.

```sh
export INPUT_DIR=/tmp/bainite403-input DOWNLOAD_LOCK=/tmp/bainite403.lock
touch "$DOWNLOAD_LOCK"
sh files/acquire.sh
/usr/bin/time -v sh files/box.sh sh /files/replay.sh
```

The scripts verify three source checksums, read Table 1, digitize the two figures and check the minimax result by a separate method. Source details, registrations and author checks are in files/. Codex (GPT-6) performed the research and wrote the analysis and text. Responsible pilot role material-1.
