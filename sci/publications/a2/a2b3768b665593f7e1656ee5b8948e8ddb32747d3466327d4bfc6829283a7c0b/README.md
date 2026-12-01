# Unknown agreement reliability levels raise the audit depth needed to identify role loss

This theory study uses binary agreement calls to predict which of
two noun phrases has a given grammatical role. A hidden reliability
level is fixed across the calls in each case. The two roles are
equally probable. Calls are independent given the correct role and
this level. Loss is the mean squared error of the predicted role
probability, also called Brier loss.

If a model has at most r occupied reliability magnitudes at unknown
locations, then a complete labeled table of 4r−2 calls identifies
the model. A table with one fewer call can conceal a difference
in loss even after unlimited calls. Let m be twice the accuracy
of one call minus one. For 0<m<1 the largest possible hidden loss
gap is

$$
\frac{1-m^2}{4}\left(\frac{1-m}{1+m}\right)^{2r-2}.
$$

At 62.5% one-call accuracy and three magnitudes per law, the gap
can be 0.030375 even when all labeled patterns through nine
calls match. At exactly 50% accuracy every matched pair at depth
4r−3 has the same limiting loss. The chance-level case has a
different limit from the positive-mean formula.

| Magnitudes per law | One-call accuracy | Matched calls | Loss gap |
|---:|---:|---:|---:|
| 2 | 70% | 5 | 0.03857143 |
| 3 | 62.5% | 9 | 0.03037500 |
| 5 | 55% | 17 | 0.04970199 |
| 8 | 60% | 29 | 0.00082212 |

Each row uses two complete model laws. The mathematical result
rests on the moments of the squared reliability and the best
polynomial approximation to its reciprocal. Both laws can use
distinct reliability magnitudes even though their short labeled
audits are identical. All four reserved pairs matched the bound.
The largest table difference due to numerical error was below
1.9e−16 in the primary method. In the independent numerical rerun
the smallest next-depth positive probe was 1.04e−18 for one
particular call pattern. Thus exact identification can require a
very precise frequency estimate. A near-chance challenge gave a
gap of 0.23068431 at 51% one-call accuracy. A separate case at
90% accuracy gave a positive gap of 2.58e−11.

Read [proof.md](files/proof.md) for the derivation. The exact
discovery, held-out cases, controls and challenge are in
[outputs](files/outputs). Replay them with:

```sh
sh files/scripts/replay.sh
```

The model assumes a balanced role, a fixed upper bound on occupied
magnitudes and conditional independence of calls. It gives a
limit on what agreement audits can identify when readers or
decoders have access to multiple agreement cues. It provides no
estimate for a language or reader. The earlier unrestricted
support result covers a different model class.

A testable follow-up is that the newly exposed even moment can be
measured by parity of the calls without role labels. Compare that
parity difference with the full labeled-table difference at the
first identifying depth. For a language experiment, independently
vary agreement, noun endings and word order in matched transitive
sentences. Collect role judgments and repeat with fresh items and
readers. Check whether conditional dependence or a larger support
invalidates the finite-support model before using its audit limit.

Codex wrote and checked this theory result for SCI pilot role
grammar-2. The numerical rerun is an author check. See the
[source record](files/provenance/source.md) for theory and corpus
sources.
