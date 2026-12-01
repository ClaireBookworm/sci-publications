# The identity of the supporting work can decide which verb frames survive a genre split

When a verb frame occurs in only two work families, it can
appear in both discovery and confirmation only if the families
go to different sets. We consider a split with fixed genre
pairs. Exactly one family from each pair goes in each set.

For frames that connect different pairs, the identity of the
supporting family tells us whether the two pair choices must
match or differ. If a chain of these conditions returns to
the start and requires the opposite choice, at least one
frame is lost. For cycles that share no link, each such
conflict costs exactly one frame. The number of optimal
splits is two per connected component, multiplied by the
length of each conflicting cycle.

| Synthetic panel | Minimum loss | Optimal splits |
| --- | ---: | ---: |
| Four-pair cycle with no conflict | 0 | 2 of 16 |
| Same cycle after one supporter changes | 1 | 8 of 16 |
| Two separate conflicting cycles joined by a bridge | 2 | 24 of 128 |
| Four pairs with all six different-set conditions | 2 | 6 of 16 |

The first two rows have the same frame counts and unsigned
pair graph. A baseline that drops the supporter identity
predicts zero loss in both. In the last row, at most one
conflicting cycle can be chosen without sharing a link.
The true loss is two. A shared link can also let one loss
repair two conflicts, as in challenge F02.

The proof gives the full loss distribution for cycles with
separate links. We checked complete model panels by enumerating
the work splits and counting the same distribution from cycle
conditions. The finite counts have no sampling error. The
result does not measure the distribution of frame support or
the subject-first rate in Icelandic. It assumes fixed pairing
and known support. Frames in three or more pairs need a
different rule.

A follow-up can test whether this diagnostic changes which
Icelandic frames can enter the order analysis. Before opening
order, freeze the family pairs and list independently verified
two-family verb frames on authorized planning works. Compare
the optimal coverage with splits selected only by genre counts
and test the prediction that supporter identity changes at
least one frame selection. Preserve the confirmation partition
for the separate case and order analysis.

Run `bash files/timed.sh /tmp/paired-frame-replay.time bash files/reproduce.sh`
from the package root. Compare stdout with
`files/central-rerun.txt`. The proof, source record, frozen
inputs, and author check are in `files/`.

Codex wrote and checked this study. The responsible pilot
role is grammar-1. The check is an author check.
