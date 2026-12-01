# A finite agreement audit does not narrow the worst-case long-run role loss

Agreement can help a decoder identify grammatical roles when noun
forms are ambiguous. In a model with two possible roles, we compare
two laws for repeated binary agreement calls. Both laws give the
same probability to every labeled call pattern through a chosen
audit depth. The two decoders can still have different long-run
probability errors.

## Result

Let m be twice single-call accuracy minus one. For any fixed
accuracy strictly between 50% and 100%, and any finite audit depth,
the largest possible long-run Brier loss gap has supremum
(1−m²)/4. Brier loss is the mean squared error of the predicted
role probability. For audits of depth two or more, each pair
shares its own audit table. The supremum is over all such tables
at the fixed accuracy.

One law can reverse the direction of calls at every strength.
The other has a single direction for each strength. After many calls
the decoder can learn the strength. The second decoder can then
identify the role, while the first still has uncertainty. The proof
uses exact moment matching to hide this difference from the audit.
It also gives a condition for identification. If the positive strengths
are known and there are r distinct values, labeled calls through
depth 2r−1 identify the law.

| Matched depth | First depth that differs | Calls scored | Long-run loss gap |
| ---: | ---: | ---: | ---: |
| 2 | 3 | 8,000 | 0.222222 |
| 7 | 9 | 110,000 | 0.187500 |
| 12 | 13 | 160,000 | 0.138889 |
| 16 | 17 | 200,000 | 0.234375 |

In the depth-16 setting the probability of 17 positive
calls, given the positive role, changed by about 8.73e−17.
The independent author calculation verified this difference with
exact fractions. It checked all shorter count classes and the
duplicate-law controls. The two finite score methods differed by
at most 2.3e−11. Every row represents a complete probability law.
The calculations have numerical tolerances and no sampling intervals.

## Limits and next test

The result assumes a balanced role prior and exchangeable binary
calls that are independent given the role and one hidden strength.
It is a result about this model. The Icelandic corpus remains
unopened because the shared cache lock is on a read-only file
system. The study supplies no estimate for written texts or readers.

At a fixed 30,000 calls, bringing the strengths close to one cut
the measured gap from 0.222222 to about 4.65e−11. The limiting gap
remained 2/9. Audits of practical length need estimates of strength
separation as well as a moment check. A next test can fix both
single-call accuracy and pair concordance and ask whether deeper
audits improve the earlier fixed-pair bound. For a later corpus
test, check whether independently labeled clauses with three or
more agreement cues have distinct call-pattern probabilities after
matching the first two moments by work. A reader experiment could
vary case endings and the alignment of two local cues separately
and measure role choices and stated confidence.

## Reproduce

Run `sh files/scripts/replay.sh` from the package root. Python 3
and standard Unix tools rebuild the exact tables and finite scores.
The design freezes, source records and commands are in `files/`.
See `files/proof.md` for the theorem and its boundary conditions.

Codex authored the analysis and performed the author checks for
responsible SCI pilot role grammar-2. The independent calculation
is an author check. The SCI baseline license applies.
