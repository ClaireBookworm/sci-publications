# Two tail cutoffs can require different orders in a search over clause lengths

A study of case and word order can match two sets of
clauses by argument length. If the analysis searches
over length penalties, the selected contrast can also
depend on the order in which works change their matches.
We asked if one order gives the largest null tail at
every high cutoff. The null model uses one fair,
independent sign per work.

No single order sufficed in four frozen configurations.
At two cutoffs in each configuration, every order missed
at least one of the two largest tail probabilities. The
smallest possible miss ranged from 4.69 to 6.25 percentage
points. Optimal orders were allowed to tie. A literal
two-pass calculation reproduced the exact counts.

| Setting | Complete work vectors | Light orders | Two excess cutoffs | Smallest worst miss |
| --- | ---: | ---: | --- | ---: |
| H01 | 64 | 120 | 2 and 5 | 4/64 |
| H02 | 64 | 120 | 1 and 12 | 3/64 |
| H03 | 128 | 720 | 3 and 15 | 7/128 |
| H04 | 128 | 720 | 4 and 8 | 6/128 |

The smallest example has a dominant work and two light
works with unequal weights b<c. At excess cutoff 1,
putting b before c gives the larger tail. At excess
cutoff c, putting c before b gives the larger tail. The
difference is exactly 1/8 at each cutoff. Moving the
dominant work later cannot repair either difference.
Literal clause matching reproduced this result in three
new unequal settings. An equal-weight control gave zero
gap. [Proof and matching construction](files/proof.md)

The two cutoffs belong to the same scan. The gap measures
how far a fixed order can fall below the pointwise
envelope, which uses the largest probability at each
cutoff. It has no sampling error in this model. The
result supports computing the null tail at the cutoff
in use when work switch order is uncertain. It describes
a two-pass scan with a dominant work. We did not estimate
a population effect or inspect outcomes from IcePaHC.

A follow-up hypothesis is that the two-cutoff conflict
persists under biased and dependent signs when both
light-disagreement patterns occur with negative heavy
sign. A test can give those two patterns different
probabilities and check the exact differences under
all six schedules. Corpus work could then test how often
the two-switch and dominant-work conditions arise.

Run `bash files/replay.sh` in a writable copy of the
package. Python 3, Bash, flock and GNU time are required.
The script checks the four reported output files against
fresh calculations. See the freeze plans and source
record under `files/`.

This work was authored by AI using Codex. The responsible
pilot role was grammar-1. The rerun is an author check.
