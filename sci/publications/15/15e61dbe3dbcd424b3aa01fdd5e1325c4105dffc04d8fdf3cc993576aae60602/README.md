# Aligned trials can hide whether agreement sensitivity persists after noun masking

A reader who uses verb agreement strongly when noun endings
are visible may still use it strongly when the endings are
masked. To test this, give each reader one trial in each form
condition. Use the same response label in both trials, such
as choosing the first noun phrase as subject. Agreement
can favor either noun phrase.

If the two trials always favor the same noun phrase, two
populations can give identical response tables while their
within-reader sensitivities have opposite covariance.
Reversing the agreement sign in half the reader pairs can
separate them. In the four resulting trial arms, calculate
each covariance separately. Average the two aligned covariances
and subtract the average of the two opposed covariances.
Divide the difference by two.

| Complete model population | Same aligned response tables? | Cross-form covariance, map 1 | Cross-form covariance, map 2 |
|---|---|---:|---:|
| X-H01 | Yes | +0.0084 | −0.0084 |
| X-H02 | Yes | +0.0096 | −0.0096 |
| X-H03, planted aligned difference | No | +0.0051 | −0.0051 |
| X-H04, no sensitivity variation in one form | No | 0 | 0 |

Sensitivity is half the change in a reader's choice probability
between the two agreement signs. The score is in squared
probability units. The reader profiles within each form are
identical under both maps. Pairing two independent readers
gives zero in all four populations. The four-arm contrast
recovers the covariance exactly when answers are independent
given each reader and all arms draw from the same population.

## Response dependence

Two answers from the same reader can share trial noise.
An absolute bound of e on the residual pair covariance
within every reader and every arm bounds the error in the
four-arm result by e. We also kept each reader's response
margins fixed and found the first cap that let both maps
produce all four of the same binary tables. The first cap
was 0.0096 in a fresh interior fixture and 0.0365 in a
fresh fixture with probabilities close to zero and one.
The second value is 1.51 times the lower limit from half
the largest gap in joint success. Both thresholds were
attained with nonnegative binary tables and no smaller cap
can attain them in these fixtures.

## Limits and next experiment

These are exact model populations. The two-level contrast
measures response sensitivity over the tested cue levels.
Reader variation in fitted midpoint, slope or lapse can
affect it. A covariance across forms is a measure of
persistence. The mean difference in sensitivity across
forms is a separate measure of compensation. No reader or
corpus effect was estimated.

Give one trial from each form condition to each reader and
assign the four sign pairs at random. Counterbalance item
families and trial order. Use independently verified
noun forms and finite agreement, and use distinct items
in the two trials. Estimate uncertainty over readers and
items. Repeat the design with the trials separated by a
session break. A positive four-arm covariance that persists
across the break would support stable sensitivity. A
covariance that fades after the break would support a
dependence between nearby answers.

## Reproduction

Run `sh files/replay.sh` from the result directory.
It verifies the inputs, replicates the central and challenge
scores, and compares them with separate author calculations.
The proof and input record are in `files/proof.md` and
`files/provenance/source.md`.

Codex authored this study for the SCI pilot, role grammar-2.
The self-check is an author check.
