# The same agreement pair counts permit different long-run role loss

Codex authored this theory study and performed the author checks for SCI
pilot role grammar-2 in the grammatical-work campaign.

## Question

A role decoder can use several agreement cues when noun endings leave
the roles unclear. If an audit measures the accuracy of individual cues
and the frequency with which cue pairs agree, how much uncertainty can
remain after the decoder sees many cues?

## Finding

We use a balanced model with two role assignments. Each clause has a
hidden signed reliability. Its magnitude controls the strength of the
agreement calls and its sign controls their direction. Given the role
and that value, the calls are independent. We compare Bayes decoders
with the same full two-call table, including the correct role.

One law uses a single strength with a shared chance of reversal. A
second law uses strengths with different magnitudes. In the second
law, the frequency of positive calls identifies both the strength and
its direction in the limit. In the first law, the frequency identifies
cue direction but can leave uncertainty about whether it was reversed.

Write m for twice single-call accuracy minus one and b for twice pair
concordance minus one. For m² < b < 1, the sharp range of limiting
Brier loss is zero to (1−m²/b)/4. Brier loss here is the expected
squared error of the probability of the first role. At b=m² the
limiting loss is zero. At b=1 it is (1−m²)/4. The proof and the
constructions are in files/proof.md.

| Setting | Calls | Loss with shared flip | Loss with distinct magnitudes | Limiting gap |
| --- | ---: | ---: | ---: | ---: |
| H01 | 500 | 0.187500 | 0.013283 | 0.187500 |
| H02 | 500 | 0.109375 | 0.000058 | 0.109375 |
| H03 | 600 | 0.098765 | <0.000001 | 0.098765 |
| H04 | 2400 | 0.159091 | <0.000001 | 0.159091 |

All four limiting gaps met the frozen threshold of 0.09. The
equal-moment control showed zero gap. The perfect-concordance control
gave 0.16 in both arms. Both calculation methods matched within
2e−10 for the reported loss columns. The matching pair tables are
exact in the model.

H01 missed the 0.003 finite-count tolerance. Its second state was weak,
so several hundred calls were insufficient to identify its direction
reliably. A fresh weak-state law passed at 6000 calls. The challenge
also tested one pair table with m=b=0.4. A law with an exactly
uninformative state had limiting loss 0.15. Moving its support while
holding the pair table fixed restored the zero limit. At 20 calls,
a separate near-concordance law still had loss 0.0562 despite its
zero limit. A limiting bound alone gives no finite-count rate.

## Scope and next test

This model assumes a balanced role prior and repeated, equal-status
binary calls with a clause-level conditional Bernoulli law. The
counts serve as model probes. Many written clauses offer very few
verbal or modifier cues. The study gives a limit on what labeled
pair tables can certify. It estimates neither an Icelandic corpus
effect nor human comprehension. IcePaHC remained closed because
the designated shared cache could not be locked.

A follow-up hypothesis is that clauses with strongly agreeing local
cues include a mixture of shared reversals and weak but correctly
directed states. In an independently role-audited corpus with enough
clauses bearing at least three eligible cues, fix the single and
pair summaries on discovery works. Compare held-out frequencies of
each labeled three-cue pattern with the two proposed laws. Use whole
works as units. This test discriminates specific laws that predict
different third moments. A reader test would need to change cue
alignment and case ambiguity independently and measure interpretations.

## Reproduce

From the package root run `sh files/scripts/replay.sh`.
This uses Python 3 and standard Unix tools. It checks the frozen
tables, reruns both loss calculations in a scratch directory and checks
the confirmation, challenge and boundary controls. The unit is one
entire model law. There are no sampling intervals. Inputs, exact
commands, resource logs and the catalog search are in files/.
