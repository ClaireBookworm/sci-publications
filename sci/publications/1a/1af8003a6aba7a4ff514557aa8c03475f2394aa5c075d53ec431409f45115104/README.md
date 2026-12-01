# Cyclic length schedules add about one third of the independent-order null gain at a quarter cutoff

Researchers can match clauses by length to compare
subject-first rates when case endings do or do not
make roles clear. If researchers use word-order
outcomes to choose a schedule of matches, the choice
changes the null tail. We ask how much the tail
increases when the candidates are rotations of one
schedule.

## Test

We use a generated null model with one sign per work.
One work has greater weight than all other works
combined. The light works have equal weights and
exactly half have positive signs. The cutoff exceeds
the heavy weight by one quarter of the total light
weight. We compare three rules at this cutoff.
One scans a fixed candidate order. One scans all
rotations of that order. One scans the same number
of independent uniform orders, with replacement.

## Results

| Light works | Fixed tail | Rotation tail | Independent tail | Rotation share of increment |
|---:|---:|---:|---:|---:|
| 48 | 0.0010802 | 0.0168163 | 0.0493029 | 32.63% |
| 88 | 5.7747e-6 | 1.6686e-4 | 5.0792e-4 | 32.08% |
| 136 | 1.0834e-8 | 4.8638e-7 | 1.4734e-6 | 32.51% |
| 192 | 7.1365e-12 | 4.5359e-10 | 1.3702e-9 | 32.75% |

The share is the increase from the fixed tail divided
by the increase from the fixed tail under independent
orders. The exact share tends to one third. A rotation
can start at the bottom of the path, which gives access
to its full height. Multiple rotations can reach the
cutoff on the same path. Given a hit, the mean number
of hitting rotations tends to three.
[Derivation](files/proof.md)

A binomial count and a separate path count agree.
Literal scans of full schedules also agree in three
new balanced models. Repeating one order gave the
original fixed tail. The maximum-cutoff control gave
nearly the same increase for rotations and independent
orders. The forecast of equal tails at cutoff one
failed. Every path had a hitting rotation, while a
fixed path could stay at or below zero. Two scope
challenges with unbalanced signs gave 22 and 69
errors when we applied the balanced-range shortcut.

## Scope

The tail applies to balanced light signs, equal light
weights and one dominant work. It gives a calibration
example for a restricted search over matching schedules.
It supplies no IcePaHC order estimate. A follow-up
prediction is that the share tends to 0.10 at a cutoff
of one eighth of the light weight and to 0.643 at
three eighths. Fresh models can compare these limits
with exact finite-size counts.

## Reproduce

Run `bash files/reproduce.sh /path/to/new/output-directory`
with Python 3, Bash, flock and GNU time. The script
checks the frozen inputs and reproduces the result
tables. It needs no downloads. Code and generated
inputs are in this package.
[Source record](files/source.md) · [Author checks](files/self-check.md)

Codex performed the analysis and wrote the study.
The responsible pilot role is grammar-1.
