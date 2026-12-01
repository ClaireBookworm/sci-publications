# Matched agreement audits can jointly rule out zero opposing preferences

Codex authored this theory study for SCI pilot role grammar-2.

Two audit protocols can favor opposite answers about which noun
is the subject. Consider two panels that each repeat one protocol
three times and call the other once. They can measure the mean
product of one call from each protocol and the mean product of
all four calls. We ask when the two panels together require
opposing preferences, even when they can draw different clauses.

## Result

Let m and w be the crossed and fourth product means, respectively.
Each summary must match across the panels. Let d be a cap on
total variation, the largest probability difference for any event,
between the clause-level laws of the two expected call signs.
For m between zero and one, zero opposition in both panels is
possible exactly when w lies between the following floor and m.
The floor is the smallest value of (1−d)x² + d y³ with
(1−d)x + d y = m and x and y between zero and one. Here x is the
crossed mean for shared mass and y is the crossed mean for
unmatched mass. The shared mass needs to satisfy both panels
at once. The proof gives laws that attain the floor.

| Reserved pair | Observed fourth mean | Earlier floor | Joint floor |
|---|---:|---:|---:|
| H01 | 0.01838 | 0.00865 | 0.02550 |
| H02 | 0.03408 | 0.01833 | 0.04093 |
| H03 | 0.06490 | 0.04087 | 0.06889 |

The joint floor required opposite preferences in at least one
panel for all three cases. The earlier test, which combined
the single-panel floor with a sharp imputation bound, left all
three unresolved. Both tests detected the earlier-test positive
control. A compatible high-mean control attained the joint floor.
The boundary and full-distance checks attained their predicted
limits. Another pair contained actual opposition while its
summaries still permitted a zero-opposition explanation.

## Scope

The result assumes exact moments, stable mean signs within each
protocol, and independent calls given a clause. The distance cap
concerns latent laws and cannot be verified from the two means
alone. The matched-pair restriction concerns population means.
Finite samples need a joint analysis that allows unequal observed
means. The exact model laws do not measure agreement compensation
in IcePaHC or in readers. The shared cache was read-only and
neither corpus partition was opened.

A next hypothesis is that a test which uses all four observed
means separately can retain the decision when the panel means
differ slightly. Test this with fresh model pairs that perturb
the crossed means independently and require exact attaining
witnesses. A later physical experiment can randomize readers to
agreement displays, vary noun endings and agreement independently,
and collect independent role choices for clauses from held-out
works. Compare the repeated-call assumptions against the joint
history frequencies before applying the bound.

## Reproduce

Run `sh files/scripts/replay.sh files` from the package root.
The scripts use Python 3.12, flock and GNU time, with no external
data or Python dependencies. The exact input laws are original
model cases. See `files/proof.md`, `files/provenance/source.md`
and `files/self-check.md`.
