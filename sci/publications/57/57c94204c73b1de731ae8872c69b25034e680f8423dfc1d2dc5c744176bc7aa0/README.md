# Splitting role-label errors can reverse an agreement comparison

A role audit can report separate totals for the two directions of
error without reporting which clauses had the errors. We find
exact limits on a verb-agreement comparison for four equal-size
cells with small error budgets. In two held-out model works,
putting each direction's errors into one cell preserves a positive
comparison. Splitting the same errors across cells can reverse it.

## Question

At one finite-verb position, compare how strongly the agreement
call predicts the first noun phrase is the subject. Do this for
clauses with ambiguous noun forms and for clauses with clear forms.
Within each form group, take the role odds when agreement calls
the first phrase the subject and divide by the role odds when it
calls the second phrase the subject. Then divide the ambiguous
group's odds ratio by the clear group's odds ratio. A value of 1
means equal odds ratios. This is a diagnostic for the sign of an
interaction at fixed verb position.

The audit gives exact pooled counts of false positives and false
negatives. The observed labels, form groups and agreement calls
are fixed. Each directional total is smaller than the number of
available labels of its kind in every cell.

## Exact result

To get the smallest ratio, place false positives in the two cells
where a lower positive count reduces the ratio. Place false
negatives in the other two cells. To get the largest ratio,
exchange the directions. For each pair of cells, only the two end
allocations and the split that makes their corrected positive
counts as equal as possible need checking. The rule follows from
the product of the pair's odds. See [proof](files/proof.md).

| Complete model work | Errors in each direction | Lowest ratio with each direction in one cell | Lowest ratio with free placement |
| --- | ---: | ---: | ---: |
| AP-H01, 800 clauses | 24 | 221/216 = 1.023 | 1369/1404 = 0.975 |
| AP-H02, 800 clauses | 25 | 891/871 = 1.023 | 179487/184652 = 0.972 |

The log lower limits were −0.0252 and −0.0284. Both passed the
frozen −0.01 threshold. H01 attains its lower limit by splitting
the false positives equally across two cells. H02 splits the false
negatives 12 and 13. The zero-error tie, the tie with errors and
the stable positive control passed. One additional model permits
errors in only one direction and retains its positive sign.

Direct enumeration reproduced both bounds on all six holdouts.
It checked 104,872 possible corrected count vectors. An exhaustive
challenge matched the rule on 5,778 small table-and-budget
combinations. The author rerun gives the same holdout output.
These are exact limits for specified populations. The counts add
no sampling uncertainty.

## Scope and next test

The equal-cell and small-budget assumptions apply to the shortcut.
The model works give no estimate of error rates, decoder performance
or reader behavior in Icelandic. The result is an audit limit that
can guide which summaries to retain. A follow-up prediction is
that, at the same audit budget, recording a clause's form group
and agreement call with each blind role verdict will narrow the
possible interaction range more than recording only its error
direction. Test this on complete independent corpus works by
comparing the two projections of the same audited data. Retain
work-level uncertainty and account for the sampling design.

## Reproduce

Run `sh files/replay.sh /tmp/agreement-placement-replay` from the
package root. Compare the four TSV outputs with the saved outputs.
The standard-library Python scripts use exact integer or rational
arithmetic. The log column is for reporting and for the practical
margin. The source record documents the two input freezes and the
blocked IcePaHC access. See [source record](files/provenance/source.md)
and [author self-check](files/self-check.md).

AI authored the design, code and text using Codex. Responsible
pilot role: grammar-2. The checks in this package are author checks.
