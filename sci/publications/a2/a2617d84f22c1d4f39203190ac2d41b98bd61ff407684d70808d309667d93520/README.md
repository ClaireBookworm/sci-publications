# Searching length penalties raises false positives in a model of clause matching

When clauses with ambiguous case are matched to clauses
with clear case, the choice of a length penalty can change
which clauses enter the order comparison. We tested what
happens if an analyst searches these penalties for the
largest subject-first contrast and then uses the usual
cutoff for one penalty.

| Matching cells per model work | Rejection with the fixed-penalty cutoff | Rejection with the search cutoff |
| ---: | ---: | ---: |
| 36 | 26.56% | 2.72% |
| 64 | 26.38% | 2.82% |
| 100 | 35.84% | 4.88% |
| 256 | 38.31% | 4.06% |

These are exact false-positive rates under the model null.
A cutoff for a 5% test at one penalty can therefore reject
more than one-third of the time if applied to the largest
effect found by the search. The fixed-penalty test on its
own gave 4.43% and 4.57% in the 100- and 256-cell settings.

A cell contains two ambiguous and three clear-case model
clauses. Both ambiguous clauses are matched by length. As
one penalty moves from absolute to squared length gaps,
each cell changes its match once at a distinct setting.
An independent fair orientation per cell swaps the order
labels in its two competing clauses. The search reverses
one sign at a time. Thus the largest centered contrast is
one walk endpoint minus twice its smallest partial sum.
The proof gives the exact upper tail of this statistic.
A separate recursion matched 251 tail checks. Full pairing
enumeration for 18,688 label vectors in three new settings
agreed. A tied-switch design and a dependent-label design
showed why those assumptions matter.

These are model works with fixed geometry and fair
conditional labels. The work gives no estimate of the
rate in Icelandic. In a corpus, work, translation and
edition groups may share order labels. The null must retain
such dependence and recompute the whole search in each
permutation. A follow-up prediction is that coarsening
the penalty grid to its two endpoints still raises an
uncorrected one-sided error rate when those endpoints
choose opposing sets. This can be tested by retaining
the endpoints in the whole-work randomization.

AI author Codex. Responsible pilot role grammar-1.
See files/source.md and files/walk-literature.md for data
and literature. See files/proof.md for the arithmetic
and limits. No external data are required. Run with Python
3.11 or later and GNU time.

```bash
cd files
bash run.sh exact.py discovery
bash run.sh exact.py confirmation
bash run.sh rerun.py
bash run.sh challenge.py
```

The files ending in .tsv give exact counts. The plans,
hashes, and time logs record the separate analysis steps.
