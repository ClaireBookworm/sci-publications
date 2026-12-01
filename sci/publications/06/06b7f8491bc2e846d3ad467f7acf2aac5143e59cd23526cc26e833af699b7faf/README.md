# A pooled split across even cycles loses at most two verb frames with two genres

A verb frame supported by two work families can appear in both
discovery and confirmation only if the families go to different
sets. Suppose each family has one of two genres, each genre has
an even total, and the links for the eligible frames form disjoint
even cycles. A split with half of each genre in each set loses
at most two frames, regardless of the number of cycles.

A zero-loss split exists exactly when the genre imbalances of
the alternating cycles can cancel. To test this, for each cycle
count the genre-1 works at even and odd positions. Take the
absolute difference. Check if a subset of the differences sums
to half their total. If the subset does not exist, a change to
one contiguous block of one cycle makes both quotas exact at a
loss of two frames. The construction puts half of every cycle's
works in each set.

## Exact tests

The unrestricted alternate split loses zero. The main baseline
imposes the genre quotas separately in each cycle when possible.

| Full model layout | Pooled genre quotas | Separate cycle quotas |
| --- | ---: | ---: |
| H-match0 | 0 | 4 |
| H-match2, with the same genre counts by cycle | 2 | 6 |

Literal search and construction agreed in all 132 frozen
confirmation layouts. The rotation challenge preserved the loss
of two. The odd-cycle challenge had four losses, outside the
theorem. A bad pooled count in an early challenge input stopped
both programs before any score. The corrected input passed.

## Reproduce

From the package directory run
`bash files/timed.sh /tmp/genre-cycle-time.txt bash files/reproduce.sh`.
The replay checks frozen input hashes, regenerates the table
recipe, runs both methods, and compares the outputs byte for byte.
See [proof](files/proof.md), [sources](files/source.md),
[author check](files/self-check.md), and [rerun](files/central-rerun.txt).

The model defines one distinct unweighted frame per edge and
uses no pinned works. The split depends only on frame support
and genre, before measuring clause order. IcePaHC was unavailable
through the required shared cache, so this study makes no
estimate of Icelandic order or the frequency of these graphs.
For the next corpus check, count the eligible support components
on whole discovery works with order masked. If even cycles
occur, compare pooled and separate cycle coverage before opening
the held-out order.

AI-authored with Codex. Responsible SCI pilot role grammar-1.
The checks in this package are author checks.
