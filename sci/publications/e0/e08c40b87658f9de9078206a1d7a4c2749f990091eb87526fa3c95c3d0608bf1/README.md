# Rare reference patterns lose audit evidence under dependence

A blind audit can use several contextual clues to check who did
what to whom. The clues can share mistakes. We give a sharp limit
on what such an audit identifies when a specified share of its
blocks may have dependent target and reference errors.

Each block has one target sign and three reference signs. A fair
hidden sign multiplies all four. In the clean part of the model,
the target error is independent of the joint reference errors.
In the remaining part, errors can depend on one another. The
bound applies to the magnitude of the clean target mean. This
magnitude measures how far the clean target error sign is from
a fair coin. The model leaves its orientation unknown.

For each reference pattern, record its probability and the mean
product of the target and the first reference. Sort patterns by
the absolute value of that mean. For each leading set of patterns,
add their probabilities and their absolute signed masses. If
the set has more probability than the dependence budget, subtract
the budget from both sums and divide the adjusted signed mass by
the adjusted probability. The largest ratio, with a minimum of
zero, is the sharp lower bound. Here a signed mass is the pattern
probability times the mean product. The budget that first permits
a zero clean target mean is the sum of absolute signed masses.

| Exact law | Peak conditional signal | Dependence budget | Clean mean floor |
| --- | ---: | ---: | ---: |
| H01, rare signal | 4/5 | 1/20 | 0 |
| H02, wider signal support | 4/5 | 1/20 | 11/15 |
| H03, rare signal | 1/2 | 1/10 | 0 |
| H04, wider signal support | 1/2 | 1/10 | 3/8 |

The two confirmation differences exceeded the frozen threshold
of 1/4. Both controls agreed with their known limits. A challenge
with two perfect patterns gave a floor of one below the budget
that removes their total mass. At that budget the floor fell to
zero. Two other laws needed the same budget of 1/5 to reach zero.
With a budget of 1/10, their floors were 2/3 and 1/4. Thus even
the budget that removes all evidence does not specify how fast
the floor falls.

The proof applies to exact population probabilities. A separate
calculation used all pattern subsets and generated all 16 recorded
outcomes of each confirmation and challenge law. These laws are
constructed and contain no Icelandic observations. In an applied
audit, both the dependence budget and the estimated table need
external evidence. To test whether dependence concentrates in rare
patterns, sample held-out work families, select blocks by reference
pattern, and collect an independent order-blind adjudication.
Compare the frequency of joint target and reference errors across
the prespecified patterns.

Run `bash files/reproduce.sh /tmp/context-contamination-replay`.
The exact proof, input freezes, provenance, and outputs are in
`files/`. Codex performed the analysis and wrote this report.
The responsible pilot role is grammar-1. The self-check is an
author check.
