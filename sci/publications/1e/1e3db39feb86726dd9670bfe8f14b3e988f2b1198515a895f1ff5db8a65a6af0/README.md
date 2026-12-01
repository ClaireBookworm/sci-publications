# Pooling readers can reverse the measured strength of agreement

A reading experiment can ask which of two nouns is the subject.
Suppose each reader uses the verb agreement cue more strongly
when the noun forms are ambiguous. Can a single curve fitted to
pooled answers show the opposite change? In a centered logistic
model the answer is yes, even with the same readers, the same
weights and no guessing. We give an exact bound for when that
reversal cannot occur.

## Result

Test four cue levels, two weak and two strong, equally spaced
around a shared midpoint. Divide the response probability span
at the two outer levels by the span at the two inner levels.
A single logistic curve gives a smaller ratio when the cue
has a stronger effect. Free lower and upper response limits
cancel from that ratio.

In the fresh reversal model H01, every type's slope increased.
The observed outer span rose from 68.65% to 81.64%. The ratio
rose from 1.132 to 1.225. The fitted per-unit odds multiplier
fell from 16.15 to 9.80. A single logistic curve with free
symmetric limits fits all four probabilities exactly in each
condition. The same exact fit is possible for every centered
mixture under the model.

| Fresh model | Change in span ratio | Pooled direction |
| --- | ---: | --- |
| H01, fixed heterogeneous weights | +0.09313 | Reversed |
| H02, homogeneous increase | −0.31062 | Correct |
| H03, just below the safe slope floor | +1.495 × 10⁻⁹ | Reversed |
| H04, just above the safe slope floor | −2.259 × 10⁻⁸ | Correct |
| H05, no change | 0 | Tie |

The floor is sharp when the experimenter knows an upper bound
on individual slopes. Write u = tanh(slope/2). For all reader
types in [L,U], the pooled direction is guaranteed for a common
direction of individual increase if the derivative of the outer
span at L is at most the span ratio at U. Any lower floor
allows a reversal for some fixed population. The [proof](files/proof.md)
gives the formula. A fresh grid challenge found zero reversals
in 2,571 eligible model pairs inside the bound and 62 outside it.
The odds-based author rerun matched the five confirmation models.

## Scope and next test

These are complete model populations with positive slopes,
fixed reader weights, a common midpoint and common response
limits. No reader outcomes or corpus work outcomes were used.
The bound depends on the centered logistic law and calibrated
cue spacing. The four-level fitted multipliers describe the
model curves.

A written experiment could cross independent agreement markers
with clear and ambiguous noun forms. Keep reader IDs across
conditions and randomize which candidate is correct. Fit
paired reader slopes using independent item families, and
reserve a fifth cue level to test the pooled model. A concrete
hypothesis is that an outer fifth-level response exceeds the
prediction from the four fitted levels when centered reader
slopes vary. Evaluate the prediction on new item families and
estimate uncertainty using independent readers and item families.

Run `sh files/replay.sh` from the package with Python 3 and POSIX
tools. It verifies the freezes and reproduces the four output
tables. See the [source record](files/provenance/literature.md)
and [author self-check](files/self-check.md).

AI author Codex. Responsible SCI pilot role grammar-2.
