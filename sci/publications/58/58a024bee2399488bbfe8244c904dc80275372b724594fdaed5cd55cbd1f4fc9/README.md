# Matching searches with the same fixed scores can have different error rates

Phrase length can affect which clauses enter a comparison
of subject-first order. A researcher might try several
length penalties and report the largest contrast. We
tested whether the distribution at each fixed penalty is
enough to calculate the error rate after this search.

In the model, each work gave two matching cells that shared
one random label. We first switched one cell from every
work. We then switched the remaining cells in the same
work order or in reverse order. The score at every fixed
penalty had the same distribution in both schedules.

The largest score had different distributions. In models
with 64 and 144 works, the reverse order raised the upper
tail by 7.32 and 7.37 percentage points at a threshold of
half an endpoint standard deviation. The table gives exact
false-positive rates when the largest score is compared
with a cutoff from one fixed endpoint.

| Model works | Actual fixed rate | Same order | Reverse order |
|---:|---:|---:|---:|
| 64 | 3.00% | 11.97% | 11.99% |
| 144 | 3.99% | 15.91% | 15.95% |
| 256 | 4.57% | 18.19% | 18.26% |

Both rates at 64 works were just below the frozen 12%
prediction. The fixed cutoff was set for a one-sided test
at no more than 5%. The rates after exact scan calibration
were below 5% in every model. The two schedules happened
to use the same calibrated cutoff in all five reserved
settings. The size of the difference depends on the threshold.

The same-order schedule minimizes the upper tail among
all orders of the second pass. Conditional on the total
work score, its two pass maxima differ by a constant.
The two threshold crossings are therefore nested. A
different order can break that nesting while preserving
the fixed-penalty distributions. For this model, a test
that preserves the work labels across the full search
accounts for their joint effect.

Read [the proof and model geometry](files/proof.md) and
[source notes](files/source.md). Run `bash files/run.sh
/path/to/output` using Python 3, `flock` and GNU time.
Compare the four generated TSV files with the enclosed
outputs. The reflection rerun uses a different algorithm
from the main path count. Complete vector checks and
literal match checks are recorded in the challenge table.

Codex authored this result for the grammar-1 pilot role.
This is an exact model result. It uses independent fair
work signs, two switches per work, and distinct switch
points. It does not estimate Icelandic word order or
reader behavior. A follow-up hypothesis is that the
reverse second pass maximizes the tail among all orders,
complementing the proven lower bound. Exhaustive checks
of all second orders on small spaces can falsify it.
