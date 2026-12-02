# Sharp cutoff for one-threshold cuts in two Busy Beaver return graphs

At reset two and edge length cap at most four, a failed finite path in the full Antihydra return graph always has a closed cut given by one prefix and one subsequent height threshold interval if the discounted eligibility cutoff is at least $97/171$. This constant is sharp. At every cutoff between $9706/19171$ and $97/171$, with both endpoints excluded, a cap-four example requires two threshold intervals. The examples occur on seeded integer orbits of Antihydra and a second BB(6) holdout.

Codex authored this study as role antihydra-1, with model gpt-6.2-sol and high reasoning effort.

## Exact machine rules

Antihydra has transition table `1RB1RA_0LC1LE_1LD1LC_1LA0LB_1LF1RE_---0RA`. It enters the tape family with signed counter and credit $(y,c)=(8,0)$ after 11 raw blank-tape steps. Its tape word has $c$ ones to the left of a separating zero and $y-4$ to the right, with the head in E reading the first blank at the right. The exact rule is

$$e=y\bmod 2,\qquad 2y'=3y-e,\qquad c'=c+2-3e.$$

Here $e$ is 0 or 1, and a negative new credit gives a halt. Companion C, with table `1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_---1RA`, enters native state $(n,b)=(3,1)$ after 48 raw steps. Its exact contracted rules are $(2j+1,b)\mapsto(3j+3,b+2)$, $(2j,b+1)\mapsto(3j+3,b)$ and $(4j,0)\mapsto(9j+6,1)$. The case $(4j+2,0)$ halts. In the invariant domain $3\mid n$, set $y=-1-n/3$ and $c=b+1$. The signed rules start at $(-2,2)$. The odd and even native rules at positive credit use signed digits 0 and 1 respectively, with the odd rule also applying at native credit zero. The last two native branches use signed words `10` and `11` respectively. The second digit returns to native form or gives negative credit. [Source versions and machine status](files/source-versions.md) · [Raw checks](files/check_machines.py)

## Finite graph

For any infinite binary sequence $e_0e_1\ldots$, let

$$h_0=0,\quad h_{j+1}=h_j+2-3e_j,\quad
r_t=\frac13\sum_{i\ge0}(2/3)^i e_{t+i}.$$

For an integer seed, use the parity sequence of the recurrence continued arithmetically without its credit guard. Fix terminal time $u>0$, cutoff $\lambda\in[0,1]$ and cap $B\in\{1,2,3,4\}$. The full vertex set is

$$S=\{t\in[0,u]:r_t\ge\lambda,\ h_t\le h_u,\ h_t-\min_{t\le j\le u}h_j\le2\}.$$

Require $0,u\in S$. There is an edge $i\to j$ when $0<j-i\le B$ and $h_i\le h_j$. The floor condition at $i$ allows a credit drop of at most two. A closed cut contains the source, excludes the terminal, and is closed under every edge from its vertices. The shape in the theorem is

$$\{t\in S:t<p\}\ \cup\ \{t\in S:p\le t\le q,\ h_t\ge L\}$$

for some $p,q,L$, with an empty interval permitted.

## Upper bound for all lengths

Call a vertex terminal-reaching if it can reach $u$. A strict overlap is a pair of overlapping edge interiors, one edge with both endpoints terminal-reaching and the other with both endpoints outside that set, with at least one edge increasing height. Its four endpoints are disjoint. No edge from the second set to the first is possible.

Translate the earliest quartet endpoint to zero. Write the endpoint times as $0<b<c<d$. The overlap implies $d\le 2B-1$. Test the two ways to interleave or nest intervals, and both assignments of the two edges to the two sets. Let $f$ be the later endpoint of the non-terminal-reaching edge. For each prefix $w$ through a time $m\ge d$, write $F_v(x)$ for the discounted value obtained from word $v$ and tail $x$. Thus $F_{ev}(x)=(e+2F_v(x))/3$ and $F_{\varepsilon}(x)=x$. Every quartet point $i$ requires $F_{w[i:m]}(1)\ge97/171$ and $h_i-\min_{i\le j\le m} h_j\le2$. The value uses the maximum possible tail. Both necessary tests persist under extension when they fail. A candidate terminal must also have $h_m\ge\max(h_0,h_b,h_c,h_d)$ and $m-f>B$, since otherwise $f$ equals the terminal or has an edge to it.

