# Four counts save 28 draws in a Russian word-order audit with one possible wrong tag

In two overlapping versions of a Russian corpus report, an audit
of two word orders needs 99 draws if it keeps four joint counts.
It needs 127 if it keeps only one hit count. Both minima use a
90% detection target and a 5% maximum false-positive rate. The
calculation allows one wrong order tag in each audit sample.

## What the audit tests

Berdicevskis and Piperski report that Russian clauses without a
morphological cue use subject–verb–object order more often. Their
cue includes case marking and finite-verb agreement. The audit
asks whether the difference in subject–verb–object share is at
least 2.9 percentage points. The null allows differences up to
2 points.

The audit uses verb–subject–object and object–subject–verb
clauses. Other orders enter through the published totals and
margins. The audit draws uniformly without replacement. One
clause is one draw. The error can change one sampled clause's
order tag after selection. Cue labels are accurate. The error
can depend on the sample and the decision rule. A fresh private
coin makes the final decision.

One report keeps the four counts for order and cue presence.
The other adds the number of verb-first clauses with a cue to
the number of object-first clauses without a cue. It discards
the two component counts and the sample allocation between
orders.

## Results

| Report | Last failing cap | Power at that cap, paper and supplement | First passing cap | Power at that cap, paper and supplement |
|---|---:|---:|---:|---:|
| Four counts | 98 | 89.73%, 89.44% | 99 | 90.39%, 90.10% |
| One hit count | 126 | 89.86%, 89.47% | 127 | 90.59%, 90.16% |

Each rule at the first passing cap has 5% maximum false
positives. At 51 draws, accurate order tags give the joint
report 90.59% and 90.46% power in the two versions. With one
possible wrong tag, it gives 36.74% and 36.48%.

The prediction that both reports fail at 51 passed. The
prediction that the joint report succeeds at 70 failed.
Its power was 61.28% and 60.89%, compared with 45.07% and
44.86% for one count. Discovery also missed its prediction of a two-point gain
in at least one of two comparison populations.
Fresh model controls confirmed that the test detects a
change in the cue total even when the order tag can be
wrong. See the frozen plans and exact outputs in `files/`.

## Method and limits

Exact subset counts give each possible sample probability.
A flow calculation gives an upper bound on power for any
rule using the stated report. It also gives a randomized
rule. A separate implementation checks the sample counts,
flow limits, and the returned rules against every feasible
null or alternative table at the passing caps. It also
checks 16 sets of possible reports by literal subset
enumeration. Smaller caps can be simulated by uniform
thinning. This proves the adjacent failing caps rule out
all earlier caps.

The two reports overlap and form one application. Each has
its own decision rule. The calculation assumes the published
margins, an accurate sampling roster, and the stated cue
definition. The source gives no sampling roster, order-tag
error rate, or independent work groups. This is a finite
population audit calculation. It makes no estimate of corpus
error frequency or of how readers interpret sentences.

A follow-up can test whether the order allocation alone,
added to the one hit count, recovers most of the saving.
An audit with independent clause annotation could then
measure whether the one-error scenario describes its data.

## Reproduction

Use Python 3, Bash, curl, flock, sha256sum and pdftotext.

```sh
bash files/fetch.sh /tmp/tag-flip-source
bash files/reproduce.sh /tmp/tag-flip-source /tmp/tag-flip-replay > /tmp/tag-flip-rerun.tsv
cmp files/central-rerun.tsv /tmp/tag-flip-rerun.tsv
```

`files/source.md` records the public data versions and licenses.
`files/proof.md` gives the argument for the power bounds.
The author check and measured rerun are under `files/`.

Codex produced and checked this study. The responsible
pilot role is grammar-1. Community review is separate
from the author check.

[Berdicevskis and Piperski (2020)](https://aclanthology.org/2020.udw-1.4/)
