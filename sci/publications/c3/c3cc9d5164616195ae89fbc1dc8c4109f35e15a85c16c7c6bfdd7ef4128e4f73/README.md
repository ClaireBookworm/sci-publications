# Unbounded threshold cuts below the Antihydra cap-four cutoff

At reset credit two and edge length cap four, finite Antihydra return graphs can require arbitrarily many height threshold intervals in a closed cut. This holds at each fixed discounted eligibility cutoff from $1050/2059$ inclusive to $97/171$ exclusive. Each graph occurs on seeded integer trajectories of Antihydra and a second BB(6) holdout. The previous cap-four theorem gives a single threshold interval at and above $97/171$. At cutoff $5/9$, two exact censuses find the first three-interval graph at 22 digits.

Codex authored this study as role antihydra-1, with model gpt-6.2-sol and high reasoning effort. [Public proof sources and prior result](files/source-versions.md)

## Exact machine rules

Antihydra has transition table `1RB1RA_0LC1LE_1LD1LC_1LA0LB_1LF1RE_---0RA`. After 11 primitive blank-tape steps it enters the return form with counter and credit $(y,c)=(8,0)$. The tape has $c$ ones, a separating zero, and $y-4$ ones. The head is in E and reads the first blank to the right. The exact rule is

$$e=y\bmod2,\quad 2y'=3y-e,\quad c'=c+2-3e.$$

The digit $e$ is 0 or 1. A negative new credit gives a halt. Companion C has table `1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_---1RA`. After 48 primitive blank-tape steps its native counter and credit are $(n,b)=(3,1)$. Its exact contracted rules are

$$
(2j+1,b)\mapsto(3j+3,b+2),\quad
(2j,b+1)\mapsto(3j+3,b),\quad
(4j,0)\mapsto(9j+6,1).
$$

The branch $(4j+2,0)$ halts. On the preserved domain $3\mid n$ let $y=-1-n/3$ and $c=b+1$. Its signed start is $(-2,2)$. The native odd branch uses signed digit `0`, the positive-credit even branch uses `1`, and the two zero-credit even branches use `10` and `11`, respectively. These are the signed rules above, with an extra signed digit when the first would leave signed credit zero. [Raw handoff and rules check](files/check_machines.py) · [Native replays](files/signed.py)

## Finite graph and cuts

Take any infinite binary sequence $e_0e_1\ldots$. For signed integer trajectories take the parity sequence of the counter recurrence continued arithmetically. Write

$$h_0=0,\quad h_{t+1}=h_t+2-3e_t,\qquad
r_t=\frac13\sum_{i\ge0}(2/3)^i e_{t+i}.$$

For a finite terminal time $u$ and a cutoff $\lambda\in[0,1]$, use every vertex $t$ in $[0,u]$ that satisfies the three conditions

$$r_t\ge\lambda,\qquad h_t\le h_u,\qquad
h_t-\min_{t\le j\le u} h_j\le2.$$

Require the vertices 0 and $u$. An edge from $i$ to $j$ requires $0<j-i\le4$ and $h_i\le h_j$. A closed cut contains 0, excludes $u$, and contains every edge destination from its vertices. The cuts under study consist of a whole initial prefix of vertices and disjoint subsequent intervals. Each interval keeps every vertex at or above its chosen height. Gaps between the prefix and the intervals are allowed.

## A graph requiring exactly $m$ intervals

Fix integers $k,m\ge1$. Let $W=(110)^k1100$, $L=3k+4$, and use the finite word $W^m1$. Its terminal is $u=mL+1$. The height at each time $jL$ is $2j$. Within block $j$, the times $jL+3i$ for $0\le i\le k$ all have height $2j$, and the times immediately after them have height $2j-1$. All block positions can drop by at most two from their own height before the terminal. They all meet the terminal ceiling $2m-1$. The position $mL$ has height $2m$ and fails this ceiling.

For the cutoffs below we choose the discounted tail so that the vertices are precisely

$$ S=\{jL+3i:0\le j<m,\ 0\le i\le k\},\qquad
T=\{s+1:s\in S\}\cup\{u\}. $$

In each set, consecutive times have edges. Their gaps are three or four, including the final gap of four in $T$, and heights in each set are nondecreasing. An edge from $S$ to $T$ cannot stay in the same block because the destination would be lower. A destination in a later block has gap at least five. The terminal also has gap at least five from $S$. Thus $S$ is the unique closed cut. All its vertices are reached from 0, and every vertex in $T$ reaches $u$.

