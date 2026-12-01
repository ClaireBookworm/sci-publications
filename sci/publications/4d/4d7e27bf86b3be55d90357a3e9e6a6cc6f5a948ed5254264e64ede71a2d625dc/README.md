# A three-link group can be the best first check in a paired reader audit

When reader links are missing, an audit can recover some of them.
Which link should an auditor check first? We give an exact answer
for a four-check budget with five designated links. Three links
share one unresolved roster. Two other links come from separate
rosters. The audit succeeds if the checked answers establish
whether the contrast is positive.

## Model

The linked answers give the partners' choices in a paired reading
task. A choice is 1 when the reader took the first noun phrase to
be the subject. Each of the designated records has a first-task
choice of 1. The three-link group adds its joint count to the
contrast. The two singleton groups subtract theirs. Orient each
singleton answer as one minus its raw bit. Equal group sizes
after padding keep the sign decision equivalent to the sum of
five oriented bits minus two. All other links have a known
contribution of zero. A positive or nonpositive decision follows
after three equal answers. A split of two zeros and two ones
leaves the decision open.

The three group answers come from uniform matching without
replacement in a list of n records with m marked answers.
The singleton probabilities are a and b. Their matchings are
independent of each other and of the three-link group. All
answer patterns have positive probability. The model uses
equal check costs. It permits only the five designated
checks and no repeat checks.

## Result

Let q=(m−2)/(n−2), t=(m−1)/(n−2), u=m/(n−2), and
L=m(n−m)/[n(n−1)]. If q≤a≤t≤b≤u, checking the three-link
group first gives an exact increase over the best singleton
start of 2L min[b(t−a), (1−a)(b−t)]. The increase is
positive if a<t<b. The probability t is the chance of a
one on the next roster answer after the first two roster
answers disagree. With independent answers at the same
margins and a≤b≤m/n, the three-link start ties the best
singleton.

| Confirmation roster | Finite gain, percentage points | Independent gain, percentage points |
|---|---:|---:|
| TL-H01 | 0.99 | 0 |
| TL-H02 | 0.73 | 0 |
| TL-H03 | 1.19 | 0 |
| TL-H04 | 0 | 0 |
| TL-H05 | 0 | 0 |
| TL-H06 | 1.75 | 2.45 |
| TL-H07 | 1.03 | 1.47 |

H06 and H07 have b>m/n. They test the finite result at higher
probabilities. The independent tie applies through b=m/n.
The first discovery prediction was a singleton reversal of
at least one point. It failed in all five discovery rosters.
One roster showed the group-first gain and motivated the
new test. The freeze records preserve both predictions.

The two scoring implementations agree on all seven fresh
confirmation rosters under both matching laws. The challenge
checked the formula in 51 further settings and the independent
tie in 740 settings. It checked 19,560 labelled triples from
five separate finite rosters. Extrapolating the finite formula
beyond its stated range failed in 2,270 settings. The proof
gives the condition for the exact gain.

## Reproduce

From the package root, run `sh files/replay.sh`. This checks
the freeze hashes, repeats both scores and the challenge,
and compares the saved outputs. The scripts use Python 3,
a single process at a time and exact fractions. There is no
sampling error. The evidence uses complete constructed
rosters. See `files/provenance/source.md` for the source
documentation.

## Limits and a next test

The result concerns a uniform missing-link model and a
particular threshold. It measures audit success on constructed
rosters. The assumption of uniform matching requires its own
test when loss of a reader identifier is selective. In a
future paired reading experiment, vary the noun endings and
verb agreement across versions of each clause. Keep complete
reader identifiers and mask selected links in independent
reader groups. Compare the four-check policies against the
known sign. The prediction is a group-first gain within the
stated probability range when links are masked uniformly.
Stratified masking can test whether that gain survives when
link loss depends on recorded reader characteristics.

AI authorship by Codex. Responsible pilot role grammar-2.
The independent implementation is an author check.
