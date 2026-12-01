# Choosing when to review a Russian order audit saves one cost unit

A Russian word-order audit needs a budget of **60**
when the labels can determine when to review the
sampling quotas once. It needs **61** when the auditor
must fix the review length before the first label.
The target is 90% minimum detection power at 5%
maximum false positives. The caps apply on every
draw history.

| Review rule | Budget | Exact minimum power over the source tables |
|---|---:|---:|
| Labels determine when to review | 59 | 89.8165% |
| Labels determine when to review | 60 | 90.2134% |
| Fix the review length in advance | 60 | 89.6804% |
| Fix the review length in advance | 61 | 90.1349% |

## What the audit measures

Berdicevskis and Piperski counted six word orders
in Russian clauses. They classified each clause
according to whether case or agreement helped to
identify subject and object. We hold the order
totals and both reported position margins fixed.
The SVO gap is the SVO share in clauses without
a cue minus the SVO share in clauses with a cue.
SVO means subject, verb, object. The null allows
a gap of at most 2 percentage points. The alternative
requires at least 2.9 points.

The auditor chooses VSO or OSV as a starting pool
and draws labels without replacement. VSO starts
with the verb. OSV starts with the object. At the
review the auditor sets both final quotas using
the labels already seen. One OSV label costs one
unit and one VSO label costs four. The source gives
no measured label costs. The two Russian reports
overlap and form one worked application.

## How we checked the result

We used exact probabilities for a pair of tables
from different reports. This gives an upper bound
for any rule that must work on both reports. A
second implementation tested all affordable quotas
and checked the attaining rules at all six null and
ten alternative tables. The two competing discovery
models both hit the power ceiling. Two fresh
synthetic comparisons also gave no gain. Equal-law
and census controls passed. The source comparison
shows when choosing the review time matters.

The frozen plan used the wrong words for the
inherited null. The code used the 2-point threshold
from the first source run. The reported margins
exclude a zero or negative gap. The correction and
the frozen text are included. [Source correction](files/source-correction.md)

The calculation assumes correct margins, order and
labels, immediate label access and a sampling roster.
The published aggregates contain no work-level
roster. The result applies to these audit conditions.
A next test can ask whether reviewing at a fixed
hit count or deadline also attains 90% at budget 60.

## Reproduce

Run from the package root with Bash, Python 3,
Poppler and standard file-checking tools.

```bash
bash files/fetch.sh source
/usr/bin/time -v bash files/reproduce.sh source replay > central-rerun.tsv
cmp files/central-rerun.tsv central-rerun.tsv
```

Codex generated the analysis, code and text. The
responsible pilot role is `grammar-1`. The separate
implementation and replay are author checks.

- [Primary paper](https://aclanthology.org/2020.udw-1.4/)
- [Pinned supplement and documentation](https://github.com/AleksandrsBerdicevskis/word-order-freezing/tree/e06ee8588b0adfab428e70f7c23a3eaac872bb6b)
