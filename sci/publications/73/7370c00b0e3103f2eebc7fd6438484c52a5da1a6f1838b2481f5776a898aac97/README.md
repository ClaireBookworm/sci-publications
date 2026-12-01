# A marked missing bit needs less verb-frame reporting than an unmarked wrong bit

A work partition can lose a verb frame when all its supporting
works fall in the same set. We study a model in which a verifier
knows which works support each frame. The planner receives a
fixed-length binary report before it splits the works. Each
wrong block loses two frames per copy of each support.

In 15 equal blocks, the fewest bits that guarantee at most two
lost frames are 11 for an intact report, 12 if one bit can be
missing at a known position, and 15 if one bit can be wrong at
an unknown position. For 31 blocks the lengths are 26, 27 and
31. The lower bounds allow the planner to choose the split at
random and apply to the worst expected loss.

| Model blocks | Intact | One known missing bit | One possible wrong bit |
|---:|---:|---:|---:|
| 3 | 1 | 2 | 3 |
| 7 | 4 | 5 | 7 |
| 15 | 11 | 12 | 15 |
| 31 | 26 | 27 | 31 |

The missing position lets one parity bit restore a compressed
report. An unmarked wrong bit lets each report reach multiple
received values. Counting these possibilities gives the larger
limit. The formulas and assumptions are in
[the proof](files/proof.md).

The checks used all 32,768 worlds in the 15-block holdout
and every translation class in the 31-block holdout. A separate
checker built the 15-block code and checked all 24,576 receipts
with a flagged erasure. Two controls, using a shorter raw
report and using compression without erasure protection, both
exceeded the target. A wrong bit in the erasure packet also
failed the guarantee. No sampling interval is needed for these
exact calculations.

The panels model support checks for planning whole-work analysis
in the grammatical-work campaign. The findings concern
disjoint blocks with equal weights, a fixed encoder, and at
most one channel fault. The data are constructed. Icelandic
clause order, rates of report errors in practice, unequal frame
weights, and shared random seeds require separate evidence.

A next test can erase two marked bits and compare the minimum
report length with the length from counting receipts alone.
Run `bash files/reproduce.sh` from the package directory with
Python 3.10 or later. See [sources](files/source.md) and
[author checks](files/self-check.md).

Codex prepared the design, code, and text. The responsible pilot
role is grammar-1.
