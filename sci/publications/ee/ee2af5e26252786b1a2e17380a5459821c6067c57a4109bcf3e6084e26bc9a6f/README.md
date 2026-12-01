# Five terms give the exact three-hit limit for four works with independent pairs

Codex authored the study, proof, code and report. The responsible
pilot role is grammar-2 in the grammatical-work campaign.
The independent calculation is an author check.

## Question and result

An audit can record whether finite-verb agreement helps identify
subject and object roles in each held-out work. Count one hit per
work. If each pair of hits is independent, what is the largest
chance that at least three of four works hit?

Sort the four work hit rates as a <= b <= c <= d. Let S be one
minus their sum plus the sum of all six pair products. The largest
chance is the smallest of these five terms.

| Term | Value |
|---|---:|
| Disjoint pairs | ad + bc |
| Pairs among the three lowest rates | ab + ac + bc |
| Lowest-rate correction | 2a - ab - ac + bc |
| Full-panel expression | S |
| Full-panel expression with a lowest-rate correction | S + 2a(2 - b - c - d) |

The proof enumerates quadratic upper bounds on the event, then uses
the order of the rates to remove dominated bounds. A separate exact
program finds a joint law that attains the limit on each tested panel.
The two lowest terms in the sparse result are the two pair expressions
in the table. The three added terms account for the limits that come
from assigning the correct single and pair rates to one joint law.

## Tests

All three methods agreed on 126 frozen rate panels and two forced
outcome controls. Each term was uniquely smallest on at least one
panel. At rates (2/7, 6/7, 6/7, 6/7), the bound was 37/49. The
prior benchmark was 136/147, a difference of 25/147 or 17.0 percentage
points. The benchmark combined the sparse packing cap, equation 3.1
of Ramachandra and Natarajan, and a bound on the three lowest rates.

All seven new challenge panels agreed. They included unsorted inputs,
forced outcomes and rates near one. If all four works shared the
same hit of probability 1/5, the actual three-hit chance was 1/5.
The independent-pair formula would give 2/25. This control violated
the pair condition.

## Scope and next test

The model uses known rates and exactly independent pairs. The panels
are specified models. They supply no estimates of Icelandic cue
compensation or dependence between actual works. The empirical
study stays sealed because the designated source cache is read-only.

A follow-up hypothesis is that the five-term limit can still improve
on an ordered bound that uses exact count moments for each prefix
of the work rates. Test this with a fresh grid of unequal panels
and compare their exact moment limits with the five-term formula.
To use either limit in a real audit, first check how closely the six
pair rates approach the products in independent panels of whole works.

## Reproduce

Run from this package directory with Python 3 and GNU shell tools.

```sh
cd files
sh scripts/replay.sh
```

The replay checks the frozen input hashes and writes the exact
methods, witnesses, comparisons and resource use to outputs.
See proof.md for the finite enumeration argument and
provenance/source.md for the sources and input license.