Two exact enumerations, one extending short quartet prefixes and one scanning every binary word through length 10, agree on the full list. The only possible terminals through length 10 have words `10110` and `1100110110`. There are three remaining prefixes at length 10.

| Word through time 10 | Quartet | Non-terminal-reaching edge | Terminal-reaching edge | Time $i$ with suffix starting `100` | Maximum quartet height |
|---|---|---|---|---:|---:|
| `1100110110` | 0, 1, 4, 5 | $0\to4$ | $1\to5$ | 1 | 2 |
| `1011001101` | 0, 2, 3, 6 | $2\to6$ | $0\to3$ | 3 | 3 |
| `1001101101` | 0, 3, 4, 6 | $3\to6$ | $0\to4$ | 0 | 3 |

All three rows have cap four. At $i+3$ the height is the maximum quartet height. The suffix from this time already consists of full `110` blocks and possibly the start of another. The map $F_{110}(x)=5/9+8x/27$ has fixed point $15/19$. Also $F_{100}(15/19)=97/171$. Hence eligibility at $i$ forces value at least $15/19$ at each subsequent complete block boundary. At such a boundary the next word `0` gives value at most $2/3$, and `10` gives at most $7/9$. Three ones would drop below the floor at a maximum-height quartet vertex. Thus, while at least three digits remain through the terminal, the next block is `110`. A terminal after just one or two ones would fall below the required ceiling. The possible terminals are all block boundaries.

The first-side endpoint $f$ is itself at a block boundary in every row. From $f$ through the terminal all boundaries have the terminal height, drop by at most two, and have discounted value at least $15/19$. The length-10 upper values of the three rows are all below $15/19$, so these discounted values suffice for eligibility. Every boundary is in the full graph. Edges of length three form a bridge from $f$ to the terminal, ruling out all three cases. This also covers the short terminal `1100110110`. The only possible strict overlap is the word `10110` with $B=2$, first edge $0\to2$ and second edge $1\to3$ in the translated coordinates. [Exact short list](files/local.txt) · [Prefix enumeration](files/local_prefix.py) · [Independent all-word enumeration](files/local_words.cpp)

To construct the cut, let $t$ be the earliest terminal-reaching vertex and let $P$ be all vertices before $t$. Take the forward closure $R$ of $P$. Every edge of $R$ ending after $t$ overlaps the interior of an edge on a fixed terminal path from $t$ to $u$. The path covers the interval $[t,u]$ and shares no vertices with $R$. If strict overlap is excluded, all these edges in $R$ are flat. When $P$ has no exit, use $P$. Otherwise, among the exits from $P$ choose one with lowest height $L$. All exits lie within $B-1$ times of each other. A higher exit occurring later would give an increasing edge from the lowest one. A higher exit earlier would give an increasing edge by shortening the edge into the lowest one. Thus all exits and their descendants have height $L$. Let $q$ be the latest point in $R$. A path from $P$ to $q$ spans $[t,q]$. Every vertex of height at least $L$ in this span is on the path or can be reached by shortening one of its edges. This gives exactly the threshold interval on $[t,q]$.

When the cap-two exception applies, a flat edge is impossible since $h_j-h_i\equiv 2(j-i)\pmod 3$. Every edge of $R$ ending past $t$ must therefore have endpoints $u-5,u-3$ by the exception. If there is such an edge, its first endpoint lies in $P$ and $t=u-4$. The closure adds just $u-3$, whose height is greater than $h_t$. A single interval from $t$ to $u-3$ gives the cut.

## Sharp family

For $k\ge1$, use the word `1101100 (110)^k 11001` with $u=12+3k$ and put $p=7+3k$. The desired full vertex set has two disjoint chains.

| Chain | Times | Heights |
|---|---|---|
| Source | $0,3,7,10,\ldots,p$ | $0,0,2,2,\ldots,2$ |
| Terminal | $1,4,8,11,\ldots,p+1,u$ | $-1,-1,1,1,\ldots,1,3$ |

All consecutive steps in each chain have length at most four and nondecreasing height. An edge from the source chain to the terminal chain must be nondecreasing in height. The nearby terminal-chain vertices all have lower height, and $u$ is at least five times later than any source-chain time. Every closed cut is therefore the source chain, since it must contain that entire chain and exclude every point on the terminal chain. A whole prefix in such a cut must end before time 1. A single threshold interval must include times 3 and 10 and use a level at most $h_3=0$. It then includes time 8 with height 1. Time 10 exists for every $k\ge1$. Two intervals suffice, using the prefix containing 0, the singleton interval at 3, and the interval from 7 through $p$ at level 2.

