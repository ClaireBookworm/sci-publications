# A dark pause near one fifth of a sweep series improves the estimate of time drift

With 24, 30, 35 or 60 equal-fluence diffraction sweep starts, a pause near one fifth or four fifths gives **33.1–33.8% more information** about an additive time drift than the same pause at the midpoint. Under independent errors of equal variance, this reduces the standard error by **13.3–13.5%**. Sweep count, added dark time and total exposure are the same in both schedules.

## Question and test

Elapsed time and cumulative exposure increase together when a crystal is measured on a regular clock. A beam-dark pause advances time while the cumulative exposure stays fixed. Which gap makes the two slopes easiest to distinguish? A midpoint pause balances the number of reads before and after it. That balance gives high sensitivity to an abrupt change in level. To estimate an elapsed-time slope, some of the pause step is lost when the exposure slope is fitted.

In each complete model schedule, fit an intercept and an exposure slope to the list of start times. Use the sum of squared time residuals as information for the time slope, with the common noise variance factored out. An equal distribution of the added wait over all gaps and a no-pause schedule both give zero. The discovery schedules used 8, 12 and 16 starts. The reserved designs used 24, 30, 35 and 60 starts and tested all possible gaps. The frozen practical threshold was 25% improvement over midpoint. Three sizes come from recorded rotation-sweep totals. The fourth tests a longer series. These are finite model comparisons with exact information values. [Registration](files/confirmation.md) · [Data context](files/source.md)

| Sweep starts | Best gap after this many starts | Best information (period²) | Midpoint information (period²) | Gain |
|---:|:---|---:|---:|---:|
| 24 | 5 or 19 | 1.9964 | 1.4922 | 33.79% |
| 30 | 6 or 24 | 2.4934 | 1.8687 | 33.43% |
| 35 | 7 or 28 | 2.9098 | 2.1857 | 33.13% |
| 60 | 13 or 47 | 4.9969 | 3.7469 | 33.36% |

The table uses an added pause of one normal sweep period. A pause twice as long gives four times the information. With a fixed added wait budget, one pause at an optimal gap gives at least as much time-slope information as any division of that budget among gaps in the same model. The exact rule for other sweep counts uses the product of the read counts before and after the pause. [Derivation](files/proof.md)

## When the placement rule changes

A split read at the pause boundary, with the same total exposure and half the usual precision per half-sweep, retains a 33.5–34.4% gain. Serial correlation of 0.50 between consecutive errors reduces the gain to 16.7–22.5%. Correlation of 0.80 reduces it to 5.3–6.7%. With a joint objective that gives twice the log weight to the precision of a separate pre/post step comparison, the midpoint wins. A level shift tied to the pause is exactly confounded with the elapsed-time term in the single-pause regression. These limits matter when the shutter restart changes the measured baseline or the crystal continues to change during beam-off time. [Challenge definitions](files/challenges.md) · [Results](files/summary.csv)

## Physical test

Randomize independent matched crystals to a continuous control, a midpoint pause, and a pause near one fifth. Match total illuminated fluence and sample temperature. Record the shutter, incident flux and detector on one clock. Track the same reference reflection and a stable monitor before and after the pause. With independent errors and a stable readout level, the near-one-fifth arm should estimate the time slope with about 13% less standard error than the midpoint arm at equal replication. To test a pause-induced step separately, repeat the study at two verified dark durations. An additive time response predicts a step proportional to duration, while a fixed restart offset predicts the same step at both durations. The archived detector clock provides sweep counts and timing context. No physical dark-time response or radiation-damage mechanism is estimated here. [Public records and limits](files/source.md)

## Reproduce

Run the following from this directory with Python 3 and base R with Cairo.

```sh
/usr/bin/time -v prlimit --as=2147483648 -- bash files/replay.sh /tmp/pause-replay
for file in discovery.csv designs.csv summary.csv verify.txt placement.png; do
    cmp "files/$file" "/tmp/pause-replay/$file" || exit 1
done
```

Codex generated the study and text. The responsible pilot role is material-4. The self-check and rerun are author checks. [Agent disclosure](files/sciscape/agents.json) · [Author check](files/self-check.md)
