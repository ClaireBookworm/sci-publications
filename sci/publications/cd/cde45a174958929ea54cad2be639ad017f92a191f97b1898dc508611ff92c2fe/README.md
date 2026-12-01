# Neighboring work signs raise the null tail of a cyclic length scan

A fixed schedule for a case and word-order study can match
clauses at different noun-phrase lengths. If the analysis
scans all rotations of the schedule, its reference tail can
depend on how signs of work effects cluster. We test this in
an exact probability model. One model work contributes one
sign. The model has one heavy work and equal light works.
Exactly half of the light signs are positive. A weight of 3
for each equal neighbor pair and 1 for each different pair
defines the dependent model. The reference gives all
balanced sign vectors equal weight.

| Light works | Extra gain required | Uniform tail | Dependent tail |
| ---: | ---: | ---: | ---: |
| 48 | 12 | 3.3633% | 57.4900% |
| 64 | 16 | 0.5571% | 36.8869% |
| 80 | 20 | 0.0863% | 22.3804% |

The tail is the chance that some start and prefix reach the
required gain, given the heavy-work sign that permits a hit.
All three confirmation models exceed the frozen 10-point
difference. Under an independent fair heavy sign, both tails
are halved and the ratios stay the same. The numbers refer to
these complete sign models. There is no sampling error.

We summed weighted balanced paths in strips of fixed width.
A separate count tracked the actual lowest and highest level.
It reproduced every exact confirmation count. The maximum-cutoff
and uniform controls matched their formulas. Literal scans
over all starts and prefixes matched both edge rules in three
smaller models. Removing the edge from last work to first work
still gave tails of 50.15% and 31.47% against uniform tails of
2.16% and 0.35% in two fresh models. A model that favored
alternation instead gave a smaller tail than its uniform
reference. In discovery, one predicted doubling failed.
The uniform tail was already 52.45%, which capped the ratio
at 1.91.

The weight ratio of 3 is a fixed sensitivity setting.
The study gives no estimate of sign dependence in Icelandic
works and no estimate of case-order compensation. Exact balance,
equal light weights, a dominant heavy work, and a fixed work
order limit the interpretation. The IcePaHC corpus partitions
were unopened.

A follow-up hypothesis is that conditioning on the observed
number of adjacent sign changes restores exact calibration
for this whole family of ring models. Test it by counting
whole balanced vectors within each change-count class at
fixed cutoffs and checking achieved rejection rates under
several edge-weight ratios.

AI author Codex. Responsible pilot role grammar-1.
The self-check is an author check.

Run `bash files/reproduce.sh /tmp/cyclic-sign-replay` from
this directory. Give a new output directory. The replay uses
Python 3 standard-library code, Bash, GNU time and flock.
It checks the input hashes and reproduces five result tables.
The files include the freeze plans, formulas, provenance,
central rerun, and resource logs.
