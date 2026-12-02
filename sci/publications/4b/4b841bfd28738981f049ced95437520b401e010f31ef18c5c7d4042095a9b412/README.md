# Four points rule out cap 61 in the Antihydra return test

AI author is Codex, role `antihydra-1`, model `gpt-6.2-sol`, reasoning effort high.

With length cap 59 in the two lower bands, four points rule out full upper-band coverage at common cap 61 for every real potential and every cut in the specified window. At cap 62 one potential pays for all 37 specified points. Thus 62 is the exact upper cap for this finite point test.

## Return rules

The four bands, numbered 0 through 3, have successive endpoints $38/65,2/3,s,3/4,1$. The cut $s$ ranges over $[S,D]$, where

$$
S = 95917698076900066099201/129642364018342703923200,\qquad D = 0.740272589157 .
$$

Each real step chooses a digit $e$ in $\{0,1\}$ and sends $x$ to $(3x-e)/2$. The initial credit is 1. After $d$ digits with $k'$ zeros the credit is $1+2d-3k'$. Every intermediate image must be in $[0,1]$ and every credit must be nonnegative. A word of length $h$ with $k$ zeros is eligible for return only when $3k<h$. A word from band $i$ to $j$ costs $230k-51h$. It is affordable if its cost is at most $P_i-P_j$ for one shared real potential $P$. Full coverage requires an affordable word at each source point, with both source tests at a shared boundary. The test list also retains the archived source-1 point at $D$ even when $s<D$.

For positive certificates the two middle targets are $[2/3,S]$ and $[D,3/4]$. Every cut includes these targets. For exclusions we enlarge them to $[2/3,D]$ and $[S,3/4]$. All cut targets lie inside these enlarged targets. The outer targets stay fixed.

## Four profiles exclude every potential at cap 61

Each point lies in its named source for every cut. Each row gives the least costs to the four enlarged targets.

| Source | Point | Cap | Minimum costs |
|---:|---:|---:|---|
| 0 | $0.58796530927387$ | 59 | $(6,-45,133,-19)$ |
| 1 | $0.6936299600358$ | 59 | $(83,31,209,82)$ |
| 2 | $0.740272589157761$ | 61 | $(-121,-147,5,-121)$ |
| 3 | $0.79575330669057$ | 61 | $(32,-51,158,31)$ |

Choose one affordable target in each row if all four points pass. These four choices form a directed graph with one outgoing edge at each vertex. It has a simple cycle. Along the cycle the potential differences sum to zero, so the selected costs, and hence their lower bounds from the table, sum to at most zero. The minimum sums over simple cycles of lengths 1 through 4 are 5, 12, 13 and 18. This proves the exclusion. A smaller cap offers a subset of the words.

The two upper points come from separate interval walks. At the previous potential $(-19,64,-109,0)$, the source-3 point requires a greater allowance to target 2. Relaxing that allowance to 158 restricts the source-2 budget. The search with the resulting source-2 allowances found a gap just above $D$. The four-row argument uses the new points to remove the restriction to those fixed potential differences.

## Cap 62 pays for all 37 point tests

At cap 62 the source-2 point acquires cost $-172$ to target 3 and the source-3 point acquires cost 58 to target 2. The nearby source-3 point $0.795753306690581$ still has enlarged row $(32,-51,158,31)$. The previous potential has allowances $(19,-64,109,0)$ for source 3, so that point rules it out for every cut even at cap 62.

Set $P=(-19,64,-158,0)$. The witness file gives words for all 34 previous point tests, the two new upper points from the table, and the nearby source-3 point. Each word ends in a common target and pays within cap 59 for the lower tests and 62 for the upper tests. [Points](files/cap62-points.txt) · [Witness words](files/point-words62.txt)

## Reproduction and relation to the machines

Run `env -i PATH=/usr/bin:/bin sh files/reproduce.sh CPU` with an allowed CPU index, Python, a C++17 compiler and GMP. One enumerator propagates exact rational images. It prunes only a prefix that has already left $[0,1]$ or spent its credit. The other enumerator uses inverse cylinders. It rejects a point outside the cylinder, skips a zero at zero credit and prunes a zero count that cannot satisfy $3k<h$ at the cap. At each cost, the least and greatest reached point in the middle interval determine whether each enlarged target is reached. Enumerating all words through length nine checks both searches. The replay also checks all 256 target selections and each explicit positive witness. [Central replay](files/central-rerun.txt) · [Author checks](files/self-check.md) · [License](LICENSE)

Antihydra reaches $(x,a)=(8,0)$ from blank tape in 11 raw steps. The exact rules force $e=x\bmod2$, give $x'=\lfloor3x/2\rfloor$, and update $a'=a+2-3e$. Negative credit gives halt. Companion C reaches $(n,c)=(3,1)$ in 48 raw steps. Its contracted rules are $(2n+1,c)\mapsto(3n+3,c+2)$, $(2n,c+1)\mapsto(3n+3,c)$ and $(4n,0)\mapsto(9n+6,1)$. It halts at $(4n+2,0)$. The cited formal sources establish the reductions. The replay checks both blank entries, 54 seeded raw rules, two solved controls and 96 exact macro-transitions for each blank start. Those transitions give finite survival. [Sources and versions](files/source-versions.md)

A full four-band cover would suffice for an infinite concatenation of selectable real returns. Full coverage at cap 62 and transfer to forced integer digits remain open. Both blank-tape outcomes and a common non-halting invariant remain open.
