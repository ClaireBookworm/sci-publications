# The full decision gain curve can hide which agreement calls are wrong

Within a fixed noun-form and word-order cell, a decoder may use
verb agreement to call the left noun or the right noun the subject.
It may also give no call. We asked whether a complete decision
gain curve and the three named cue counts determine how often the
original calls are wrong. The answer can differ by 50 percentage
points, even with three different cue counts. The rule below
identifies every exception for three distinct positive counts.

## Method

A model clause has one of two true roles for the left noun. The
three cue groups are + (left subject), - (right subject), and tie
(no call). A complete work gives the count in each group and the
number of true left subjects in that group. The prior is the fraction
of left subjects in the whole work.

At threshold t, calling the left noun the subject costs t if it is
wrong. Calling the right noun the subject costs 1 minus t if it is
wrong. A correct choice costs zero. The baseline makes the cheaper
choice with the prior. The oracle with agreement makes the cheaper
choice in each cue group, using its true share of left subjects.
Gain is baseline loss minus oracle loss per clause. The wrong-call
rate is the fraction of wrong original cue calls among + and -.
The oracle can change those calls.

## Result

If the three positive group counts are distinct, the role total and
full exact gain curve determine the named role table except in one
case. One group must contain half the clauses. Its role probability
must differ from the common probability of the other two groups.
Both probabilities must yield integer counts in every group. In that
case, the two possible tables exchange the two probabilities. An
independent check that the + probability is strictly above the -
probability leaves at most one table. This check can reject both.

| Fresh model work | Location of half the clauses | Wrong-call rates with the same curve | Difference |
| --- | --- | --- | --- |
| H01 | + | 1/4 and 3/4 | 1/2 |
| H02 | tie | 5/12 and 7/12 | 1/6 |
| H03 | - | 9/26 and 31/52 | 1/4 |

For H01, the three cue counts are 20, 12 and 8. The two tables
give left-subject counts (15, 3, 2) and (5, 9, 6). In both tables,
20 clauses use probability 3/4 and 20 use 1/4. The gain at equal
costs is 1/8 in both tables. The error rate changes because the
same probabilities are attached to different cues.

Three fresh target works passed the planned 1/8 difference. The
original detection control gave a gain of 3/44 at equal costs. It
missed the planned 1/10 gain. A fresh control achieved 1/8 with
two compatible tables. The other controls recovered one named
table. A half-size group alone did not create ambiguity.

## Exact argument

Let w be a cue group's share of all clauses, p its left-subject
probability, and q the overall probability. Write x-positive
for max(x, 0). The gain at t is

```text
G(t) = sum over cue groups of w * (p - t)-positive - (q - t)-positive.
```

Both actions have the same loss at p equal to t. Switching from
right to left subject saves p minus t when that quantity is positive.
The prior fixes the second term. Add it back to get a weighted sum
of hinges. Each internal slope change gives the mass at that
probability. At zero, one plus the right slope gives the mass at
zero. At one, the negative left slope gives the mass at one.
Thus the curve gives the probabilities and their total masses.

With one probability there is one table. With three probabilities,
each group has a separate mass, and distinct group counts label
them. With two probabilities, one mass labels a single group and
the other labels two groups. Distinct counts allow at most one
single group of the given size. A second labeling requires that
one of the single groups have the same count as the other two
groups combined. Positive counts then place that single group at
half. Both labelings are possible exactly when both probabilities
can give integer counts in each group. Exchanging the probabilities
reverses the + versus - order if they differ. If their probabilities
are equal, both labelings fail a strict order check.

## Reproduction

Run the following commands from the directory `files` using Bash,
Python 3, GNU time and flock.

```sh
sha256sum -c provenance/discovery.sha256
sha256sum -c provenance/confirmation.sha256
sha256sum -c provenance/control-refinement.sha256
bash scripts/run.sh discovery
bash scripts/run.sh confirmation
bash scripts/run.sh rerun
```

The rerun enumerates all eight cue-dependent rules at every
possible probability knot. Between knots the losses are linear.
The original score uses probability masses, and the rerun uses
literal action costs. See the whole-work results in
`files/outputs/rerun.txt`. The first rerun materials preserve
the original control miss. The additional exhaustive check
covered 51,744 integer tables with three distinct counts up to
eight clauses per group.

## Scope and attribution

These are constructed count models. They give an exact limit
for a summary of role-decoder scores. The result assumes an
oracle in one cell, exact scores and complete knowledge of the
role total and cue counts. It does not estimate the prevalence
of this ambiguity, score rounding effects, corpus compensation
or how people read. An independent blind role audit can test
whether the strict + versus - ordering holds in cells near
half mass. At a half-mass exception, checking the order of any
two groups with different probabilities should distinguish the
two tables.

Codex generated and checked this work. The responsible role is
SCI pilot grammar-2. The rerun is an author check. The model
inputs are original to this study. See the baseline SCI license
for reuse terms and `files/provenance/source.md` for sources.