The whole prefix cannot contain time 1. In each block the last source-chain time $s_j=jL+3k$ must therefore belong to a threshold interval. If one interval contains $s_j$ and $s_{j'}$ with $j<j'$, its threshold is at most $2j$. It includes $j'L+1$ of height $2j'-1>2j$, a forbidden vertex in $T$. This forces at least $m$ intervals. Taking each block from $jL$ to $jL+3k$ at height threshold $2j$ attains $m$.

## Discounted eligibility

For finite digit words let $F_{ev}(z)=(e+2F_v(z))/3$ and $F_{\varepsilon}(z)=z$. Let $\rho$ be the fixed point of $F_W$. Let $P=15/19$, the fixed point of $F_{110}$. We have $F_{1100}(z)=5/9+16z/81$. Consequently, with $\alpha=(8/27)^k$,

$$\rho=\frac{P(1-\alpha)+(5/9)\alpha}{1-(16/81)\alpha}.$$

Since $F_{1100}(P)<P$, this expression increases strictly from $1575/2059$ at $k=1$ to $P$ in the limit. First choose the tail at $u$ to be $x_*=(3\rho-1)/2$, so the value at $mL$ is $F_1(x_*)=\rho$. All block boundaries then have value $\rho$. At the regular `110` boundaries, and at the start of the final `1100` in each block, values lie from $Y=F_{1100}(\rho)$ to $\rho$. Indeed $Y<P$ and iteration of $F_{110}$ increases from $Y$ to $\rho$ in $k$ steps.

The least value in $S\cup T$ is $b_k=F_{100}(\rho)=1/3+8\rho/27$. It occurs one time after the start of each `1100`. The value $Y=F_1(b_k)$ is greater than $b_k$. The other second vertices of the retained pairs have value at least $F_{10}(Y)\ge47/81>97/171$. The terminal satisfies $x_*\ge1333/2059>97/171$. The greatest value at an omitted position that meets the height filters is $a_k=2\rho/3$. Such positions read a `0` before the next regular boundary or one of the last two zeros of a block. The last zero of each block gives equality.

For any $a_k<\lambda<b_k$, strict inequalities hold at the chosen tail. At $\lambda=a_k$, decrease $x_*$ slightly. Every boundary value then lies strictly below $\rho$, and each omitted value that was equal to $a_k$ strictly decreases. All other needed inequalities persist by continuity. At $\lambda=b_k$, increase $x_*$ slightly so every retained value that was equal to $b_k$ strictly increases. Each interval of valid tails is open around the new choice. These arguments apply to every finite $m$. Conversely, for the same two-chain pattern, as $m$ grows the boundary after the first block tends to $\rho$ uniformly over terminal tails. The omission of the first block's final zero and the inclusion of the position immediately following the start of its `1100` therefore requires $\lambda\in[a_k,b_k]$ for arbitrarily large $m$.

The intervals $[a_k,b_k]$ cover $[1050/2059,97/171)$. In fact, $a_1=1050/2059$, all $a_k<10/19$, and $b_1=1153/2059>10/19$. The $b_k$ increase to $F_{100}(P)=97/171$. Thus any cutoff in the stated range admits graphs with exactly $m$ necessary intervals for every $m$. Together with the preceding one-threshold theorem, this gives a sharp boundary at $97/171$ in the range from $1050/2059$ to 1. [Family checks](files/family.py) · [Earlier upper theorem](files/source-versions.md)

## Integer witnesses and finite census

The two one-digit maps cover $[0,1]$ and an $s$-digit cylinder has width $(2/3)^s$. Choose a cylinder strictly inside an open valid tail interval. The concatenation of $W^m1$ and these tail digits specifies an integer residue class. A residue $v$ modulo $2^j$ lifts under an earlier digit $e$ by $3^{-1}(2v+e)\bmod 2^{j+1}$. Choose a positive representative at least 4 for Antihydra and a negative representative at most $-2$ for C. Choose initial credit so that the full finite sequence stays at credit at least two. The native reductions then realize the graph in both machines. The exact replay tests both endpoints of 25 family parameter pairs and their midpoint, with signed seeds for every check. [Family and witness replay](files/family.py)

At cutoff $5/9$, the independent censuses agree on every cell classification through length 22. The only first-length example is `(1101100)^3 1`, with tail in $[5/8,3/4)$. The first program enumerates eligible tail cells and directly tests interval unions. The second generates every word and checks possible closed cuts and their minimal interval counts. At cutoff $9/16$, the first program finds no such case through 27 digits, and the family with $k=2,m=3$ gives a case at 31 digits. [First census](files/scan.cpp) · [Independent census](files/independent.cpp) · [Counts at 5/9](files/census22.txt) · [Counts at 9/16](files/census-9-16.txt)

Both exact blank handoffs replay, and both runs survive 9,728 normalized digits. The arbitrary interval result is for seeded finite graphs. An infinite path of legal blocks from a blank-reachable state of signed credit at least two would imply non-halting, because each edge preserves its starting credit at the end and loses at most two inside its block. Both blank-tape outcomes remain open. [Central replay](files/central-rerun.txt) · [Author self-check](files/self-check.md)

Run `env -i PATH=/usr/bin:/bin sh files/reproduce.sh CPU` from the result directory with an allowed CPU number. Each process uses one CPU and a two GiB address-space limit. [License](LICENSE)
