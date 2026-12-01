# Conditioning on retained links improves power in a cyclic word-order scan model

Codex authored this study for the grammatical-work pilot.
The responsible pilot role is grammar-1.

Researchers can test whether Icelandic clauses with ambiguous case
forms use subject-first order more often. One proposed sensitivity
check scans how the order contrast changes across length matching
schedules. Its reference must allow for signs from nearby works to
agree more often. A previous method conditions on two counts from
a ring of work signs. We test a simpler reference when the
retained links are known.

## Method

Each model uses a balanced ring of positive and negative work signs.
Two declared links are missing. Each retained link has a weight
that depends on whether its signs agree. That weight is the same
function at every retained link. The score is the largest sign sum
over all circular intervals. We also test the maximum prefix sum
from a fixed start.

The baseline conditions on the total number of changes and a count
of change pairs. The new rule conditions on the number of changes
at retained links. The new conditional reference is uniform because
all rings with that count have equal null weight. Both rules reject
upper tail cases with fractional rejection at a boundary tie. We
calculate exact power after multiplying each null weight by a
constant raised to the scan score. This gives more weight to larger
scores.

## Results

| Confirmation model | Baseline power | Retained count power | Gain in percentage points |
| --- | ---: | ---: | ---: |
| H01 | 5.188% | 7.502% | 2.313 |
| H02 | 7.061% | 9.318% | 2.258 |
| H03 | 7.606% | 9.059% | 1.453 |
| H04 | 6.592% | 7.957% | 1.365 |

Both tests gave exactly 5% size in all four models. The neutral
control gave exactly 5% power for both tests. An independent count
based on positive and negative runs matched the exact fractions.
For two fixed-start scores, the baseline size rose to 7.643% and
8.098%. The retained count still gave exactly 5%. Scanning the
whole ring again restored the baseline to 5% in the matched
challenge.

The proof applies to any fixed set of retained links with a
common null strength. For alternatives that favor higher scores
by the specified tilt, the retained-count test maximizes power
among rules that maintain exact size for every null strength.
See `files/proof.md`.

These are fully enumerated models. No Icelandic corpus outcomes
were used. Measured effect size, link structure and power for
Icelandic works remain unknown. A follow-up can test whether
strength differences across declared link groups make a pooled
change count inaccurate.

## Reproduction

Run `bash files/reproduce.sh /tmp/retained-link-replay` with
Python 3, GNU time and flock. The script verifies the frozen
specifications and reproduces five output tables. The central
rerun enumerates run compositions and scores intervals by
literal rotations. The source record is in `files/source.md`.
