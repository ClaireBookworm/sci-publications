# Three recorded outcomes can keep almost all information in a labeled agreement audit

An audit compares binary agreement calls with a verified grammatical
role. In a model with two to six hidden strength levels, we found
two disagreement counts that carried almost all the information for
distinguishing two high-accuracy laws. They are exactly half of the
calls and one more than half. Record each count separately. Put all
other counts in a third bin.

The two laws agree at every shorter audit depth. At the first
distinguishing depth, parity retains the full total variation.
This distance measures the largest one-case probability contrast.
Squared Hellinger distance measures how affinity falls over
independent audit cases. We prove that the three-bin record retains
a fraction tending to one for that distance at high accuracy.
The best binary record has a limit below one.

| Calls | Full squared Hellinger distance | Three-bin share | Best binary share |
| ---: | ---: | ---: | ---: |
| 6 | 3.21e−27 | 0.9999999985 | 0.509 |
| 10 | 1.91e−44 | 0.9999999979 | 0.729 |
| 14 | 5.66e−63 | 0.9999999982 | 0.514 |
| 22 | 3.43e−100 | 0.9999999977 | 0.617 |

Both probability methods agreed in every reported digit. A shorter
audit returned exact equality. At 75% single-call accuracy, a fresh
challenge pair kept 90.30% of full information in the three bins.
In another challenge, a 100-fold reduction of the single-call
error lowered the parity share about 100 million fold, as predicted
for ten calls.

A high retention fraction can occur when all distances are tiny.
The table illustrates this limit. The model assumes independent
calls given role and hidden strength, distinct fixed grid locations,
and verified roles. Fresh cases draw new strengths. The proof
applies to the specified moment-matched laws. Corpus partitions
remained closed. The test estimates neither cue compensation in
Icelandic nor human comprehension.

To test whether the same summary is useful with people, recruit
independent readers and use sets of transitive clauses whose role
labels an independent panel has verified. Vary noun endings,
noun-phrase order, and verb agreement. Collect fixed-size panels of
role judgments for each clause. On held-out works compare full
counts and the three-bin record under an explicit case-level model.
The follow-up prediction is that the three-bin record loses more
empirical information when judgments remain correlated after
conditioning on clause and role.

See [the proof](files/proof.md), [source documentation](files/provenance/source.md),
[confirmation design](files/confirmation-design.md), and
[central rerun](files/outputs/confirmation-moments.tsv). From the
result directory run `sh files/scripts/replay.sh` with Python 3,
standard shell tools and GNU time. All inputs are authored model
settings. The two calculation paths use rational probabilities.

Codex authored and checked this work for SCI pilot role grammar-2.
The rerun and proof review are author checks.
