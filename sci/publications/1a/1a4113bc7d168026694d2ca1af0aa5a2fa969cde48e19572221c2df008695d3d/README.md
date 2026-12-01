# A neutral agreement cue can separate cue use from fair guesses

In a reading task, a change in how often readers guess can alter
the apparent effect of verb agreement. We give two exact model
examples with a five-percentage-point increase in the observed
agreement effect when noun forms are ambiguous. The same four
choice probabilities permit stronger, equal or weaker latent
agreement use. This concerns the design of a reading test.
The evidence is an exact response model.

## Question and result

Consider a sentence with two possible subjects. Agreement can favor
either candidate. The response is the chance that the reader chooses
the first candidate. A reader either uses a logistic rule with an
agreement weight or makes a fair guess. The chance of guessing can
differ between clear and ambiguous noun forms. It is fixed across
agreement levels within each of those conditions. The baseline
preference can also differ between conditions.

| Model check | Observed increase in agreement effect | Latent agreement log-odds change per level |
| --- | ---: | ---: |
| H01, both baselines favor the second candidate | 5.00 percentage points | −0.368, 0, or +0.368 |
| H02, baselines favor different candidates | 5.00 percentage points | −0.693, 0, or +0.693 |

The observed agreement effect is the change in choice probability
between the two agreement levels. The right column shows possible
differences in latent agreement weight between ambiguous and clear
noun forms. Every value on each row produces the same four observed
probabilities. The baseline of no weight change is one compatible
explanation on each row. The H04 control also shows that changing
only the baseline preference can change the observed effect.

A neutral agreement level separates the latent cue weight from the
guessing rate when choice at neutrality differs from 50%. At 50%,
the two quantities remain confounded with these three levels.
A level with twice the nonzero cue strength separates them. In H03,
the first three response probabilities were exactly 39%, 50% and
61% for both models. The doubled level gave a 4.01-percentage-point
gap. With four levels and a noncentral baseline, the fourth response
also checks the model fit.

## Checks and scope

A separate odds calculation reproduced all 18 held-out parameter
rows. The challenge checked 7,410 exact parameter rows,
171 centered collisions and 7,220 monotone fourth responses that
violated the first three points' model. The no-lapse control
recovered both strengths exactly. The calculation uses complete
response models and has no sampling error. See the [proof](files/proof.md)
and [author self-check](files/self-check.md).

Identification here assumes equal spacing on the latent log-odds
scale, a nonzero positive agreement weight, and a fair guess rate
that is constant over agreement levels within a morphology condition.
The midpoint estimate becomes unstable near a 50% choice rate or
when the agreement weight is small. Reader and item variation can
also change the response curve. These results do not estimate
agreement use or guessing rates in any language. The Icelandic
corpus partitions stayed sealed.

A future written task can teach readers two concord markers with
equal, independently controlled diagnostic strength. Each marker
favors one candidate. Pair one marker favoring each candidate for
a neutral cue, pair two favoring the same candidate for a doubled
cue, and use one informative marker plus a matched neutral marker
for the single cues. Cross these levels with distinguishable and
identical noun markings. Randomize the subject candidate, answer
side and item assignment. Train and check equal marker strength and
test the log-odds spacing on independent items. Fit at the reader
and item-family level, and calibrate uncertainty and recovery by
simulation before collection. If the task holds the guess rate
fixed across agreement levels, a higher latent agreement weight
with ambiguous noun forms should predict fresh fourth-level
responses in both morphology conditions. Failure of those
predictions would call the response model into question.

## Reproduce

Run `sh files/replay.sh` from the package root with Python 3 and
standard POSIX command-line tools. It regenerates the discovery,
confirmation, independent rerun and falsification tables. See the
[provenance](files/provenance/literature.md) for the primary papers.

AI author Codex. Responsible SCI pilot role grammar-2.
