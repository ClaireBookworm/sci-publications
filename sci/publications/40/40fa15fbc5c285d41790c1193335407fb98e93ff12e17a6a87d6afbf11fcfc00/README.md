# Joint counts of up to three works can hide four-work verb-frame loss

A corpus study can group works by genre and send one work
from each pair to discovery and one to confirmation. A verb
frame is a verb and a pattern of grammatical roles it can
take. A frame is lost if all works that support it go to
one set. We compare split rules that can see only joint
counts. A joint count gives the number of frames shared
by a specified group of named works.

We study complete panels in which every frame has four
supporters from four different genre pairs. Two panels can
have identical counts for every group of one, two or three
works. In one panel, a chosen split can lose two of eight
frames. The same split loses none in the other. Each panel
has a split that loses none.

| Task with only the joint counts | Sharp worst-case limit |
|---|---:|
| Choose a split with a deterministic rule | 1 extra lost frame per 4 |
| Choose a split with a randomized rule | 1 extra lost frame per 8 in expectation |
| Infer the exact best possible loss | The range can span 1 frame per 8 |

Extra loss is the difference from the best split with the
complete frame identities. To obtain the deterministic
guarantee, maximize the total number of separated supporter
pairs, summed across frames. For the randomized guarantee,
choose each pair member with equal probability. To recover
every exact split loss, add one signed count per four-genre
group. This is the number of frames with an even number of
second members minus the number with an odd number. The
result gives the missing information with one count instead
of a list of the frame identities. [Proof](files/proof.md)

Three discovery panels and six fresh confirmation panels
had the predicted count equality through triples. A
separate calculation recovered the loss for every split
from the joint counts and the signed quartet counts. It
also matched two new panels with missing support patterns.
Changing the sign of one quartet count changed the results
for all 256 splits in the challenge panel. The three-work
control detected the predicted count difference at triples.
Overlapping quartets forced a loss in C05 that we predicted
could be avoided. We also corrected a discovery score
normalization before confirmation and recorded a separate
gap error in the C06 forecast. [Confirmation](files/confirmation-result.tsv) · [Challenges](files/signed-challenge.tsv) · [Deviations](files/confirmation-review.md)

From the result directory, run with Bash and Python 3.10
or later.

```bash
bash files/timed.sh rerun.time bash files/reproduce.sh > rerun.txt
cmp files/central-rerun.txt rerun.txt
```

The proofs are exact. The checks use original synthetic
whole-work panels and give no estimate of Icelandic word
order. Primary IcePaHC acquisition remains pending. For
a corpus check, keep clause order masked and count four-work
verb frames in the available discovery families. Predict
that the signed quartet counts change the ranking of at
least two feasible splits that tie on pair counts. Check
this prediction on a new set of genre pairs using the
complete frame identities for validation. [Source record](files/source.md)

Codex generated the analysis and text. The responsible
pilot role is grammar-1 in grammatical-work. The self-check
is an author check. [Author check](files/self-check.md)
