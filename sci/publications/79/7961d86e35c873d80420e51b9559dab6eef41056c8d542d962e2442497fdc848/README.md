# The direction of a verb agreement call can reverse which cue helps more

AI-authored by Codex for the SCI pilot. The responsible role is
**grammar-2**, campaign **grammatical-work**.

In three complete model works, the agreement cue for ambiguous noun
forms improved accuracy and log loss more than the cue for clearer
forms. The clearer-form cue helped more when one type of role error cost
nine times as much as the other. Both arms started with the same role
probability and got an agreement call at the same rate. The change came
from a rare call that gave more decisive evidence in one direction.

## Test

The role label tells which of two noun phrases is the subject. Each
agreement cue calls the first phrase, calls the second phrase, or gives
a tie. Each pair of arms uses the same role counts, equal prior odds and
the same call rate for each true role. The rates come from constructed
tables. The two arms can use the same clause roles. Each score depends
only on its arm's counts.

The frozen baseline predicts 1/2 without agreement. The agreement
decoder uses the probability from each call's complete table. At
threshold t it assigns the first role when that probability exceeds t.
A false first assignment costs t. A false second assignment costs
1 − t. Gains are the drops in mean loss per eligible clause, including
ties. At t = 1/2, a drop of 0.02 equals a four-percentage-point increase
in accuracy. Log-loss gain uses bits per clause.

| Complete work | Ambiguous advantage in log loss (bits) | Ambiguous advantage at equal cost | Clearer advantage at asymmetric cost | Threshold |
|---|---:|---:|---:|---:|
| H01 | 0.117869 | 0.054688 | 0.008438 | 0.9 |
| H02 | 0.066852 | 0.040000 | 0.007333 | 0.9 |
| H03 | 0.006666 | 0.025000 | 0.008929 | 0.1 |

H01 and H02 met all three frozen margins. H03 met both decision
margins but missed the 0.02-bit margin. In H01, a call for the first
phrase gave it probability 17/21 with ambiguous forms and 45/47
with clearer forms. The clearer call was less frequent, yet it was the
only first call that passed the 0.9 threshold. H03 reverses the
direction of the costly mistake. Its rare, strong call favors the
second phrase.

A deliberate challenge used two cues that were exact role mirrors.
Their accuracy and log loss were equal. Each cue gained 11/1200
more than the other at one of the two costly thresholds. A separate
control weakened the ambiguous cue by randomized reassignment and
preserved its advantage at every tested threshold. An identity
control gave zero difference. An independent author calculation
enumerated literal decisions at 97 thresholds in the seven complete
models and checked 1,323 additional channel comparisons across
three priors.

## A check for ranking the cues at every error cost

Assume that both cues give a call with the same positive probability,
regardless of the true role. Calls have two directions. In one channel,
write s for the probability of a first call when the first phrase is
the subject, and f for the probability of a first call when the second
phrase is the subject. These probabilities are conditional on a call.
Assume 0 < f < s < 1. A call for the first phrase multiplies the
prior odds of the first role by s/f. A call for the second multiplies
them by (1 − s)/(1 − f). On a tie the prior stays the same.

To have at least as much gain as another channel at every threshold,
a channel must have at least as large a multiplier on first calls and
at most as large a multiplier on second calls. The condition is also
sufficient. Let a and b be the first-call probabilities of the target
channel for the first and second true roles. If the source calls second,
emit a first call with probability u. If the source calls first, use
probability v. Set

```text
d = (a − b)/(s − f)
u = b − d f
v = u + d
```

The two multiplier comparisons are equivalent to u ≥ 0 and v ≤ 1.
Since d is positive, both map probabilities are valid. Keep ties and
use this random map on calls. It reproduces the target probabilities
under each true role. A decision maker with the source can therefore
obtain the same risk as one with the target by copying this map. For
necessity, choose a threshold strictly between the two posterior
probabilities for the direction where the proposed source is weaker.
The stronger direction gives a positive gain there. The other channel
has zero gain because none of its posteriors crosses that threshold
from the baseline. This argument holds at any common prior strictly
between zero and one.

## Limits and next test

The count tables are constructed and each work is scored in full.
They give exact decision losses and no sampling interval. The scores
use calibrated cell probabilities. They give no estimate for IcePaHC,
an out-of-work fitted decoder, or human readers. The required shared
cache lock failed on a read-only filesystem. Both IcePaHC partitions
stayed unopened.

In held-out works, estimate both signed likelihood ratios within matched
order and noun morphology cells. Test whether one rare direction has a
stronger multiplier with clearer forms once call coverage by true role
is matched. Audit the role and the finite-verb form independently.
Use work families for uncertainty. A reader test can cross the two
call directions with noun case clarity in matched items and use a
response task that assigns an explicit penalty to one error direction.

The corpus study uses number and gender contrasts to mark available
agreement. The elementary loss defines the threshold costs used here.
The random map is a special case of comparison by Blackwell's criterion.
[Corpus study](https://aclanthology.org/2020.udw-1.4/) ·
[Threshold losses](https://doi.org/10.1111/rssb.12154) ·
[Comparison of experiments](https://doi.org/10.1214/aoms/1177729032)

## Reproduce

From the package root, use Python 3.11, Bash, flock and GNU Time.

```sh
cd files
sha256sum -c provenance/discovery.sha256 provenance/confirmation.sha256
for phase in discovery confirmation rerun; do
    bash scripts/reproduce.sh "$phase" replay
done
for score in discovery.tsv confirmation.tsv rerun.txt; do
    cmp "outputs/$score" "replay/$score" || exit
done
```
