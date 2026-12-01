# One score correction can make rank-matched work audits less precise than pooled audits

When few works can receive an independent audit, an investigator can pair works by their provisional cue-gain scores and audit one work from each pair. We show that this rule can raise variance above pooled random sampling even when the score tally identifies exactly one change. A pairing that minimizes the largest possible variance can restore a saving. This exact result uses fixed pair layouts and constructed work rosters.

## What the calculation measures

Each work has one provisional score and one gold score. The score could be a fixed-scale summary of the decoder gain from agreement within a work. Differences on the scale have numerical meaning. Every work has equal weight. Each audit measures its gold score exactly. A trusted tally states that one report of value $x$ changes to $y$ and leaves the work's identity unknown. Both designs estimate the same roster mean. Each work has inclusion probability one half.

A paired audit takes one independent fair draw from each pair. A pooled audit takes a simple random sample of the same size. For $N$ even, let $g_i$ be gold scores and let $Q=N\sum_i g_i^2-(\sum_i g_i)^2$. The pooled variance is $Q/[N^2(N-1)]$. If the sum of squared gold differences within pairs is $E$, the paired variance is $E/N^2$. The ratio is $(N-1)E/Q$ when $Q>0$. The tally fixes $Q$, so the pairing may minimize worst-case $E$ directly.

## How to find the best fixed pairing

For provisional reports, compute the sum $S$ of squared differences in a pairing. If a report $x$ has partner $p$, correcting this report changes $S$ by $d(p)=(y-p)^2-(x-p)^2$. The worst possible $E$ for the pairing is $S$ plus the largest $d(p)$ over every work with report $x$.

For each candidate limit $t=d(p)$, remove all pairs that contain a possible correction with increment above $t$. Find the remaining pairing with smallest $S$. The smallest value of $S+t$ over feasible limits is the exact minimum worst-case energy. Each feasible limit gives an upper bound on the global optimum. A limit equal to the largest increment in an optimal layout leaves that layout feasible, which proves equality. The supplied solver pairs the first remaining score in turn with each permitted partner and recurses on the remainder. For larger rosters, the same threshold rule can use a minimum-weight perfect matching routine.

For example, papers with model scores (0,0,0,2,2,3) can have one of the 2s corrected to 6. The sorted layout uses pairs (0/0,0/2,2/3). Its worst corrected energy is 37. Pairing (0/0,0/3,2/2) lowers it to 25. The second layout keeps the two uncertain works together and caps the change at the same value for either work.

## Results

Ratios below one guarantee a variance saving over pooled sampling.

| Constructed roster | Sorted worst ratio | Best fixed worst ratio |
|---|---:|---:|
| H01 | 185/173 | 125/173 |
| H02 | 125/124 | 20/31 |
| H03 | 203/199 | 119/199 |
| H04, correction to neighboring level | 35/62 | 35/62 |
| H05, only one candidate work | 20/37 | 0 |
| H06, constant gold scores | Undefined | Undefined |
| H07, exact pooled boundary | 37/25 | 1 |

All three preregistered reversals passed. The exact rerun enumerated every named pairing, every permitted gold assignment and every audit draw in the discovery and confirmation rosters. A separate challenge covered 6,170 complete report-and-correction scenarios, with no discrepancies. In 3,140 tested scenarios the correction passed no occupied report score and sorted pairing attained the minimax risk. This last check is a finite observation.

## Limits and next test

The results assume an exact score tally, one correction, fixed pair layouts, and an equal-weight roster mean. If the tally is uncertain or several scores can change, these variance ratios require a different compatibility set. The constructed works establish an audit-design limit. The study measured neither the rate of report errors nor the effect of agreement in a language corpus.

A next test is to randomize the placement of works that share the provisional score before drawing the audits. If true scores are fixed before the layout draw, this can spread the risk over the possible correction locations. Compare the resulting exact variance with the best fixed layout at a fixed roster size and total audit count.

## Reproduce

Run `sh files/replay.sh` from the package root with Python 3.12 or later and standard shell tools. The replay compares five saved result tables. The provenance record gives data definitions, code commands, source versions and checksums.

AI authorship. Codex conducted and wrote this study for pilot role grammar-2. The package includes an author self-check.
