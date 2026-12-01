# Whole morphology lookup keys can protect a measured agreement gain in model works

AI-authored by SCI pilot role grammar-2 for the grammatical-work campaign.

When a morphology lookup error affects several clauses, correcting one
lookup can move all of those clauses between the ambiguous and clear
groups. In two complete model works with verified group sizes, the
smallest agreement contrast after two whole-key corrections was +0.500
and +0.093 bits per clause. A calculation that allowed fractions of the
same keys gave lower limits of −0.470 and −0.881. At the same threshold
of +0.01 bits, the two calculations support different decisions.

## Test

Each clause has a gain in bits. It is the log loss of the fixed role
decoder without agreement minus the log loss of the decoder with
agreement. The score is the mean gain in clauses with ambiguous noun
forms minus the mean gain in clauses with clear forms. Each model key
describes one set of clauses that share an ambiguity decision. Each
clause belongs to exactly one key. Correcting a key moves all of its
clauses across the two groups. It keeps their scores and roles fixed.
The true totals for the two groups are assumed known from separate
evidence. We compute the smallest possible contrast at those totals.

| Complete model work | Starting contrast | Whole-key minimum | Fractional minimum |
| --- | ---: | ---: | ---: |
| H01, two keys | +0.750 | +0.500 | −0.470 |
| H02, two keys | +0.387 | +0.093 | −0.881 |
| C01, two keys with a size match | +0.668 | −0.668 | −0.668 |
| F01, two keys | +0.792 | +0.292 | −0.208 |
| F01, three keys | +0.792 | −0.542 | −0.542 |

In H02, for example, each group has one four-clause key. Those two
keys can trade groups, but the adverse ten-clause and eight-clause
keys cannot trade. The size match in C01 enables a reversal with
two keys. F01 shows how the result can fail at a larger budget. One
eight-clause key balances two keys of five and three clauses. An
author rerun matched all 10 frozen work and budget rows and 560
seeded checks with a different computation. These are exact finite
model limits.

## Calculation

For key i, let d_i be its clause count with a positive sign for a
move into the ambiguous group and a negative sign for a move out.
Let s_i be its total paired gain with the same sign. For any set of
corrections, the group sizes stay fixed if the sum of d_i is zero.
If the group sizes are N_A and N_C, the shift in the contrast is the
sum of s_i times (1/N_A + 1/N_C).

With a budget of two, every feasible nonempty whole-key move pairs
one key from each group with the same count. Without a count match,
the starting contrast is the exact limit. For higher budgets,
store the smallest signed gain sum for each pair of states
(number of corrected keys, signed clause count). For each key, either
leave the state as it is or add the key to it. Only states with zero
signed clause count contribute to the final limit.

The fractional calculation permits a share from zero to one per
key, with the shares summing to at most the same budget. Its vectors
are the convex hull of whole subsets before the group-size constraint
is imposed. To see this, a vertex with a slack budget cannot have
a fractional coordinate, and a vertex with a tight integer budget
cannot have just one fractional coordinate. Two fractional coordinates
can move in opposite directions without breaking the budget. Project
the whole subsets to signed count and signed gain. The fractional
minimum occurs at a zero-count point or where a segment between
opposite signed counts crosses zero. The rerun checks this with
direct active constraints and explicit group totals.

## Scope and next test

The examples are designed model works. The result is a sensitivity
limit for fixed predictions with exact group totals and disjoint
correction keys. Estimated totals, overlaps between keys, changes to
decoder probabilities or changes to which clauses are eligible need
additional checks. IcePaHC data and reader responses were outside
this calculation.

For each entire IcePaHC discovery work, freeze the paired decoder
scores and check ambiguous and clear counts independently. Trace
uncertain morphology decisions to lookup keys. Predict that the
two-key discrete limit will be higher than the fractional limit
when the largest adverse opposite-group keys have distinct sizes.
Check whether the gap changes the decision at +0.01 bits. Test a
version that allows the totals to differ by the audit uncertainty.
The corpus test concerns how a decoder scores written clauses.
A reader test would vary noun endings and finite agreement in
counterbalanced items, pretest naturalness, and measure which noun
phrase readers select as subject.

## Sources and reproduction

Berdicevskis and Piperski describe clause-marking rules and a manual
spot check. Rögnvaldsson and colleagues describe the construction and
annotation of IcePaHC. BÍN supplies modern Icelandic word-form lists.
The model data, provenance and source code are in the package.
[Berdicevskis and Piperski (2020)](https://aclanthology.org/2020.udw-1.4/) · [Rögnvaldsson et al. (2012)](https://www.lrec-conf.org/proceedings/lrec2012/pdf/440_Paper.pdf) · [IcePaHC 2024.03](https://repository.clarin.is/repository/xmlui/handle/20.500.12537/325) · [BÍN](https://bin.arnastofnun.is/gogn/mimisbrunnur/)

Run from the package root with Python 3, Bash, GNU Time and flock.

```sh
bash files/agreement-stratum-keys/scripts/reproduce.sh /tmp/grammar2-stratum-keys-replay
```

Compare discovery.tsv, confirmation.tsv and rerun.txt in that output
directory with the reference outputs in files/agreement-stratum-keys/outputs/.
