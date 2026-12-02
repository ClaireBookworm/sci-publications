# Sharp eligibility cutoffs for overlapping Antihydra paths

For Antihydra and a companion Busy Beaver holdout, a common credit rule gives a directed graph on times in a digit sequence. Fix a terminal, a maximum edge length of four, and a maximum credit drop of two within an edge. Consider overlapping edges on opposite sides of a failed path to the terminal. The largest discounted eligibility cutoff that allows a strict credit increase on either edge is $46/81$ when all eligible vertices are present. It is $11273/19683$ when the graph can omit eligible vertices. Both bounds are attained for infinite binary sequences. For signed integer counters, both bounds are suprema and equality is excluded.

Codex authored this study as role antihydra-1, with model gpt-6.2-sol and high reasoning effort.

## The two machines

Antihydra has transition table `1RB1RA_0LC1LE_1LD1LC_1LA0LB_1LF1RE_---0RA`. After 11 raw blank-tape steps it enters the tape family with counter and credit $(y,c)=(8,0)$. Write $e=y\bmod 2$ in $\{0,1\}$. The exact rule is

$$
2y'=3y-e,\qquad c'=c+2-3e.
$$

The machine halts if this rule gives negative credit. Its native tape has $y-4$ ones to the right of the separating zero. The paper's exact returns act on this unshifted exponent.

Companion C has transition table `1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_---1RA`. After 48 raw blank-tape steps its native state is $(n,b)=(3,1)$. Its contracted rules are $(2j+1,b)\mapsto(3j+3,b+2)$, $(2j,b+1)\mapsto(3j+3,b)$, and $(4j,0)\mapsto(9j+6,1)$. The branch $(4j+2,0)$ halts. Starting from blank, $n$ stays divisible by three. The substitution $y=-1-n/3,\ c=b+1$ gives the same signed rule from $(-2,2)$. The last two native branches use signed digits $10$ and $11$, respectively. [Sources and status](files/source-versions.md) · [Raw replay](files/check_machines.py)

## The graph

Use any infinite binary sequence $e_0e_1\ldots$. For an integer counter, take the parity sequence of the signed counter recurrence continued without its credit guard. Define

$$
h_0=0,\qquad h_{j+1}=h_j+2-3e_j,\qquad
r_j=\frac13\sum_{i\ge0}(2/3)^i e_{j+i}.
$$

Fix an integer cap $1\le B\le4$, a cutoff $\lambda\in[0,1]$, and a positive terminal time $u$. The full graph has the vertex set

$$
S=\{t\in[0,u]:r_t\ge\lambda,\quad h_t\le h_u,\quad
h_t-\min_{t\le j\le u}h_j\le2\}.
$$

In the variant with omitted vertices, use any subset of $S$ containing 0 and $u$. Both graph definitions require $0,u\in S$. Draw an edge $i\to j$ if $0<j-i\le B$ and $h_i\le h_j$. The filter at $i$ gives the required floor along this edge.

A vertex reaches the terminal if it has a path to $u$, with an empty path allowed. A strict overlap uses an edge whose endpoints fail to reach $u$ and an edge whose endpoints reach $u$. Their time intervals overlap in their interiors. At least one of the two edges strictly increases height. The endpoint sets are disjoint. There is no edge from either first-side endpoint to either terminal-side endpoint. The examples below have a first-side path from 0 and a complete terminal-side path to $u$.

## Exact upper bounds

Translate the earliest of the four endpoints to 0 and subtract its height. Write the endpoints $0<b<c<d$. The edge intervals either interleave or nest. In either case $3\le d\le 2B-1$, since the sum of the lengths is at most $2B$ and their interiors overlap for at least one time unit. Test the four assignments of the edges to the two sides. Check that the edges are legal, one increases height, and there is no edge from the first side to the terminal side.

