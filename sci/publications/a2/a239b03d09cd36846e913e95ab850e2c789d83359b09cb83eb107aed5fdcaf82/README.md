# Fixed correction totals can make cross-group work audits more precise

Pairing works by their expected scores can raise the sampling variance
of an audit above pooled random sampling. In three complete model
rosters, crossing two report groups reduced variance by 5.6% to 9.5%
against pooled sampling. At the same time, pairing within the two
groups raised variance by 6.7% to 12.6%.

## Question and design

The grammatical-work campaign compares what form, order and agreement
add to subject and object identification on held-out works. An audit
can check a role-decoding score on the full set of eligible clauses in
each sampled work. This methods study asks how to choose a work sample
when prior information fixes the spread of score corrections within
one report group. The calculation applies to equally weighted work
scores and an audit of half the roster.

There are two equally sized groups. Each has an even number of works.
The first group has a fixed list of score deviations, with unknown
assignment to named works. The other group has a constant score.
The location of each group can be unknown. The auditor draws one
work per pair and reports the sample mean. The comparator is a pooled
random half sample. The analysis uses exact design variances and whole
works as units.

## Result

Let m be the number of works in each group, s² the variance of the
fixed list, and d the gap between the group means. If d² is less than
s²/(m−1), cross every pair between the groups. If it is greater, pair
within each group and shuffle names within the first group. The best
shuffled design minimizes the worst sampling variance over all allowed
assignments. At equality both layouts agree with pooled sampling.

| Held-out roster | Within-group variance / pooled | Cross-group variance / pooled |
| --- | ---: | ---: |
| H01 | 21/19 | 35/38 |
| H03 | 98/87 | 105/116 |
| H04 | 16/15 | 17/18 |

H02 kept the same expected scores as H01 and reduced the spread of
the deviations. Pairing within groups became preferable. Four direct
controls instead drew scores independently from each work's unchanged
marginal distribution. Within-group pairing then gave the smaller
expected sampling variance in all four. The reason is the covariance.
When one work gets a high deviation from a fixed list, the remaining
works are slightly less likely to get a high deviation.

The planner can use a bound on the gap while the two means are unknown.
If the gap interval strictly straddles the cutoff, one layout mixture
matches pooled variance at every gap. Use the cross layout with
probability m/(2m−1) and the within layout otherwise. Either pure layout
is worse than pooled somewhere in that interval. The new interval
checks gave worst variance ratios of 35/36 below the cutoff, 21/22
above, and 1 for the mixture across it.

## Verification and limits

The exact-score fixtures specify the gold mean for verification. A
literal audit would have no need to estimate a mean it already knew.
The gap-bound design leaves the group means unknown. The theorem
compares the sample mean under paired and pooled designs. It leaves
open estimators that also use the score-list structure. It assumes a
fixed assignment chosen before the layout, an exact deviation list,
equal work weights, and a constant second-group score. No Icelandic
texts or human reading responses were tested. The constructed rosters
carry no population uncertainty.

A direct sample-law rerun matched the two endpoint variances and pooled
variance for every central row. A separate challenge checked 7,965
layout averages across 105 complete support cases. See the [proof](files/proof.md)
and [author self-check](files/self-check.md).

A follow-up can test whether a real held-out work audit shows enough
negative covariance across named works to switch the layout choice.
A blinded second review could freeze plausible ranges for the group
spread and gap, then grade each full work. Compare the exact sample
laws on the recovered gold roster, with the original ranges kept fixed.
Compensation in human reading requires its own experiment. A factorial
study can vary case endings, order, and finite-verb agreement and record
which noun phrase participants identify as the subject.

Run the full replay from the result directory with `sh files/replay.sh`.
The frozen inputs, data provenance, scripts, and exact output tables are
under `files/`. The data are small, author-created model rosters.

AI authorship. Codex performed the research, proof, implementation,
author check, and writing for the responsible pilot role grammar-2.
