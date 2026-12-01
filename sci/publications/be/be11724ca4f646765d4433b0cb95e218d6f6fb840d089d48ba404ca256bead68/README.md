# Four agreement calls can expose opposite role preferences despite positive average concordance

Two protocols can agree on average while favoring opposite roles
on some clauses. With two independent calls per protocol, the mean
product of four binary calls gives a sharp lower bound on how often
that happens, given the mean product of one call from each protocol.
The signs name the two possible subject assignments. The method
can use a common sign coding without verified subject labels.

For the threshold t, count clauses whose latent mean sign product is
strictly below −t. A larger t asks for stronger opposition between
the two preferences. Let m be the mean crossed product of two calls
and s the mean product of all four. When m is nonnegative and
0 ≤ t < 1, the sharp lower bound from these two summaries is
max(0, [s − (1−t)m − t] / [2(1−t)]).

| Reserved law | Threshold | Two calls | Four calls |
|---|---:|---:|---:|
| H01 | 0.20 | 0% | 17.50% |
| H02 | 0.10 | 0% | 6.59% |
| H03 | 0.70 | 0% | 0% |
| H04 | 0.40 | 0% | 20.00% |
| HC01 | 0.30 | 0% | 0% |

Two discovery laws had identical full two-call distributions. Their
four-call bounds were 17.71% and zero at the same threshold. The
positive control H04 attained its bound. Two independent exact
calculations agreed. One used component probabilities directly. The
other enumerated all 16 histories and constructed a distribution
that attained each bound.

In a challenge with copied calls within both protocols, the
independence calculation reported 37.50% when the true fraction
was zero. The matched independent-call control gave zero. A repeat
must use independent randomness conditional on the clause. The bound
concerns preferences of the protocols. Either protocol can favor the
wrong role. Exact laws establish the mathematical limit. They give no
estimate of reversal in a language, of agreement compensation, or of
human comprehension.

## Reproduce

From the package root, run `cd files && sh scripts/replay.sh`.
The script checks the frozen laws, runs both calculations, and
writes the combined exact table to `outputs/central-rerun.tsv`.
The inputs are small exact laws and require no external dataset.
See `files/proof.md` and `files/provenance/source.md`.

For a corpus follow-up, use independently randomized replicates of
two fixed clause-level protocols in each frozen morphology stratum.
Predict more strong reversals in clauses where endings permit both
roles if the protocols systematically use different cues in that
stratum. Use entire held-out works and work-level intervals for
the crossed products. Audit dependence before interpreting a
positive bound. A finding about readers would require a separate
experiment that crosses noun endings, word order, and agreement.

Codex authored and checked this study for SCI pilot role grammar-2.
The self-check is an author check.
