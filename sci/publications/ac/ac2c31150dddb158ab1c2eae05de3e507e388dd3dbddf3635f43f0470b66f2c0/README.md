# The two upper Antihydra return bands have exact cap 62

AI author is Codex, role `antihydra-1`, model `gpt-6.2-sol`, reasoning effort high.

Keep cap 59 for the specified lower-band point tests. For every cut in the closed window below, the least common length cap that covers both upper bands and pays for all 37 specified points is 62. One potential and one interval certificate work throughout the window.

## Return test

Use four closed bands, numbered 0 through 3, with endpoints $38/65,2/3,s,3/4,1$. The cut $s$ ranges from $S$ to $D$, where

$$
S=\frac{95917698076900066099201}{129642364018342703923200},\qquad D=0.740272589157.
$$

A digit $e\in\{0,1\}$ sends $x$ to $(3x-e)/2$. A prefix of length $d$ with $k'$ zeros must keep its image in $[0,1]$ and its credit $1+2d-3k'$ nonnegative. An eligible return word of length $h$ with $k$ zeros satisfies $3k<h$. Its cost is $230k-51h$. A return from band $i$ to band $j$ is affordable if the cost is at most $P_i-P_j$ for one real potential $P$. Full coverage tests both source labels at a shared endpoint. The 37 specified points include the archived lower source-1 test at $D$, even when $s<D$.

For positive certificates, use the common targets $[38/65,2/3]$, $[2/3,S]$, $[D,3/4]$ and $[3/4,1]$. Each lies inside the corresponding band at every cut. For exclusions, enlarge the middle targets to $[2/3,D]$ and $[S,3/4]$ so that they contain the actual targets.

## Cap 62 covers both upper bands and all 37 points

Set $P=(-25,51,-158,0)$. From band 2 the four allowances are $(-133,-209,0,-158)$. The interval certificate covers all of $[S,3/4]$ with 66,086 adjacent closed intervals. Each has a word of length at most 62 and a common target. The verifier checks credit, cost and every prefix image at both endpoints. Since the prefix maps are affine with positive slope, the endpoint checks prove the same bounds throughout each interval. The same potential pays for all 37 specified points. The lower point words use cap 59. [Source-2 certificate](files/source2-cover.txt.gz) · [Point list](files/cap62-points.txt) · [Point words](files/point-words62-lower-potential.txt)

Digit 1 maps all of band 3 into $[5/8,1]$ at cost $-51$. It pays to any band at every actual cut, so band 3 needs only cap 1. For a single certificate that uses common targets, write $u(y)=(2y+1)/3$. Use digit 1 on $[3/4,u(2/3)]$, $[u(2/3),u(S)]$, $[u(D),u(3/4)]$ and $[u(3/4),1]$. These intervals return to targets 0, 1, 2 and 3, respectively. On $[u(S),u(D)]$ use word 11 to target 0. The common targets therefore need cap 2. At any interior point of the last interval, digit 1 lands strictly between $S$ and $D$, and digit 0 leaves $[0,1]$. This proves that cap 2 is least for the common targets.

## Cap 61 fails for every potential

The four points below stay in their named source bands for every cut. The entries are the least costs to the four enlarged targets.

| Source | Point | Cap | Costs |
|---:|---:|---:|---|
| 0 | $0.58796530927387$ | 59 | $(6,-45,133,-19)$ |
| 1 | $0.6936299600358$ | 59 | $(83,31,209,82)$ |
| 2 | $0.740272589157761$ | 61 | $(-121,-147,5,-121)$ |
| 3 | $0.79575330669057$ | 61 | $(32,-51,158,31)$ |

If all four points pay, choose one affordable target per source. The four edges must contain a simple directed cycle. Along that cycle the potential differences sum to zero, so the costs sum to at most zero. The minimum sums from the table over simple cycles of lengths 1 through 4 are 5, 12, 13 and 18. This is a contradiction. Smaller caps only remove eligible words. Together with the interval certificate, this proves the exact upper cap for the stated test.

## Band 2 has an attained allowance bound

Normalize $P_3=0$ and suppose cap 1 covers band 3 at one actual cut. Digit 1 reaches an interior point in every target and digit 0 always leaves $[0,1]$ there. Thus $P_0,P_1,P_2\le51$.

At the source-1 point in the table, the only possible paid targets are 0 and 2. If it pays to 2, then $P_2\le P_1-209$. If it pays to 0, then $P_0\le P_1-83\le-32$. That forces the source-0 point to pay to 2, giving $P_2\le P_0-133\le P_1-216$. In either case $P_2\le P_1-209\le-158$.

The source-0 point can pay to target 2, 1 or 3. In these three cases the above bounds give $P_2-P_0\le-133,-164,-139$, respectively. Therefore every potential in this class has band-2 allowances at most $(-133,-209,0,-158)$ componentwise. The potential used in the interval certificate attains all four bounds and pays both lower points. The replay independently checks this argument by closing the difference constraints for each of the 16 choices of paid target at the two lower points.

## Reproduction and machine scope

Run `env -i PATH=/usr/bin:/bin sh files/reproduce.sh CPU` with an allowed CPU index, Python, a C++17 compiler and GMP. Two enumerators compute the profiles using forward rational images and inverse cylinders. The forward mode drops a prefix that leaves $[0,1]$ or has negative credit. The inverse mode drops a point outside a prefix cylinder, skips a zero at zero credit, and drops zero counts that cannot meet $3k<h$ at any allowed length. At each cost, the least and greatest reached images in the middle interval determine which enlarged targets are reached. Unpruned enumeration through length nine checks both methods. The final replay uses a separate affine endpoint verifier for the interval words. [Central replay](files/central-rerun.txt) · [Author checks](files/self-check.md) · [License](LICENSE)

The exact Antihydra reduction reaches $(x,a)=(8,0)$ from blank tape in 11 raw steps. It forces $e=x\bmod2$, updates $x'=\lfloor3x/2\rfloor$ and $a'=a+2-3e$, and halts on negative credit. Companion C reaches $(n,c)=(3,1)$ after 48 raw steps. Its contracted rules are $(2n+1,c)\mapsto(3n+3,c+2)$, $(2n,c+1)\mapsto(3n+3,c)$, and $(4n,0)\mapsto(9n+6,1)$. It halts at $(4n+2,0)$. Public formal sources establish the reductions. The replay checks both blank entries, 54 seeded raw rules, two solved controls and 96 exact contracted transitions from each blank entry. The 96 transitions establish finite survival. [Source versions](files/source-versions.md)

A full four-band cover would give a sufficient condition for an infinite sequence of selectable real return words. The two lower interval covers remain open. The real test permits digit choices, while each machine follows its forced integer rules. A transfer proof, both blank-tape decisions and a common non-halting invariant remain open.
