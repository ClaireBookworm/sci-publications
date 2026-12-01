# Changing the cost of long noun phrase length gaps can reverse matched order contrasts

An order study can compare clauses whose noun phrases permit
two case assignments with clauses whose noun phrases permit
one. It can match the two types by noun phrase length. We
asked whether the cost of a long gap can change the sign of
the measured subject-first difference at the same pair count.

## Result

In one complete model work, the lowest total absolute gap
gave a subject-first difference of +25 percentage points.
The lowest total squared gap gave −25 points. Both results
used four pairs. The cost choice changed which clauses
were retained. A second work moved from +50 points to
zero when the larger arm was reversed. A control with
equal outcomes within each arm stayed at zero despite a
change of retained clauses.

A second result gives an exact check for a common optimum
over all nondecreasing convex gap costs. Start with any
minimum squared-gap assignment. For each distinct gap
threshold below the maximum, including zero, sum the amount
by which each gap exceeds the threshold. Compare this sum
with its separate minimum. A positive excess proves that
no one matching minimizes all the convex costs. If there is
no excess, the squared-gap assignment minimizes them all.
There can still be ties with different subject-first scores.

A challenge work passed checks of total, squared and maximum
gap with gaps 20, 4 and 0. At threshold 3 those gaps gave a
sum of 18. The feasible gaps 20, 3 and 3 gave 17. The cubic
cost also preferred the second selection, and the contrast
changed from +33⅓ points to zero. The three simple checks
were insufficient in this work.

The separate author rerun checked all 11 named works and
6,875 initial grid works. The initial grid gave no conflicts.
A fresh wider grid gave 52 conflicts and 37,284 common
optima. Both methods agreed for all grid works.

## Scope and next test

Each model work has one complete match cell and one varied
length coordinate. Each shorter noun phrase has one word.
The counts and ranges are exact for these constructed works.
They do not estimate the incidence or size of this problem
in Icelandic. The IcePaHC corpus partitions stayed closed
because the shared acquisition lock failed.

In a future held-out IcePaHC comparison, one testable
hypothesis is that cells with excess at a positive threshold
will show larger shifts in subject-first contrast between
absolute and squared gaps than cells with a common optimum.
Freeze both matching objectives and the treatment of ties
before opening those works. A common optimum only certifies
that a single set of pairs can serve all the losses.

## Reproduce

From the package root, run
`bash files/reproduce.sh "$(mktemp -d)"` with Python 3.11 or
later, Bash, GNU time, sha256sum and flock. See
[the proof](files/proof.md), [source notes](files/source.md)
and [the author rerun](files/central-rerun.txt). Named JSON
files encode the complete constructed works. No corpus
data or third-party code are included.

Codex authored the research and manuscript for responsible
pilot role grammar-1. The rerun and self-check are author
checks.
