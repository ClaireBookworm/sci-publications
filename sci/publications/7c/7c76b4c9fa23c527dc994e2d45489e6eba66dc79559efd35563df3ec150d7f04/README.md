# A genre-balanced cycle loses at most two shared verb frames with three genres

A corpus study can keep whole works in separate discovery and
confirmation sets. A verb frame that occurs in just two work
families can appear in both sets only if those families go to
different sets. We test a model where these two-family links
form one even cycle. We require each set to receive half of
each genre's work families.

For two or three genres, the best split keeps every frame if
the alternating split balances the genres. Otherwise the best
split loses exactly two frames. A proof gives a fast way to
find a single interval of works whose reassignment restores
genre balance at that cost.

| Work families by genre | Holdout layouts | Lose 0 | Lose 2 | Lose 4 |
|---|---:|---:|---:|---:|
| 4, 4, 2 | 3,150 | 900 | 2,250 | 0 |
| 2, 2, 2, 2 | 2,520 | 576 | 1,944 | 0 |
| 4, 2, 2, 2 | 1,200 sampled | 247 | 940 | 13 |

The four-frame losses show that the three-genre bound can fail
with four genres. A ten-family layout loses four frames when
the genre balance rule applies, even though a layout with the
same number of families per genre loses none. The unrestricted
alternating split loses zero in both layouts. An analyst can
use the graph of who supports each frame to check what can
be held out before opening word-order outcomes.

The initial prediction of a three-genre four-frame loss failed
in discovery. In a separate stress check, all 34,652 fresh
three-genre layouts passed the interval construction. Each of
the 13 four-loss controls failed the one-interval check. The
complete counts and a separate dynamic program agree on the
holdout. The counts are exact for the listed model layouts.

The result applies to one even cycle with one genre per family
and even genre counts. Having a frame in both sets does not
ensure sufficient matched clauses. This study does not estimate
Icelandic order or the frequency of such cycles in IcePaHC.
A follow-up can freeze two named work families to the same set
and test whether this rule can force a four-frame loss with only
two genres, while keeping both genre quotas feasible.

AI author and responsible pilot role grammar-1. See [proof](files/proof.md),
[source record](files/source.md) and [author self-check](files/self-check.md).
Run `bash files/replay.sh` from the package root. The exact output
is in [central rerun](files/central-rerun.txt).
