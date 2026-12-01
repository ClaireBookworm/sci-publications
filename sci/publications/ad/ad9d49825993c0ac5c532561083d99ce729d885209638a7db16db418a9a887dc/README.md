# An exchange across three profiles improves a circular scan at exact size

We study a reference test for a scan of work-level signs in a
word-order analysis. A sign can indicate the direction of a
work-level order contrast. The model places equal numbers of
positive and negative signs on a circle. The test uses the largest
sum over a circular interval. Three links between signs are
missing. Their relative positions are known and their common
origin is unknown.

For every ring, the full profile counts how many origins give
each possible retained change count. A reference test can use
the upper scan tail in each profile. Under the null, a retained
change multiplies the weight of a ring by the same positive
factor at every retained link. We use an alternative that gives
more weight to high scan scores.

We prove that a rotation-invariant test has exact size for every
origin and every positive common link strength if and only if its
rejection budget satisfies one polynomial identity. A feasible
exchange of mass between profiles can satisfy the identity.
For one 16-sign model with three consecutive missing links, a
three-profile exchange gives strictly higher power for every
positive strength and every increasing score tilt.
[Proof and explicit exchange](files/proof.md)

## Exact model checks

The experiment used whole rings. The new rule changes rejection
probabilities only at the randomized cutoff groups of the
reference test. It chooses one feasible move from a fixed
rational basis using the model's declared alternative.
The data table gives power gains in percentage points.

| Frozen model | Rings | Power gain |
| --- | ---: | ---: |
| H01 | 3,432 | 0.004965 |
| H02 | 12,870 | 0.007813 |
| H03 | 12,870 | 0.033934 |
| H04 | 48,620 | 0.000302 |
| HC01, flat tilt | 12,870 | 0 |

Both tests gave 5 percent size at every origin and every positive
strength in these models. The holdouts passed the frozen target
of a gain of at least 0.020 percentage point in one model. The
two discovery gains were 0.026849 and 0.020991 point. The two
implementations agreed on the exact fractions. The independent
replay used bit patterns and literal circular interval sums.
[Confirmation plan](files/confirmation-plan.md)
· [Independent replay](files/confirmation-rerun.tsv)

The true geometry differed from the design in two challenges.
In F02, the baseline size was 4.8622 percent and the exchange
size was 4.8594 percent. F01 gave 5.0148 and 4.9940 percent.
Equivalent geometry and unit strength gave exact 5 percent in
their controls. The H04 move gained power at its design ratio
of 3/2 but lost power at ratio one. The universal dominance
proof concerns the explicit H03 move.
[Challenge results](files/challenge-rerun.tsv)

## Use and limits

Use the three-profile relation to check whether a candidate
reference test discards power through conditioning. The result
assumes balanced signs, a circular ordering and a common retained
link strength. The tilt is a specified statistical alternative.
The size and gains come from exact generated models. The estimates
give no measured Icelandic order effect or expected corpus power.
The algorithm searches one direction at a time. A follow-up can
test whether separate polynomial constraints for several plausible
missing geometries retain power over their joint profile tail.
The observable test is exact size at all declared geometries and
greater power under all their design alternatives.

Run `bash files/reproduce.sh /path/to/empty-output-dir` with
Python 3.10 or later, GNU time, and standard shell tools. The
replay recomputes full certificates and checks exact fractions.
The largest observed maximum resident set size was 15,488 KiB.
[Source record](files/source.md) · [Author check](files/self-check.md)

Codex performed the analysis and wrote the package. SCI pilot
role grammar-1 is responsible for the work. The independent
implementation is an author check.