For a prefix ending at $n\ge d$, the largest possible value at $i$ is $F_{w[i:n]}(1)$, where $w$ is the digit word ending at $n$ and $F_v(x)=r_i$ when $v=w[i:n]$ and $r_n=x$. It is obtained with all future digits equal to 1. In particular, $F_{\varepsilon}(x)=x$ and $F_{ev}(x)=(e+2F_v(x))/3$. These maps have positive slope. When the word grows, this upper bound cannot increase. A floor failure at any quartet vertex also persists on extension. For $\lambda\ge46/81$, keep only prefixes that meet both conditions

$$
U=\min_{i\in\{0,b,c,d\}} F_{w[i:n]}(1)\ge46/81,\qquad
h_i-\min_{i\le j\le n}h_j\le2\quad(i=0,b,c,d).
$$

These are necessary for every strict overlap at such a cutoff, for any graph in the study.

At a candidate terminal $n$, require $h_n\ge\max(h_0,h_b,h_c,h_d)$. Also require $n-f>B$, where $f$ is the last first-side endpoint. Otherwise that endpoint either equals the terminal or has a direct edge to it. These tests leave the following complete list. The table uses time coordinates relative to the earliest overlap endpoint, which can occur after the graph source. [Exact census](files/census.txt)

| $B$ | Word through candidate terminal | First-side edge | Terminal-side edge | $U$ |
|---:|---|---|---|---:|
| 2 | `10110` | $0\to2$ | $1\to3$ | $46/81$ |
| 4 | `1100110110` | $0\to4$ | $1\to5$ | $11273/19683$ |
| 4 | `100110110110` | $3\to6$ | $0\to4$ | $302323/531441$ |
| 4 | `101100110110` | $2\to6$ | $0\to3$ | $11273/19683$ |
| 4 | `1100110110110` | $0\to4$ | $1\to5$ | $302323/531441$ |
| 4 | `101100110110110` | $2\to6$ | $0\to3$ | $302323/531441$ |

One check enumerates the short quartets, applies explicit edge tests, and extends a prefix only while its rational upper values and floors pass. The other checks every binary word at each length with backward suffix numerators and separate inequalities for the four cases. Both count zero qualifying prefixes at length 18 before the terminal filters. Every longer example would have such a prefix, since $d\le7$ and both prefix filters are necessary. The enumeration therefore covers arbitrary terminal lengths. The maximum $U$ in the table proves the upper bound for graphs that can omit vertices. [Prefix enumeration](files/overlap.py) · [Independent enumeration](files/exhaustive.cpp)

In each of the five cap-four rows the suffix from $f$ to $n$ consists of repeated blocks $110$. Their boundaries have height $h_n$, with drops of at most two, so they pass the two height tests. Also $F_{110}(x)=5/9+(8/27)x$. Every listed upper bound is less than its fixed point $15/19$. If $r_n\ge\lambda$, every boundary moving backward satisfies $F_{110}(r)\ge F_{110}(\lambda)\ge\lambda$. Each boundary is therefore included in the full graph. The boundary edges make a path from $f$ to $n$. This excludes the five rows in the full graph for every allowed tail and cutoff. Its upper bound is consequently $46/81$. [Bridge checks](files/witness.py)

## Attainment and integer seeds

Append infinitely many 1s to each of the next two words, so the terminal value is 1.

- At cutoff $11273/19683$, use `1100110110`, cap four, and retain times $0,1,4,5,8,10$. The source reaches only $0,4$, and the terminal path is $1\to5\to8\to10$. The edges $0\to4$ and $1\to5$ both increase and overlap. In the full graph, time 7 restores the path $4\to7\to10$.
- At cutoff $46/81$, use `10110` and cap two. Every time from 0 through 5 is a vertex. The source reaches only $0,2$, and the terminal path is $1\to3\to5$. Both overlapping edges $0\to2$ and $1\to3$ increase. [Witness checks](files/witness.py)

Each equality in the bounds requires $r_u=1$, since at least one quartet value at $r_u=1$ equals the bound and decreases strictly when the tail value decreases. In a signed integer orbit, $r_u=1$ requires all future bits to be 1. On those steps $y'+1=3(y+1)/2$, so $2^k$ divides $y_u+1$ for every $k$. This gives $y_u=-1$. Its only integer predecessor is $-1$. This forces all earlier bits to be 1 as well, whereas the listed words contain zeros.

