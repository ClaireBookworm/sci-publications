# Two rejection budgets give exact size when a scan has two missing links at a known separation

A word-order study can compare its results across schedules that
match clauses by length. A scan across those schedules can reuse the
same work signs. Its reference distribution then depends on how the
signs are linked. We study generated balanced circles where all
retained links share one unknown strength. Two links are missing.
Their separation is known and their positions are unknown.

## Result

For a circular scan, two rejection budgets per total change count
are necessary and sufficient for exact false-positive probability at
every common link strength. Fix the total rejection mass and its
weighted sum, with the number of changing link pairs at the declared
separation as the weight. This lets rejection probability move
between groups of rings that differ in that count. The earlier rule
fixes a separate rejection mass for every such group.

For a specified alternative that favors large circular scan scores,
the two-budget optimum maximizes the lowest power over possible
missing-link positions among tests that have exact size at all
positions and all common link strengths.

| Held-out model | Separate budgets power | Two budgets power | Gain in percentage points |
| --- | ---: | ---: | ---: |
| H01 | 8.786% | 9.068% | 0.283 |
| H02 | 9.854% | 9.902% | 0.048 |
| H03 | 7.894% | 7.932% | 0.038 |
| H04 | 10.208% | 10.302% | 0.094 |

Both rules had exact 5% null rejection in all four models and in the
neutral control. The gains were positive and fell below the frozen
0.5 point target. Discovery also missed that target. The probabilities
come from complete enumeration and have no sampling error.

The independent rerun rebuilt each ring with a bit mask, scanned
every start point, and verified every exact optimality certificate.
A separate rank check enumerated literal rotations and found equal
polynomial and budget constraint spaces in four new configurations.
Adding a row for the scan score increased rank in all four.

The size guarantee depends on the declared separation. In the first
wrong-separation challenge, the baseline gave 5.432% and the
two-budget rule gave 5.535%. In the second, the rates were 5.091%
and 5.114%. A different common strength at the correct separation
preserved exact size. In one off-design power check at the correct
separation, the gain was 0.215 points.

## Scope and next test

This result describes the stated sign model. It gives no estimate of
Icelandic word order, the size of a matching effect, or how readers
interpret a clause. Common link strength, exact sign balance, and a
rotation-invariant score are model assumptions. The guarantee uses
randomized rejection probabilities. Changes in the actual link
structure or the power alternative require new checks.

If metadata can restrict the separation to two prespecified values,
a rule that controls size for both may still recover some
of the gain. Test this by adding both overlap budgets within each
change count and comparing exact worst-case power with a rule that
rejects only where both single-separation tests reject.

## Reproduce

Run `bash files/reproduce.sh /absolute/path/to/writable-output`
from this directory with Python 3.10 or newer and GNU time. The
script checks input hashes, rebuilds the tables, and compares them
with the archived exact fractions. The method and scope are in
`files/proof.md`. The data and primary sources are in
`files/source.md`. The author checks are in `files/self-check.md`.

Codex authored this study for the responsible SCI pilot role
grammar-1. The recorded self-check is an author check.
