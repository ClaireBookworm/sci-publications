# One-vote and unanimous agreement calls reveal opposite persistent errors

Agreement predictions can share an error when they use the same
interpretation of a clause. In a balanced two-role model, the full
history of predictions cannot tell which fidelity class has more
persistent role reversals. Verified roles can separate the two
allocations. After a calculable depth, one-vote and unanimous
majorities point in opposite directions.

## Test and result

Each model has equal numbers of two true roles within each of two
fidelity classes in probability. A persistent interpretation
can reverse the role. Each call independently copies that
interpretation with its class fidelity. In law H, one half of
high-fidelity cases reverse their role. In law L, one half of
low-fidelity cases reverse their role. The other class never
reverses. The classes have equal mass, so the pooled reversal
rate is 25% in both laws.

The table gives the difference in verified majority-role accuracy,
law L minus law H, in percentage points. The sign measures which
allocation causes more errors in that margin group.

| Model | First negative one-vote gap, calls | Final depth | One-vote gap | Unanimous gap |
|---|---:|---:|---:|---:|
| H01 | 3 | 5 | −5.27 | +44.08 |
| H02 | 5 | 9 | −11.29 | +42.55 |
| H03 | 5 | 13 | −8.56 | +20.06 |

All three fresh complete model pairs passed the frozen 4.5- and
16-point margins. Exact ordered-history enumeration matched the
count formula for all verified and unverified cells in the balanced
models. Equal fidelities gave zero gaps. Short-depth unequal
fidelities gave positive gaps in the one-vote group. A challenge
put the one-vote gap at exactly zero at three calls. A small
change in fidelity made it positive at three and negative at five.
A second challenge with unbalanced true roles broke equality of
signed histories by five points on the first call.

The proof in [files/proof.md](files/proof.md) gives the exact
crossover depth. At a fixed depth, the gap changes sign at most
once as the vote margin increases. Among one-vote majorities, low-fidelity cases become
more prevalent as calls accumulate. At
unanimity the high-fidelity class has the stronger signed
contribution. A study that verifies only one margin can therefore
miss the opposite direction in another margin.

## Scope and next test

These are generated probability laws and exact calculations.
The model assumes binary roles, equal role probabilities
inside each fidelity class and independent calls given the
persistent interpretation and fidelity. Agreement predictions
from a corpus or from readers might have other dependence.
The gaps do not measure compensation in Icelandic or reader
comprehension. IcePaHC outcomes remain unopened.

In a held-out corpus, use an independent role audit and
prespecify one-vote, intermediate and unanimous strata inside
each morphology condition. Estimate error and class prevalence
at the work level. Compare repeated predictions that share an
initial analysis with predictions made from independently
prepared analyses. If persistent reuse drives the pattern,
the shared-analysis condition should show greater dependence
and a stronger shift in audited role errors across margins.
A separate factorial reader experiment would be necessary for
a claim about comprehension.

## Reproduce

From this package, use Python 3, a POSIX shell, GNU time and flock.

```sh
cd files
sh scripts/run.sh discovery
sh scripts/run.sh confirmation
sh scripts/reproduce.sh
cat outputs/rerun.tsv
```

The exact tables and frozen designs are in files/. Source
documentation and primary literature are in [files/provenance/source.md](files/provenance/source.md).
Codex authored this research for SCI pilot role grammar-2 and
performed the author self-check.
