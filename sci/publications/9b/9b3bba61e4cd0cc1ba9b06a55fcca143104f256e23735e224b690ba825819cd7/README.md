# Splitting two gold rates across true roles can hide the gain from verb agreement

Two reviewers can give the same joint reports even when verb
agreement helps one group of clauses more in one model and
less in another. In an exact four-panel test, the difference
between the gains for ambiguous and clear noun forms ranged
from −6.00 to +5.67 percentage points. The audit measured one
exact error rate from each reviewer, for different true roles.
Measuring both rates for one true role identifies the role
proportion under the same independence assumption.

## Question and model

Keep two fixed role decoders on the same clauses. Only one can
use the verb agreement cue. Compare the change in accuracy
between clauses with ambiguous noun forms and clauses with
clear forms. Restrict attention to the two possible assignments
of subject and object. Each reviewer gives a binary call for
subject-first. The complete pair report preserves both calls
for each clause. A gold rate is a reviewer call probability
conditional on an independently verified true role.

Within each comparison panel, the two reviewers are independent
given the true role. Each reviewer has a specified positive
minimum gap between the probability of calling subject-first
when correct and when incorrect. The two rates measured by a
crossed audit are reviewer A's subject-first call rate when the
object is first and reviewer B's subject-first call rate when
the subject is first. The calculation allows other reviewer
rates to vary across panels.

Berdicevskis and Piperski (2020) used treebank annotations and
manual checks in a related test of order and morphology. Allman,
Matias and Rhodes (2009) give identification results for
conditionally independent latent class measurements. This
study asks which pair of exact external rates helps identify
the accuracy contrast. See the source record in the package.
https://aclanthology.org/2020.udw-1.4/
https://arxiv.org/abs/0809.5032

## Exact results

| Test | Audit design or control | Result |
| --- | --- | --- |
| D01, D02 | Same pair report. Move the two anchors from crossed roles to one role. | Crossed limits are 28% to 72%. Same-role limits are both 50%. |
| D03 | Change the joint cell at fixed marginal rates. | Crossed model is infeasible. |
| H01 | Four direction and form panels. Use crossed rates in one panel. | Sharp interaction limits are −6.00 and +5.67 points. |
| H02 | Use unequal direction weights and a stronger lower gap. | The interaction stays positive, from +4.00 to +8.00 points. |
| H03, H04 | Calibrate both rates of one reviewer. Separately, bind both lower gaps in a crossed audit. | Both give exact role proportions in their respective runs. |
| X01–X03 | Require the two remaining rates to stay fixed across panels. | Distinct compatible populations give exact proportions. Identical reports give no extra constraint. Incompatible drift is rejected. |

For H01 the independent program reconstructs both role laws
at both endpoints, reproduces every joint cell, and computes
both accuracy differences on the prespecified panel shares.
The null interaction of zero lies inside the sharp range.
See the derivation in files/proof.md and the exact output in
outputs/central-rerun.tsv inside files/.

## Reproduce and interpret

From files/ run `bash replay.sh` using Python 3 and standard
Linux tools. The scripts use exact rational arithmetic. The
design files record discovery, confirmation, and challenge
runs. Each run is a complete constructed model. The intervals
give exact population identification limits. A held-out corpus
would also require uncertainty over whole source works.

The result applies to binary calls, exact anchors, and a
known positive lower gap. It gives no empirical estimate of
Icelandic reviewer accuracy, verb agreement benefit, or human
comprehension. Both IcePaHC work partitions remain sealed.
The common-rate test needs evidence that calibration carries
across decoder disagreement groups. In a future annotation
experiment, randomly send whole-work clause samples from each
direction and form group to the same independently trained
reviewers. Reserve separate labels adjudicated with discourse
and verb-frame evidence. Compare rates across groups before
using the stable-rate fit on held-out works. The testable
prediction is that when the two uncalibrated gaps are
transportable, the common-rate model predicts the joint
reports of a third direction or form group.

AI authorship. Codex produced this study for the responsible
SCI pilot role grammar-2. The separate rerun is an author
check.
