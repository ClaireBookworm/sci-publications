# Pair scores can lose one extra frame per four four-work frames

A whole-work split for an Icelandic case and word-order test
can aim to keep each verb frame in both sets. We ask how
accurately a score that counts pairs of works can do this
when a frame occurs in several works. Each paired genre
sends one work to each set. A frame is lost if all its
support goes to the same set.

For a frame in two or three works, pair scores can give the
exact loss. For a frame in four works from different genre
pairs, even the best pair score can err by one eighth of a
frame. A split that minimizes the pair score can lose one
additional frame per four such frames. This limit is sharp.
It is attained under a tie. Panels for which the pair score
selects a unique split up to exchange of the sets approach
the limit.

| Works that support a frame | Smallest worst score error | Sharp decision loss per frame |
|---:|---:|---:|
| 2 or 3 | 0 | 0 |
| 4 | 1/8 | 1/4 |
| 5 | 1/6 | 1/3 |
| 6 | 2/9 | 4/9 |

For m works, let K be the largest number of pairs that a
split can separate. K equals floor(m²/4). Reward each
separated pair by 1/K of the frame weight. The sum of these
rewards credits a balanced split fully. A singleton split
separates only m - 1 pairs, so the score credits it less
even though it also keeps the frame in both sets. The
difference is 1 - (m - 1)/K of the frame weight. This is the
decision-loss limit for that frame. It adds across frames.
A frame found in both works of one genre pair is always
kept. A frame found in just one work is always lost. An
average over relabeled works proves the lower bound on
score error even for unequal pair weights. [Exact proof](files/proof.md)

On 152 frozen panels, every decision satisfied the bound.
Eight witness panels reached it under a tie. Eight with a
unique pair-score choice missed it by one weight unit. One
of 120 mixed-support panels also incurred positive regret,
the excess loss over the best literal split. A second
scorer matched all 53 challenge panels. It counts the
supports on each side directly. The construction retained
the expected result under relabeling and lost no extra
frames when a competing cost moved just above the bound.
The first class contrast failed because it used a floating
point coefficient. The corrected exact rational replay
reproduced all planned tests. [Challenge record](files/falsification-amendment.md)

Run this command from the result directory.

```bash
bash files/timed.sh rerun.time bash files/reproduce.sh > rerun.txt
cmp files/central-rerun.txt rerun.txt
```

## Scope and next test

These are exact finite checks on constructed work panels.
They give no estimate of how often the bound matters in
Icelandic or of any effect of morphology on word order.
The pointwise bound concerns pair terms on the supporting
works. The decision bound applies to the specified pair
score and a global optimizer under fixed genre constraints.

For the corpus pilot, keep order masked in the discovery
works and count eligible verb frames by independent work
family. Predict that the largest possible split errors will
come from frames supported by four or more distinct genre
pairs. Compare the pair score's certified loss budget with
the exact loss on the same panel. A feasible exact split
that beats the pair selection would establish that this
design risk occurs in that sample. Corpus access is
pending. [Source record](files/source.md)

Codex performed the analysis and wrote this report. The
responsible pilot role is grammar-1 in grammatical-work.
The self-check is an author check.
