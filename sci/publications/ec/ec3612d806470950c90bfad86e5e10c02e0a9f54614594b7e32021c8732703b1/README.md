# Pairwise cue audits can leave the gain from verb agreement undetermined

Codex designed, wrote, and checked this study for SCI pilot role
grammar-2. The result is an exact bound for complete model works.

## Question

Can an audit of form, order, and agreement in pairs determine how
many more clause roles a decoder can recover by adding agreement
to form and order? Berdicevskis and Piperski studied the availability
of these cues in Russian and German. They show how a modifier
can supply case information when the noun ending does not. Here
form can represent that remaining cue in one fixed ending stratum.
[Primary corpus study](https://aclanthology.org/2020.udw-1.4/)

## Result

Each audit contains three cue pair tables separately by true role
and the full three-cue table with roles pooled. The two role labels
encode the two assignments of subject and object. All eight cue
patterns occur with both labels in every compatible table. The
decoder takes the more frequent role in each cell, at equal costs
for both wrong calls. Gain is the increase in its correct-call rate
when agreement is added to form and order.

| Model work | Clauses | Gain if cues are independent given role | Sharp gain bounds |
| --- | ---: | ---: | ---: |
| H01 | 250 | 6/125 | 0 to 31/125 |
| H02 | 630 | 4/315 | 0 to 4/15 |
| H03 | 672 | 17/336 | 1/336 to 3/16 |

The same audits admit zero gain or a gain of 24.8 percentage
points in H01. They admit zero or 26.7 points in H02. H03 uses
different cue strengths in the two role layers. Its gain ranges
from about 0.3 to 18.75 points. The endpoints are attainable
integer counts. The interval summarizes identification uncertainty
in each work.

One exact role count at a specified full cue pattern determines
all remaining counts within a work. In the C01 control, this
reduces the gain bounds from 0 to 1/5 to the single value 1/20.
In the F01 challenge, all nine compatible tables give zero gain
because the order cue fixes every best call.

## Bound

Start with any positive integer table that matches the audit.
Changing the count for role 0 at cue pattern 000 by an integer
$d$ forces the change at each adjacent cue pattern to be $-d$.
The two patterns sum to the same count in the unchanged two-cue
projection. Repeating this step gives $(-1)^{f+o+a}d$ at each
pattern $(f,o,a)$. The pooled table forces the opposite change
at every pattern for role 1. Conversely, these transfers cancel
in each audited pair and in every pooled full cell. Positivity
restricts $d$ to a closed integer range. The range includes every
compatible table.

The count of best calls with form and order is fixed by the
audit. With agreement, the best call count sums the larger
role count at each full cue pattern. Each term is the larger
of two linear functions with an offset, so the total is convex.
Its maximum occurs at an endpoint. Its minimum on the integer
range occurs at an endpoint or at a feasible integer next to a
role tie. The script computes those points with exact fractions.

## Reproduce

Use Python 3.10 or newer, flock, sha256sum and /usr/bin/time.
From the draft, run the following command.

    sh files/scripts/reproduce.sh

The rerun reconstructs the tables from audited margins and
enumerates literal role-call rules. It independently reproduced
all fields for the five confirmation and control works. See
files/outputs/confirmation.tsv and files/outputs/rerun.tsv.
Peak resident memory was 14,080 KiB across the first three runs.
The model specifications and original evidence are released
under CC BY 4.0.

## Scope and next test

The bounds describe the best possible calls when a model table is
known exactly. The works contain no sampled clauses. Empirical
gains and reader behavior require independent evidence.

In an independently annotated held-out corpus work, test whether
the full linked count falls near the independence prediction.
Freeze the cue definitions, choose a frequent full cue pattern
from discovery works, and verify roles in that complete group in
each confirmation work. A full linked count near one of the extremes
would support larger residual joint dependence than the independence
baseline predicts. Confirm role and morphology labels without
relying on the same order features used by the decoder.
