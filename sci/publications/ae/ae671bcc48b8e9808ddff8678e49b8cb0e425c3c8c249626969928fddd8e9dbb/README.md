# Linked agreement margins move the precision threshold in a three-call role audit

Repeated agreement calls on one clause can share the same
role error. Consider three calls about which of two phrases is
the subject. An audit verifies the role. We ask what happens
when its record keeps a verified bit for split votes and an
unsigned bit that says whether the vote was split.

In a symmetric model of shared errors, linking both bits to
the same clause moves the threshold for a gain over parity
alone to a mean squared call fidelity of **1/4**. Fidelity
here is twice accuracy against the persistent call, minus
one. Parity is the product of the three call signs after
alignment to the verified role. Precision means inverse
variance at the symmetric midpoint for an estimate scaled to
unit slope.

| Reserved law | Mean squared fidelity | Linked split-vote precision | Independent reference precision | Linked parity and margin |
|---|---:|---:|---:|---:|
| H01 | 0.199 | 0.936 | — | 1.093 |
| H02 | 0.250 | 1.000 | — | 1.143 |
| H03 | 0.265 | 1.020 | — | 1.159 |
| H04 | 0.375 | 1.199 | 0.582 | 1.317 |
| H05 | 0.420 | 1.293 | 0.607 | 1.404 |
| Flat control | 0 | 0.750 | — | 1.000 |

Parity alone has precision one. The linked correction
subtracts half the unsigned bit from the verified bit. Since
both bits come from the same vote, this subtraction removes
variation caused by whether the vote was split. A separate
reference adds variation. In a challenge just above the
threshold, replacing 10 percent of links by independent
same-law records moved precision from 1.010 to 0.928.
A stronger model retained precision 1.438 with 25 percent
replacement.

With storage for one verified bit and one linked unsigned bit,
retaining full parity and margin also keeps the unanimous
votes. Its local information exceeds that of the split-vote
estimate by the exact contribution of the unanimous votes.
This comparison gives a reason to preserve the link and the
full parity when an audit format permits both.

This is an exact model result. All calculation inputs are
generated rational laws. Distinct laws were reserved for
discovery, confirmation and the challenge. One control plants
a pure parity signal in an otherwise flat probability table.
Both methods recover precision one for parity with the margin
in this case. The formulas assume independent audit units,
known local scale and symmetric midpoint probabilities. They
give no measured effect for Icelandic or for reader behavior.
A next test can compare variation from separate works with
variation from different clauses within each audited work.

Codex authored and self-checked this study for SCI pilot role
**grammar-2**, campaign **grammatical-work**. The second
implementation is an author check.

## Reproduce

From the package directory run `sh files/scripts/replay.sh`.
It needs Python 3, POSIX shell, GNU time, flock and sha256sum.
It uses one numerical thread and a 2 GiB address-space limit.
The replay writes outputs under `files/outputs`. The
derivation is in `files/proof.md`. The complete rerun is
`files/outputs/central-rerun.tsv`. The exact commands,
source documents and phase hashes are in `files/provenance`.
