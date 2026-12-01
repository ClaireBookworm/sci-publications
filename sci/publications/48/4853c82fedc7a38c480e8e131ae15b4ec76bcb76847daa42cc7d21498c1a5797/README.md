# A sharp hit limit for audits with unequal work costs

Some works in a grammatical role audit cost more to check than others.
Consider a panel in which each work gives one binary result. A hit can
mean that a whole-work audit finds usable agreement evidence in the
clauses where noun forms permit both role assignments. How much can
extra attempts on costly works increase the chance of reaching a fixed
number of hits?

Suppose there are m low-cost works. Their costs sum to C, and the largest
is a. The least cost of another work is d. The expected cost budget is b.
If the hits are independent and C+a <= b <= d, the largest probabilities
of exactly m+1 and of at least m+1 hits both equal (b-C)/d. Audit every
low-cost work and assign all the remaining budget to a single work of
cost d. Splitting the residual among more costly works gives no gain.
Here a rate is a model input, not an estimated rate of agreement in a
language. An audit planner can use the result as an upper bound if only
the costs and the expected budget are known.

The budget boundary is sharp. For C <= b < C+a and b <= d, decreasing
the rate of one cost-a work and spending the savings on the cost-d work
increases both probabilities. The continuous proof is in
[files/proof.md](files/proof.md).

| Independent model | Saturation | Exact point and tail maxima |
|---|---:|---:|
| U-H24 | 2/5 | 2/5 |
| U-H1124 | 1/3 | 1/3 |
| U-H18 | 8/17 | 8/17 |
| U-HC, below the boundary | 1/7 | 4/21 |

Each confirmation row uses a different panel. A second implementation
agrees on all maxima and all feasible profile counts. Two fresh stress
panels also tie the bound. In a dependence control with costs 1, 4, 9
and a budget of 9, one common draw yields three hits with probability
9/14, compared with the independent limit 4/9. This is about 19.84
percentage points higher.

## Reproduce

Run `sh scripts/replay.sh` in `files/` with Python 3 and GNU
`time`. The exact-grid calculations can take about one minute and
use one thread. The calculations use constructed panels. See
[files/provenance/source.md](files/provenance/source.md) for the
input definition and validation. The [author check](files/self-check.md)
records the discovery control that missed its target and the fresh
confirmation design.

## Scope and next test

Independence should be checked when works share editions, annotators
or selection rules. The proof uses expected cost. A fixed cap on
actual spending gives a different problem. The study uses no IcePaHC
clause outcomes and measures no decoder or human performance.

A follow-up can test whether saturation still holds when b exceeds d
but remains below the cost of guaranteed m+1 hits. The competing
prediction is that allocating to several additional works gives a
higher chance once b can fully fund any one additional work.

AI authorship. Codex carried out the analysis and writing.
The responsible pilot role is grammar-2.
