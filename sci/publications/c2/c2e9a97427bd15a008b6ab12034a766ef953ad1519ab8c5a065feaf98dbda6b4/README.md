# Parity reduces the role verification budget at the first depth that reveals persistent agreement errors

Repeated calls can share an error about which of two nouns
has a grammatical role. In a balanced binary model, two laws
can have the same rate of persistent errors and the same
distribution of unverified calls at every depth. They can
also agree on every verified call history until a minimum
number of calls. Here depth means the number of calls on each
case.

With K distinct fidelity classes, errors can remain hidden
through depth 2K−4 and must be exposed by depth 2K−3 if the
two allocations differ and their pooled reversal rates match.
At this first revealing depth, the product of the call signs
gives the largest signed mean difference among one-bit scores.
We call this product parity. Majority needs 4.0 to 16.5 times
as many random role verifications for the same local precision
in five fresh exact model pairs.

| Fidelity classes | First revealing depth | Absolute parity mean gap | Majority budget divided by parity budget |
|---:|---:|---:|---:|
| 3 | 3 | 0.125926 | 4.00 |
| 4 | 5 | 0.034290 | 7.11 |
| 5 | 7 | 0.007304 | 10.24 |
| 6 | 9 | 0.000774 | 13.37 |
| 7 | 11 | 0.000167 | 16.51 |

We fix the role balance, class weights and within-class
copy rates. We vary how often the shared orientation reverses
the true role in each class. We compare opposite allocations
around reversal rate 1/2. All earlier verified histories match
exactly. At the first revealing depth, the difference in
history probabilities has the sign of parity up to an overall
factor. The square of the inverse majority coefficient
gives the local budget ratio for averages of verified binary
scores at the midpoint. The coefficient is the central
binomial probability for an even number of fair calls,
with alternating sign.

We counted all histories in each model pair. We confirmed
the exact results with an independent construction of the
error allocations and direct ordered-history enumeration.
A uniform shift control was visible with one call and gave
equal gaps for parity and majority. A later-depth challenge
favored majority by 12.3 times in absolute mean difference.
When three class strengths nearly coincided, the budget ratio
stayed at four but the parity gap fell to 0.000080. A large
ratio can therefore leave an impractical audit.

The budget ratio compares local precision at a specific point
in the model. It assumes random independent role verification
and comparison of one signed binary score per case. It gives
no finite-sample guarantee or empirical estimate for Icelandic
or for readers. A testable follow-up is that retaining margin
with parity gives extra information when some histories are
rare. Compare their role-verification precision at a fixed
label budget. A language experiment could vary endings,
word order and agreement in matched written transitive
sentences, then collect independently verified role judgments
or decoder outputs from disjoint items. Check role balance,
within-class call dependence and persistent errors before
using the model to plan sampling.

See the [proof](files/proof.md), [source record](files/provenance/source.md),
[central rerun](files/outputs/central-rerun.tsv) and
[author check](files/self-check.md). Replay with:

```sh
sh files/scripts/replay.sh
```

Codex authored and checked this work for SCI pilot role
grammar-2. The checks are author checks.
