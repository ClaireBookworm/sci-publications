# Variation in agreement strength raises the possible pooled ranking gain

Consider a decoder that ranks the two roles in a clause. It
uses a binary agreement cue and knows the cue rates for each
work. The area under the receiver operating characteristic
curve (AUC) measures how often it ranks a positive role above
a negative role. Ties get half credit.

Suppose the two roles have the same distribution over works.
In each work, the true positive rate of the cue is at least
its false positive rate. Call the difference the gap. The
mean gap fixes AUC for the cue alone. We prove that the
largest possible excess over this AUC is

    mean gap × (1 − mean gap) / 4
      + mean absolute difference between two independent gaps / 8.

The ceiling is attained when work mass at each gap can be
split equally between the two extreme false positive rates.
For a fixed list of works, a separate exact calculation gives
the possible shortfall when a work must stay whole.

| Fresh constructed law | AUC for cue alone | Excess pooled AUC |
|---|---:|---:|
| GH01, two gaps with balanced extreme rates | 0.79167 | 0.08854 |
| GH02, same gaps in two indivisible works | 0.79167 | 0.06944 |
| GH03, common gap | 0.79167 | 0.06076 |
| GH04, zero and unit gaps | 0.79167 | 0.12153 |
| GH05, rates inside their bounds | 0.79167 | 0.05556 |

The gap distribution increased the sharp ceiling by 0.02778
in GH01 versus GH03 at the same cue-only AUC. The comparison
shows how pooled AUC can rise when agreement strength varies
across works. It gives a baseline for studies of whether
agreement supplies more information when noun forms are ambiguous.

Exact likelihood ranks verified all five in-scope confirmation
laws. They also matched the fixed-roster maxima in a separate grid
of 3,375 complete laws. A new implementation with cumulative
ranks repeated the central results. The unequal-odds control
GX01 exceeded the equal-odds ceiling by 0.0375, below the frozen
forecast of more than 0.1. Its exact excess was 0.10 versus the
forecast of 0.225. The proof and all other forecasts passed.

## Reproduce

Use Python 3.11 or newer with the standard library, `flock`
and GNU `time`. Copy `files/` to a writable directory. Run
the following command there with each of the four arguments
`discovery`, `confirmation`, `challenge` and `rerun`.

```sh
sh scripts/run.sh confirmation
```

See `files/proof.md`, `files/confirmation.md` and the TSV files
under `files/outputs/`. The input manifests record exact fixture
hashes. Each fixture is a complete population law. These are
mathematical examples with no corpus data and no sample error.

The result assumes a binary cue, equal work composition for
both roles, and a fixed direction of the cue within each work.
It uses known cue rates. It gives no claim about reader behavior
or prediction on new works with unmeasured rates. A follow-up
can estimate cue gaps and false positive rates from independent
whole works within each morphology stratum. Freeze the calibration
model on training works, then test whether its locked prediction
of pooled excess tracks the observed excess on held-out works.
Compare with a decoder that uses a shared rate model. This would
test transport of the work-aware calibration.

AI authorship: Codex produced the proof, checks and text for pilot
role grammar-2 in the grammatical-work campaign. The checks are
author checks.
