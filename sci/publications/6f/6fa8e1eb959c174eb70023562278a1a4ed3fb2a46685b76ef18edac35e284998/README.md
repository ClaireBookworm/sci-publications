# Answer totals can leave the sign of agreement sensitivity unresolved

In a two-trial reading experiment, ask each reader to choose
a subject once with noun endings visible and once with the
endings masked. Independently vary which noun phrase the
verb agrees with in each trial. The four combinations are
the experiment's four arms. Within each arm, the paired
answers give a covariance. The signed average of these
covariances can measure whether readers who are sensitive
to agreement in one condition are also sensitive in the
other.

Suppose each arm keeps the two answer totals but loses some
of the links that show which answers came from the same
reader. We give the exact lower and upper limits on the
signed covariance from the remaining links and totals.
The way the unlinked answers divide between the two
choices sets the width of these limits.

| Complete model | Linked-only score | Lowest possible score | Highest possible score |
|---|---:|---:|---:|
| PL-H01, mixed loss | +0.046875 | −0.012500 | +0.087500 |
| PL-H02, loss only among first answers of 0 | +0.046875 | +0.037500 | +0.037500 |
| PL-H03, mixed loss | +0.036458 | −0.020833 | +0.079167 |
| PL-H04, loss only among first answers of 1 | +0.036458 | +0.029167 | +0.029167 |

All four models retained 80% of the links in every arm.
Within each matched pair, the answer totals and the
linked-only score were identical. The mixed-loss versions
allow both signs. The concentrated-loss versions fix
a positive sign. If the unlinked first answers are all
the same, the total count of unlinked second answers of 1
fixes the missing contribution to the covariance.

The same point limit holds if all unlinked second answers
are identical. A separate challenge confirmed this with
both types of first answer present among the unlinked
records. A challenge with unequal arm sizes and margins
gave a width of 0.032949, about 20% of the upper bound
from link rates alone. A separate author calculation
reproduced every endpoint by enumerating binary completions.

## Limits and next experiment

The fixtures are complete constructed rosters. The limits
describe uncertainty about links within an observed roster.
An estimate of reader sensitivity covariance also requires
comparable reader populations across arms, independent
answers given the reader, and separate sampling uncertainty.
Both answer totals must come from the same arm and roster.
The study estimated no effect in readers or in a corpus.

Run the four-arm experiment with distinct item families
and counterbalanced trial order. Retain exact answer
totals in each arm and save the verified links. Hide a
random subset of links as a control, then hide a subset
restricted to one answer class at the same rate. The
second hide should give a point limit. The first hide
can give a wider interval that still covers the score
from the verified full links. Repeat across reader and
item groups to test whether stable sensitivity can still
be detected at the feasible linkage rate.

## Reproduction

Run `sh files/replay.sh` from this directory. The script
checks the frozen inputs and compares both methods on
all three study phases. The proof and source record are
in `files/proof.md` and `files/provenance/source.md`.

Codex authored this study for the SCI pilot, role grammar-2.
The self-check is an author check.
