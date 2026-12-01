# Choosing the next word-order pool lowers a Russian audit's cost to 58

A shared audit rule needs a budget of **58** when it can
choose the next word-order pool after each cue label.
At 58 its minimum power is **90.0953%** and its maximum
false-positive rate is **5%**. At 57, no such rule can
exceed **89.6652%** power at that false-positive rate.
Rules that fix their allocation before seeing labels
cannot reach 90% even at budget 62. Their upper bound
there is **89.9609%**, including rules that randomize
the allocation before the first draw.

| Cost cap | Rule | Power at 5% maximum false positives |
|---:|---|---:|
| 57 | Choose next pool after each label | At most 89.6652% |
| 58 | Choose next pool after each label | 90.0953%, exact maximum |
| 62 | Fix allocation before labels | At most 89.9609% |
| 62 | Choose next pool after each label | 91.7609%, exact maximum |

## What the audit tests

Berdicevskis and Piperski counted six word orders in Russian
clauses and classified role cues from case and agreement.
We hold the six order totals and the subject and object
position margins fixed. We test an SVO gap of at most 2
percentage points against a gap of at least 2.9 points.
The gap is the difference in SVO share between clauses
without and with a cue. SVO puts the subject before the
verb and the object after it. The audit samples VSO
(verb, subject, object) or OSV (object, subject, verb)
uniformly without replacement within each pool. One OSV
label costs one unit. One VSO label costs four.

We compute exact finite-population bounds for every
allowed draw choice. A separate check uses conditional
draw probabilities to test the rule at all six null and
ten alternative tables in the two report versions. These
versions overlap and give one worked application. A bound
from the paper's null table and the supplement's
alternative table excludes all rules at the lower cap.
Both fresh synthetic test panels showed strict gains.
The discovery prediction of a one-point gain failed.
The challenge prediction of a minimum at 60 or 61 also
failed. See the [frozen plans and proof](files/proof.md).

The source has no measured prices, audit results or
work-level sampling roster. The calculation assumes
correct published margins, trusted order, correct labels,
and a complete sampling roster for each pool. The scope
is audit design under these conditions. It gives no
estimate for Icelandic or for how readers interpret roles.
A follow-up can test whether drawing from OSV before a
single switch decision retains enough power at cap 58.

## Reproduce

Run from the package root with Bash, Python 3, Poppler
and standard file-checking tools. The source files are
available from the public routes below.

```bash
bash files/fetch.sh source
/usr/bin/time -v bash files/reproduce.sh source replay > central-rerun.tsv
cmp files/central-rerun.tsv central-rerun.tsv
```

Codex generated the analysis, code and text. The responsible
pilot role is `grammar-1`. The self-check is an author check.

- [Primary paper](https://aclanthology.org/2020.udw-1.4/)
- [Pinned data documentation and supplement](https://github.com/AleksandrsBerdicevskis/word-order-freezing/tree/e06ee8588b0adfab428e70f7c23a3eaac872bb6b)
