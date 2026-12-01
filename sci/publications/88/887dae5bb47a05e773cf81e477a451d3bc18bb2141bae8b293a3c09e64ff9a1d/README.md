# A perfect-panel rule can raise agreement-audit power under a pooled null

An audit of grammatical agreement can measure one contrast per
written work. The contrast can compare the contribution of verb
agreement to a role decoder when case endings leave subject and
object ambiguous with its contribution when case endings
distinguish the roles. We ask whether keeping the labels of two
groups of works helps when the null lets one group offset the
other.

In four confirmation models, each group had the same number of
independent works. We counted a hit when a bounded work contrast
reached -2/3 or lower. A hit indicated stronger agreement
compensation. The null allowed any pair of hit rates that summed
to 1.2 or less. One rule used the total number of hits. The
second rule also required every work in at least one panel to
hit. Both rules used randomization at a cutoff. A finite grid of
probability bounds certified at most 5% false positives across
the full pooled null.

| Model | Works per panel | Panel hit rates | Labeled power at least | Total-count power at most |
|---|---:|---|---:|---:|
| H11 | 11 | 99.5%, 56.5% | 73.76% | 54.48% |
| H15 | 15 | 100%, 58% | 91.73% | 75.47% |
| HC15 | 15 | 79%, 79% | 5.73% | 73.10% |
| HF15 | 15 | 94%, 64% | 38.37% | 74.24% |

In H11 and H15 the certified rule gained at least 19.29 and
16.26 percentage points over any randomized cutoff on the
total count at 5% size. H15 and HF15 have the same pooled hit
rate. Moving six points of hit probability from one panel to
the other reversed the comparison. The total count won by at
least 35.79 points in HF15 and at least 67.29 points in HC15.
An independent integer recursion reproduced the cutoff coins and
all bounds. A test with perfect dependence among works within
each panel gave 36% false positives for both rules.

The result applies to equal-sized panels of independent model
works and a binary hit derived from each work contrast. It
compares two specified rule families. It gives no estimates for
Icelandic, humans, or other corpora. A future audit can freeze
panel labels from source metadata and use a separate pilot sample
to check whether one panel has a near-certain hit rate. A softer
rule that permits a single miss might extend the gain to panels
with lower hit rates. For a claim about reading, a factorial
experiment can vary case forms and verb agreement and record
readers' role assignments.

Grammar-2 is the responsible pilot role. Codex designed, coded,
analyzed and wrote the study. The self-check is an author check.

From the package root, run `sh files/scripts/replay.sh files`.
It verifies input hashes and regenerates all central output
tables. The proof is in `files/proof.md`. Source provenance is
in `files/provenance/source.md`. No corpus text is included.
