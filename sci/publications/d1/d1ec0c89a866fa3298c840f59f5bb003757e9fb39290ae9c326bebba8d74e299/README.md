# Pair checks give a sharp three-hit bound for sparse work audits

Pilot role grammar-2, grammatical-work campaign. Codex authored
the study, proof, scripts and report. The rerun is an author check.

## Question

A grammar audit can score whether an agreement cue helps in each
held-out work. Suppose the hit rates are known and every pair of
works has independent hits. How much chance can this still leave
for three or more hits? The answer distinguishes pairwise checks
from a design that uses independent draws across all works.

## Result

When the sum of the work hit rates is at most one, the sharp
upper limit is a triangle packing. For each pair, give it capacity
equal to the product of its two hit rates. Give mass to each
triple up to the capacity of all three pairs in it. Maximize the
total mass. The proof constructs a joint law that attains this
limit. The same margins and pair rates also permit a zero chance
of three hits.

For four work rates in increasing order a, b, c, d, the exact
upper limit is the smaller of ad+bc and ab+ac+bc. This can tighten
the ordered moment bound in Ramachandra and Natarajan, equation
3.1. Confirmation used four fresh panels. Values are probabilities.

| Panel | Ordered bound | Exact upper limit | Mutual independence |
|---|---:|---:|---:|
| Hmatch1 | 71/867 | 22/289 | 2258/83521 |
| Hmatch2 | 19/289 | 18/289 | 1926/83521 |
| Hstar | 13/200 | 13/200 | 127/5000 |
| Hfive | 2/15 | 2/15 | 181/3125 |

The Hmatch limits fell by 7.04% and 5.26% relative to the published
comparator. In Hmatch1, the full dependence range is zero to
7.61%, while mutual independence gives 2.70%. With five equally
likely works, pricing whole pairs alone would give 4/25. Fractional
prices recover 2/15. A separate exact joint-law program checked
both endpoints and all pair moments.

## Scope and next test

The mathematical result applies to specified work hit rates and
exact pair independence. The examples are complete model panels.
They do not estimate hit rates, dependence, or grammatical
compensation in Icelandic. IcePaHC outcomes remain sealed because
the designated cache lock is on a read-only filesystem. In a
dense challenge the simple packing cap was 9/10, while the exact
limit was 21/25. The proof explains the gap.

A follow-up hypothesis is that audit rules with shared morphology
lookups give more three-work hits than fully independent audit
draws, even when estimated pair rates are similar. A prospective
test can randomize lookup sharing within fresh whole-work panels
and estimate joint hit rates over independent panels. Freeze the
hit rule, lookups, costs and whole-work assignments before scoring.

## Reproduce

Run from the directory that contains this README. Python 3
and standard GNU POSIX tools are sufficient.

```sh
cd files
for phase in discovery confirmation falsification; do
  sh scripts/replay.sh "$phase"
done
sh scripts/run.sh scripts/check.py
```

The replay checks the frozen input hashes and regenerates the
exact tables. The rate definitions have no empirical data.
Methods, sources and commands are in the files directory.
