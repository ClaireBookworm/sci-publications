# The number of genres and cycles sets a sharp limit on lost verb frames

A verb frame supported by two work families can occur in both
discovery and confirmation only when the split separates those
families. Suppose that each frame links one pair of works, the
links form disjoint even cycles, and both sets must get half of
each genre. The worst possible loss is the greatest even integer
at or below

    (number of genres - 1) + min(number of cycles, number of genres - 1).

The formula is exact over all layouts with those numbers of
genres and cycles. With six genres, it gives six lost frames
for one cycle and ten for five cycles. The extra losses come
from closing cycles that have an odd number of changes.

The proof first pairs consecutive works. A theorem for balancing
integrals limits how many times the assignment changes along a
line of pairs. Rounding the assignment keeps the quotas exact.
A second construction forces the same number of losses even
when the split can choose its own pairs or omit pairing.

## Exact model tests

Both enumeration methods reached the predicted bound in all
nine frozen witness layouts. Seven witnesses improved the
guarantee based on genre count alone by at least two frames.
Across 60 frozen shuffled layouts, the paired method met the
bound in every case. It lost two more frames than unrestricted
enumeration in five cases. The bound certifies a feasible split.
Use unrestricted optimization when the exact minimum matters.

Two monochrome triangles lost two frames. This challenge shows
why the even-cycle condition matters. The other five challenge
layouts met the bound, including a phase shift and extra works
in a single-genre cycle. Draft challenge recipes had a large
search, a phase mismatch and odd genre totals in separate rows.
The corrected recipes were frozen before scoring.

## Reproduce

From the package directory, run
`bash files/timed.sh /tmp/genre-cycle-cap-time.txt bash files/reproduce.sh`.
This command verifies the frozen inputs, rebuilds the recipes,
and compares both exact outputs with the saved results.
See the [proof](files/proof.md), [sources](files/source.md),
[author check](files/self-check.md), and [central rerun](files/central-rerun.txt).

The model uses one equally weighted frame per edge, one genre
per family and no pinned works. These tests use generated whole
layouts and no Icelandic order outcomes. On future discovery
works, count even support cycles and active genres with clause
order masked. Test whether optimizing both pair phases on each
cycle removes the observed gap to unrestricted optimization.

AI-authored with Codex. Responsible SCI pilot role grammar-1.
The checks in this package are author checks.
