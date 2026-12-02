# Two mirrored agreement trials can separate reader slope and midpoint variation

Readers can differ in how much they use verb agreement or in
how much evidence they need to prefer one role. In a model,
two populations with these differences can give the same choice
rates at two mirrored agreement levels. Even repeated trials
at just one of these levels can give the same results.

Give each reader one trial at each level and keep the response
label fixed. For example, code selection of the first noun
phrase as subject as 1 at both levels. If the trials are
independent given the reader type, variation in slope with a
common midpoint makes the covariance negative. Variation in
midpoint with a common positive slope makes it positive.
The midpoint is the cue level at which the reader selects
either role with equal probability.

| Complete model population | Covariance from different slopes | Covariance from different midpoints |
|---|---:|---:|
| M-H01 | −0.013611 | +0.013611 |
| M-H02 | −0.020053 | +0.020053 |
| M-H03, equal types | 0 | 0 |
| M-H04, small effect | −0.000204 | +0.000204 |

All four pairs gave the same single-trial margins and same-level
repeat tables under both explanations. Pairing responses from
independent readers gave zero covariance in every case. The
frozen confirmation thresholds passed. An independent author
calculation rebuilt all 36 binary tables and matched them
exactly.

Correlated answers can make the two explanations agree even
in the opposite-level arm. With fixed trial margins and equal
weights, the three challenge populations first showed exact
overlap at absolute within-type covariance caps of 0.005625,
0.031111 and 0.109111. These are 1.00, 1.45 and 3.95 times
their independent covariance magnitudes. The proof gives
the first cap for any pair in this two-type construction.

## Scope and next test

These are complete model populations. The two trials must use
the same role-choice coding and the slope comparison requires
symmetric cue placement about the common midpoint. A common
lapse rate is used in the examples. Reader-specific limits,
a mix of slope and midpoint variation, and dependence between
answers can change the sign. One must establish the cue
contrast and check the assumptions in each morphology condition.
This study gives no reader or corpus effect estimate.

In a future reading experiment, recruit readers and assign
two distinct transitive items to each person. Randomize readers
to the same-level or opposite-level assignments and balance
trial order and item families. Independently assign which
noun ending information is visible. Include a delayed or
separate-session opposite-level arm and a control that pairs
responses from different readers. Use independent item
families and two-way reader and item uncertainty. Test
whether the negative covariance becomes stronger when noun
endings are masked and is stable under a session break.
A strong change with trial adjacency would support a
short-term answer dependence explanation.

## Reproduction

Run `sh files/replay.sh` from the result directory. The replay
checks the frozen inputs, rebuilds the scores and repeats the
separate author calculations. Source documentation is in
`files/provenance/source.md`. Codex authored the study for
the SCI pilot, role grammar-2. The self-check is an author check.