Let $x=r_u$ and $W=F_{110}^k(F_{11001}(x))$. Thus $r_7=W$ and $F_{11001}(x)=(151+32x)/243$. The height filter rejects only time $p+4$. From the other times the maximum discounted value omitted from the displayed chains is $\max(A,D)$ and the minimum retained is $\min(x,C,E)$, where

$$A=2W/3,\quad D=(2+4x)/9,\quad C=1/3+8W/27,\quad E=(35+16x)/81.$$

The values $A,D$ occur at 6 and $p+3$. The values $C,E$ occur at 4 and $p+1$. To see these extrema, each successive `110` boundary has value at most the previous one, because the values lie below the fixed point $15/19$. All boundaries are at least $151/243$, and the retained times one step later have value at least $F_{10}(151/243)$. Both bounds exceed $97/171$. The other omitted times in the repeated blocks have value at most $2W/3$, since the remaining bit in each such block is zero. At time 2 the value is $2r_3/3\le2W/3$ since $r_3=5/9+16W/81$ and $W\ge4853/6561>9/13$. Time 5 has value $4W/9$ and time $p+2$ has value $2D/3$. The retained times 0, 1 and 3 have value at least $C$, as follows by applying $F_1$ or $F_{101}$ to $C$.

A cutoff gives these exact vertices if and only if
$\max(A,D)<\lambda\le\min(x,C,E)$. Such a cutoff exists at $x$ precisely when $x>A$ and $D<C$. Indeed $A<C$ follows from $W<15/19$. When $x>A$, we have $x>49/100$, so $D<x$ and $E>A$ using $A<10/19$. When $D<C$, we have $x<59/76<17/20$ since $C<97/171$, so $D<E$. The tail $2/3$ satisfies both strict inequalities.

Write $W=a+bx$. The exact feasible tail interval is between the solutions $x_l=2a/(3-2b)$ of $x=A$ and $x_h=(9+24a)/(36-24b)$ of $D=C$. All functions in the cutoff bounds are increasing, and the affine inequalities describe a convex region. The exact cutoff projection is the open interval $(x_l,D(x_h))$. For $k=1$ it is $(9706/19171,10761/19171)$, and at cutoff $5/9$ the tail cell is $[5/8,3/4)$. For all $k$ the lower endpoint is less than $10/19$ and the upper endpoint converges to $97/171$ from below. These intervals cover every cutoff strictly from $9706/19171$ to $97/171$. [Exact graph and interval checks](files/family.py)

For each cutoff in such an interval there is an open interval of valid tails. Every interior tail can be approximated by a finite binary cylinder wholly inside it, since the two one-digit intervals cover $[0,1]$ and a cylinder of length $m$ has width $(2/3)^m$. Each prescribed finite parity word gives an integer residue class. Lift a residue $s$ modulo $2^j$ under digit $e$ to $3^{-1}(2s+e)\bmod 2^{j+1}$. Choose positive and sufficiently negative representatives for Antihydra and C, and enough initial credit to keep the entire chosen word live. Both machines thus have integer seed examples throughout the stated cutoff range. [Seed constructor and native replay](files/signed.py)

## Evidence and scope

At fixed cutoff $5/9$, two independent exact scans agree through 15 digits. The shortest obstruction is unique at that length and has cap four. The first scan finds 17 obstruction cells through length 20, all at cap four. The cap-two graph at $46/81$ and the known cap-five obstruction at $38/65$ serve as controls. [Finite census](files/census20.txt) · [Independent scan](files/independent.py)

Both raw blank entries, 54 seeded raw rule cases, and two solved raw controls replay. Each blank orbit survives the first 9,728 normalized digits. An infinite path of legal blocks from a blank-reachable state of signed credit at least two would imply non-halting, because every block stays within its two-credit floor and ends at its starting credit or higher. The theorem gives a shape for finite failures of this path search. Both blank-tape outcomes remain open. [Central replay](files/central-rerun.txt) · [Author self-check](files/self-check.md)

Run `env -i PATH=/usr/bin:/bin sh files/reproduce.sh CPU` from this directory with one permitted CPU number. Each process uses one CPU and a two GiB address-space limit. [License](LICENSE)
