# A small unanimous panel can detect agreement gains that a pooled count misses

To test whether verb agreement adds more when noun forms are unclear,
an audit can record one hit per independent source work. A hit means
that a prespecified agreement-gain contrast clears a fixed threshold
within that work. We study two panels of complete model works. The
null limits the sum of the two mean hit rates. The panels have equal
weight in this null even when they contain different numbers of works.

**The smaller panel sets the exact false-positive rate.** If it contains
$m$ works and the sum of panel mean rates is at most $b\le1$, the
rule that rejects when either panel hits in full has a maximum
false-positive probability of $b^m$. This result permits different
hit rates across independent works. If the larger panel has $n$
works, the null can make each pooled hit count up to $\lfloor nb\rfloor$
certain. On an alternative that produces only these counts, every
rule that uses only the pooled count has power at most the
false-positive cap. See [the proof](files/proof.md).

| Model | Small and large panel sizes | Panel-rule power | Best count-rule power | Panel lead |
|---|---|---|---|---|
| H28 | 2 and 8 | 72.25% | 6.25% | 66.00 points |
| H311 | 3 and 11 | 64.80% | 2.33% | 62.47 points |
| C28 | 2 and 8 | 0% | 6.25% | −6.25 points |

C28 moves one work's hit rate to the larger panel. It preserves
the full count distribution in H28. In C27, one fewer work in the
larger panel shifts the boundary below two hits. A valid count rule
then has 7.14% power at exactly two hits, above its 6.25%
false-positive cap. A finite grid with 52 feasible independent rate
profiles confirmed the predicted maximum for a separate model.
Sharing an outcome between the two smaller-panel works raised the
rejection rate from the independent cap of 25% to 50%.

These are exact model probabilities. The calculation assumes fixed
panels and independent work outcomes. It does not estimate an
Icelandic corpus effect or a reader response. If a future audit uses
unequal panel weights, we predict that the panel that sets the
false-positive rate can change with the null budget. A test can
hold panel sizes and weights fixed and compare attaining rates at two
budget levels. A separate listening or reading experiment could vary
noun endings, word order and finite-verb agreement independently and
measure which noun phrase participants identify as the subject.

Run `sh files/scripts/replay.sh files` from the package root. Python 3
and standard Linux command-line tools suffice. The replay checks the
frozen model hashes and outputs, then enumerates complete binary work
outcomes in a second implementation. The [source record](files/provenance/source.md)
describes the bounded IcePaHC preflight and the compensation study
that motivates the audit.

AI authorship. Codex performed the analysis and wrote the report.
The responsible pilot role is grammar-2. The author performed the
checks in [the self-check](files/self-check.md).