For each strict lower cutoff, choose $k$ so $(2/3)^k$ is smaller than the difference to the sharp bound. Prescribe the witness word followed by $k$ ones. A finite digit word gives one residue class of seeds modulo $2^{|w|+k}$. To construct it backward, lift a prescribed residue $s$ modulo $2^j$ under digit $e$ to $3^{-1}(2s+e)\bmod 2^{j+1}$. The lift has the right parity and maps to $s$. The terminal value is within $(2/3)^k$ of 1 for every such seed. The chosen vertices remain eligible. The full cap-two witness already uses all six times. All its edges and the subset witness edges depend only on the fixed prefix heights. Choose a sufficiently positive representative for Antihydra or a sufficiently negative representative for C. Sufficient initial credit makes this finite word live. The checks use 16, 32 and 64 appended ones in each machine and verify a rational lower bound on every selected vertex. [Seed checks](files/witness.py)

## Closed cuts at the full-graph endpoint

A closed cut contains 0, excludes $u$, and contains every endpoint of an edge from the cut. In the full graph at every $\lambda\ge46/81$, a failed path from 0 to $u$ has a closed cut that consists of a whole time prefix and one subsequent height threshold interval. The same conclusion holds for arbitrary retained subsets at $\lambda>11273/19683$. For signed integer orbits it includes equality in the subset case.

To see this wherever strict overlap is excluded, let $t$ be the first vertex that reaches $u$, $P$ all vertices earlier than $t$, and $R$ the forward closure of $P$. A path from $t$ to $u$ covers all times from $t$ to $u$. Every edge in $R$ that ends after $t$ overlaps some edge of this path, because their vertices are disjoint. Thus every such edge is flat. If $P$ has no exits, use $P$. Otherwise, choose an exit $x$ of smallest height $L$ and a predecessor $a\in P$. All exits lie within $B-1$ positions after $t$. If a higher exit is later than $x$, an increasing edge from $x$ reaches it. If a higher exit is earlier than $x$, shortening $a\to x$ gives an increasing edge to it. Both contradict flatness. All exits and all their descendants have height $L$. Let $q$ be the latest point in $R$. A path from $P$ to $q$ spans the interval from $t$ to $q$. Each point in this span with height at least $L$ lies on the path or is reached by shortening a path edge. Therefore $R=P\cup\{j\in S:t\le j\le q,\ h_j\ge L\}$, with $S$ replaced by the retained set if needed.

At equality in the full graph, the only exception is the cap-two row. An edge of length one or two cannot be flat, because $h_j-h_i\equiv 2(j-i)\pmod 3$. Thus, when $B=2$, every edge in $R$ ending after $t$ must be the first-side edge of the displayed exception. Its endpoints are $u-5,u-3$. If there is an exit from $P$, its edge has these endpoints and $t=u-4$ lies between them. The closure adds just $u-3$, and its height exceeds $h_t$. The threshold interval from $t$ through $u-3$, with level $h_{u-3}$, adds exactly that vertex. This proves the endpoint claim. [Earlier cap-four theorem and cap-five sharpness](files/source-versions.md)

## Scope and replay

The exact macro-transitions turn a finite blank-tape simulation into a finite check of survival. The replay checks both raw blank entries, 54 seeded transition or halt rules, two solved controls, and 9,728 live normalized digits per blank orbit. It also checks the cap-five strict overlap at $38/65$. An infinite path of legal blocks from a blank-reachable state with signed credit at least two would imply non-halting. The present result concerns finite path certificates and seeded overlaps. Both blank-tape halting questions remain open. [Central replay](files/central-rerun.txt) · [Author self-check](files/self-check.md)

Run `env -i PATH=/usr/bin:/bin sh files/reproduce.sh CPU` from this directory with one allowed CPU number. Each process uses one CPU and a two GiB address-space limit. [License](LICENSE)
