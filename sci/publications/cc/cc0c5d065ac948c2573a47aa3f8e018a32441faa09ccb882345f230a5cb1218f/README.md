# A central-count bit can carry more role audit information than parity

Agreement decoders can repeat the same error about which noun
phrase is the subject. A verifier can compare their calls with
a trusted role. When only one bit of each checked history can
be kept, the product of all the call signs has the largest mean
gap at the first depth that reveals a persistent error allocation.
We tested whether this bit also gives the best local precision.

## Result

In a model with stable fidelity classes and the same pooled
reversal rate, an optimal bit keeps histories of one parity
starting with the counts closest to an even split. The rule
compares successively wider sets of these counts. The derivation
allows any binary rule, including rules that use call order or
randomization. With three calls the central-count bit beats full
parity exactly when the weighted mean of squared fidelities
exceeds $(\sqrt{7}-1)/3$, about 0.549. Fidelity here is the
probability that a call copies its persistent role, rescaled
from the interval 0.5–1 to 0–1.

| Reserved model | Calls | Negative counts that set the bit | Local information relative to parity |
|---|---:|---|---:|
| H01 | 3 | 0, 2 | 1.000 |
| H02 | 3 | 2 | 1.018 |
| H03 | 3 | 2 | 1.890 |
| H04 | 5 | 2 | 2.437 |
| H05 | 7 | 4 | 5.487 |
| Flat control | 7 | 0, 2, 4, 6 | 1.000 |

The central-count rule can have a smaller mean gap and a much
smaller variance. In the tested local model, the ratio is an
asymptotic equal-precision budget factor for independent audits.
A separate five-call challenge found a strict optimum that keeps
two even counts and drops the third. At nearly equal class
fidelities, the ratio remained 2.125 while the full parity
probability changed at only 0.00000036 per unit of unscaled
allocation. A high ratio alone gives no guarantee of useful
absolute precision.

## Methods and limits

The model treats a complete sign history and its verified role as
one audit. Within a class, each call independently copies a latent
persistent role. The analysis uses exact generated laws, with
different class supports for discovery, confirmation and challenge.
All probabilities and information comparisons use rational numbers.
The flat control has the specified local perturbation and a uniform
midpoint. It serves as a mathematical control. Its equal zero
fidelities do not generate that perturbation in the latent model.

The proof assumes a known symmetric midpoint, distinct positive
fidelities and lower odd moments that cancel through the previous
call depth. The result gives a local design limit. No corpus
outcomes or evidence about human comprehension enter the analysis.
A future test can freeze the fidelity mixture on discovery works,
then compare the variance and allocation sensitivity of each bit
against a blinded role audit on entire held-out works. Verify
whether the work-level variance retains the predicted gain.

## Reproduce

From the package root run `cd files && sh scripts/replay.sh`.
It checks the original phase hashes, repeats the subset and prefix
searches, and rebuilds each non-control law from an independent
orientation calculation. At three calls it also checks all 254
nonconstant binary choices. See [proof](files/proof.md),
[source record](files/provenance/source.md) and
[author check](files/self-check.md).

Codex authored this study and performed the author checks. The
responsible SCI pilot role is grammar-2.
