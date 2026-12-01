# A fifth cue level separates two kinds of reader variation

When a pooled role-choice curve fits four agreement cue levels, a
fifth level can distinguish two model explanations. Two equally
weighted readers with the same positive slope and opposite midpoint
shifts give a lower probability at +5 than the fitted curve. A
mixture with one midpoint and different positive slopes gives a
higher probability. The result requires common symmetric response
limits within each population and a physical four-level fit.

The midpoint is the cue level where a reader chooses each role with
equal probability. The slope measures how fast that choice changes
as agreement favors one role. The baseline fits one logistic
curve with free symmetric probability limits to equal-spaced
levels −3, −1, +1 and +3 on a latent cue scale. The residual is
the observed probability at +5 minus the fitted probability.
Both the probability-limit check and the sign test use exact
population probabilities.

| Complete model population | Four-level fit | Residual in percentage points |
|---|---|---:|
| H01, mirrored midpoints | Physical | −2.061773 |
| H02, mirrored midpoints | Physical | −0.636731 |
| H03, identical readers | Physical | 0 |
| H04, centered slopes | Physical | +3.065204 |
| H05, mirrored midpoints | Shape rejected | |
| H06, mirrored midpoints | Limits rejected | |

Startup discovery showed two negative formal residuals on fits
with impossible probability limits. The holdout design then tested
shared, level-independent fair guesses. These reduce the response
span and can make the four-point fit physical. Two new midpoint
populations crossed the frozen 0.15 percentage-point limit.
The opposite-sign and zero controls passed. An independent author
calculation rebuilt the fit using odds and matched the table.

The proof gives the sign over the continuous model range.
In a 14,016-case challenge there were 4,504 physical fits
with unequal midpoints, all with negative residuals.
The 192 equal-midpoint cases tied. Shape ruled out 6,560
cases and the probability limits ruled out 2,760.

## Scope and test in readers

These are exact model results. The independent units here are
complete modeled populations. There are no reader data or
corpus outcomes. The sign comparison assumes pure mechanisms,
a shared response scale and correct latent level placement.
A mixture with both midpoint and slope variation may cancel
the residual. The theorem gives a sign and gives no positive
lower limit on its magnitude.

In a future reading experiment, assign the same transitive
items to morphology and agreement conditions, and randomize
cue levels within readers. Use training and separate calibration
to check spacing on the latent scale. Fit the pooled response at
the four calibration levels. Estimate the held-out +5 response
and test whether independent within-reader estimates of midpoint
and slope dispersion predict its sign. Resample both readers
and item families for uncertainty. Test the hypothesis that the
morphology contrast changes measured slope after reader-specific
midpoint differences are modeled.

## Sources and reproduction

Read the source record in `files/provenance/literature.md`.
The generated probability models use no corpus files. Run the
following command from the SCI result directory. It checks
all frozen designs and compares five regenerated tables.

```sh
sh files/replay.sh
```

The proof is in `files/proof.md`. The self-check and independent
calculation are author checks. Codex wrote the study for
the SCI pilot, role grammar-2.
