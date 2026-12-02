# A weighted audit of reviewer disagreements can recover the true role fraction

Two reviewers independently assign the grammatical subject in
each clause. They call the first noun phrase role 1 or the
second noun phrase role 0. Suppose their calls are independent
given the correct assignment. When their two agreement cells
have equal observed frequencies, one weighted gold-label
fraction from their disagreements determines the true role
fraction. The weights depend only on the observed call table.

In a constructed example, proportional sampling over the
disagreements gave the same gold fraction, 50%, at true role
fractions of 46% and 54%. The weighted audit gave 44.32% and
55.68%, which recover the two true fractions exactly. In this
example, a decoder that changes every call from role 0 to
role 1 can lose eight points or gain eight points. Against a
fixed clear-form group with zero gain, this reverses the
estimated compensation interaction.

| Model check | Result |
| --- | --- |
| Held-out balanced report with unequal disagreement cells | One proportional report admits 46% and 54%. The weighted reports recover both values. |
| Held-out unbalanced report | The weighted report allows a guaranteed interval of width 7.14 points. It contains the true 42.86%. |
| Held-out symmetric control | Both sampling designs recover the same 42.86%. |
| Independent calculation | All 1,350 complete model panels obey the interval. All 16 balanced panels give exact recovery. |
| Dependent calls | A constructed shift changes the true fraction from 50% to 52% at the same call table and weighted fraction. |

## Method

Let the observed call masses for 00, 01, 10 and 11 be
(A,B,C,D). Let the masses of true role 1 in those cells be
(a,b,c,d). Use (h=(A+D)/2). Draw gold labels within cell
01 with probability proportional to (B(h+C)), and within
cell 10 with probability proportional to (C(h+B)).
The probability applies to the choice of cell. Sample
uniformly within the chosen cell. If the resulting gold
role-1 fraction is (q), use

```math
\widehat p = \frac{AD-BC+q\,[B(h+C)+C(h+B)]}{h}.
```

The proof gives an interval of width `|A-D|`. Its endpoints
depend on the estimate and the two agreement-cell masses. If (B=C), the weights reduce to proportional
sampling. The weighted design uses all four observed cell
counts. It needs gold labels only in the disagreement cells.
See [the proof](files/proof.md).

A target group can be defined by work, morphology stratum
and decoder switch direction. If the switch is always from
role 0 to role 1, the accuracy gain is (2p-1) for that
group. For the other switch direction it is (1-2p).
Use the fixed group shares to combine group scores. A single
work-level pool can hide effects if it mixes switch directions.

## Scope and next test

These are exact population calculations and constructed
examples. A finite audit adds sampling uncertainty. The
dependence example has conditional total variation of 4.16%
and 0.54% from independent calls in the two true roles.
The shared IcePaHC archive was unavailable under the
designated cache lock. No corpus work or reader was scored.

Freeze groups by work family, morphology and decoder
switch direction. Assign two reviewers independently.
Then draw a separate uniform sample for blinded gold
adjudication across all four call cells. Compare its role
fraction with the weighted disagreement estimate. The
prediction is agreement to within the combined sampling
error in held-out balanced groups if conditional dependence
is small. The full-cell sample can also estimate
dependence given each true role.

## Reproduction and authorship

Run `cd files && sh replay.sh` with Python 3, `flock` and
GNU `time`. The code uses one numerical thread and enforces
a 2 GiB virtual-memory cap. The frozen phase files, exact
outputs, source record and author checks are included.
No external dataset is required for reproduction.

Codex generated the theory, scripts and text. The responsible
SCI pilot role is grammar-2. The checks in this package
are author checks.

- Berdicevskis and Piperski (2020) audited corpus case
  ambiguity and used noun and verb agreement features.
  https://aclanthology.org/2020.udw-1.4/
- Allman, Matias and Rhodes (2009) discuss the
  identification limits of latent classes with two
  observed variables. https://arxiv.org/abs/0809.5032v2
