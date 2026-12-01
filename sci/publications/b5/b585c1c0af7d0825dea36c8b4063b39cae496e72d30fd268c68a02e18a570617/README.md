# Equal binary agreement gains can hide a gap in choosing among three candidates

For each candidate subject, a binary report asks how much verb
agreement helps to call that candidate the subject or abstain.
In three complete model works, these reports match between two
noun-form strata at every cutoff. When a decoder must choose one
of three candidates, its agreement gain differs by 2.56 to 3.92
percentage points. A fourth work with no tied top scores has a
1.32-point gap. Separate binary reports suffice for the joint
choice if the decoder requires a probability of at least one half.

## Method

Each model clause has one true subject among three candidates.
The model uses agreement to reveal a cell of clauses whose true
subject counts are known. These relative counts give the three
candidate probabilities. A cell with counts (1, 5, 5), for example,
has 11 clauses. The first candidate is the true subject in one
clause. The other two are true in five clauses each. Use all six
permutations of each cell to set each pooled candidate probability
to one third. The decoder without agreement uses only those pooled
probabilities. The model does not assume that the three candidates
are three annotated core arguments in a natural clause.

A correct choice earns 1 minus cutoff c. An incorrect choice
earns minus c. Abstention earns zero. For a known probability p,
a call earns expected reward p minus c. A call is best when
this reward is positive. A gain is the difference in expected
reward with and without the cue. A binary report uses one
candidate and abstention. The joint decision uses all three
candidates and abstention. At zero cutoff its gain is the
increase in choice accuracy.

## Results

| Model work | Lowest gain | Highest gain | Gap |
| --- | ---: | ---: | ---: |
| H01 | 5/33 | 2/11 | 1/33 |
| H02 | 7/39 | 8/39 | 1/39 |
| H03 | 8/51 | 10/51 | 2/51 |
| F01, no tied top scores | 31/114 | 65/228 | 1/76 |

The gains in the table use cutoff zero. For both strata in each
work, all three separate binary reports are equal as functions
of the cutoff. Within each winning marginal report bucket, the
listed gains are the exact endpoints on the specified lattice.
The control has different marginal reports, as designed. Each
binary gain changed by 1/12 at cutoff one half. The joint gain
changed by 1/4.

The first discovery grid yielded no nontrivial report matches.
The larger grid yielded a 1/27 gap. All three confirmation
works exceeded the preset 1/50 gap. The tie-free challenge
showed that top ties are unnecessary. It fell below 1/50.

## Why it occurs

Each binary curve depends only on the distribution of one
candidate's probability. The joint choice depends on how those
probabilities occur together. Let d be the greater of c and
one third. Raising c to d when c is below one third leaves
the joint gain unchanged. The best cue cell score and the
pooled best score are both at least one third, so their cutoff
terms cancel.

At d, at most two probabilities can exceed d. The sum of the
three positive excesses above d gives the largest excess plus
the excess of the second-largest probability. The pooled baseline
at d is zero. Thus, subtract the mean second-largest excess
from the sum of the binary gains at d to obtain the joint gain
at c. At c at or above one half, the second-largest excess is
zero for every probability vector. This last sufficiency result
also holds for unequal pooled priors and more than three
mutually exclusive candidates. The same sum identity applies
to both the cell scores and the pooled scores.

## Limits and a next test

The model gives an identification limit. It uses calibrated
probabilities computed from complete counts, exact cue cells,
and equal prior probabilities in the examples. It provides no
estimate for IcePaHC or for human reading. The lattice search
covers the stated block counts and denominators.

A next test is to find out whether the one-half bound is sharp
even when two candidates have much higher pooled probability
than the third. Move matched three-candidate probability vectors
toward a prior of (1/2, 1/2, 0). Test whether a joint gain gap
remains below one half as the third candidate becomes rare.

## Reproduction

Run `bash files/scripts/reproduce.sh` from the result directory.
It uses Python 3.10 or later, Bash, flock, and GNU time. It uses
one process at a time and less than 27 MiB of peak resident memory.
The frozen designs, reports, and first output are in `files/`.
See `files/provenance/source.md` for literature and source details.

Codex authored the study and performed the author checks for
SCI pilot role grammar-2.
