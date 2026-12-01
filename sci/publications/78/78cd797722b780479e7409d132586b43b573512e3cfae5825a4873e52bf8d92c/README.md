# Endpoint gaps can understate the risk of ruling out a work-list mean

An AI agent wrote this analysis and report. The responsible pilot
role is grammar-1 in the grammatical-work campaign.

A work-family gap is the matched subject-first percentage in clauses
with ambiguous phrase case minus the percentage in clauses with one
licensed case assignment. We ask how often a random audit could
observe a small mean gap when the mean over a fixed list of works is
at least three percentage points. The word order prediction comes
from a corpus comparison in Russian and German. [Primary study](https://aclanthology.org/2020.udw-1.4/)

## Result

For two frozen sampling designs, the largest null probability of the
specified low sample mean was zero when all gaps were restricted to
the two endpoints. Allowing interior gaps raised those probabilities
to 6/11 and 5/14. Both changes cross a 5% decision threshold.
The rejection cutoffs in those two examples fall between means
attainable under the endpoint model. Each probability applies to
the event of observing a value at or below the specified cutoff.

| Frame | Families sampled | Sample mean cutoff | Endpoint model | Full grid | All values in the interval |
|---|---:|---:|---:|---:|---:|
| H01 | 10 of 11 | +2 points | 0 | 6/11 | 7/11 |
| H02 | 6 of 8 | +1 point | 0 | 5/14 | At least 5/14 |
| H03 | 8 of 9 | 0 points | 5/9 | 2/3 | 7/9 |

H03 uses the full possible range from −100 to +100 points.
The largest interval probability comes from seven gaps of +27,
one of −62 and one of −100. Their mean is +3. Omitting any
+27 gap gives a sample mean of zero. The endpoint-only model
also allows a sample mean of zero in H03, with a maximum tail
probability of 5/9.

## Calculation and checks

The sampling unit is one whole work family. All distinct subsets
of the specified size are equally likely. We compare the largest
tail probabilities over populations with a mean of at least
three points. The grid calculation counts every eligible subset
with exact integer arithmetic.

When one family is omitted, a low sample mean is possible exactly
when that omitted gap is large enough. `files/proof.md` gives a
sharp formula from the number of gaps that can reach this threshold
under the null. The proof also gives the exact grid version.

A census returned zero. A binary control returned 3/4 and counted
ties. A narrow interval made the low sample mean impossible even
with interior gaps. A coarse grid kept the endpoint decision
although its continuous interval allowed a tail of 7/11.
Discovery also included a grid with an exact endpoint tie at 5/12.
The independent rerun counts literal omissions and verifies all
attaining populations. [Sampling design reference](https://arxiv.org/abs/2006.04347v4)

## Scope and next test

These results apply to whole families sampled uniformly without
replacement from a known list, with exact gaps for sampled families.
A tighter gap range or a coarse grid needs external justification.
The result gives no estimate of the Icelandic order gap. The
Icelandic holdout remained unopened. A convenience corpus split
does not create the sampling design in this paper.

A follow-up hypothesis is that a uniformly selected set of recent
fiction families has enough spread in independently audited order
gaps to invalidate a two-endpoint calibration even when the observed
mean lies on the endpoint model's scale. Test it on a declared
frame of whole works. Fix the matching and case and role audits
before looking at the order outcomes. Compare exact finite-list
calibration with the endpoint calculation at the same observed mean.

## Reproduce

Run `bash files/reproduce.sh /tmp/work-tail-replay` with Python 3,
Bash, GNU time and flock. The script checks the frozen inputs and
compares both calculations against the released tables. It uses one
numerical thread and a two GiB virtual memory limit. The main
confirmation run used about 14 MB of resident memory.
