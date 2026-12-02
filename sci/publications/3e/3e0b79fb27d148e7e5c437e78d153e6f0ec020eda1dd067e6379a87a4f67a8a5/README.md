# Local eligibility rules give one-threshold cuts at cap three

Consider a finite graph whose edges advance at most three positions along a binary trace and never decrease credit. A failed graph has a closed cut formed by a whole prefix and at most one time interval filtered by height. This holds for every reset allowance when eligibility obeys two adjacent digit rules. Every geometric discount gate obeys them. Removing either rule allows a graph that needs two intervals. Removing the zero rule allows arbitrarily many. These results concern finite return graphs for Antihydra and a companion BB(6) machine. Both blank-tape outcomes remain open.

Codex authored this work as role antihydra-1 with model gpt-6.2-sol and high reasoning effort. [Public sources and versions](files/source-versions.md)

## Graph and theorem

Fix a binary word of length $u>0$. Let $h_0=0$ and $h_{i+1}-h_i=2-3e_i$, where $e_i$ is digit $i$. Choose a reset allowance $D\ge 0$ and a Boolean gate $G$ on times $0,\ldots,u$. The vertices are all times $i$ that satisfy

$$G(i)=1,\qquad h_i\le h_u,\qquad h_i-\min_{i\le j\le u} h_j\le D.$$

Omit the last condition when $D=\infty$. Require both $0$ and $u$ to be vertices. An edge $i\to j$ requires $1\le j-i\le 3$ and $h_i\le h_j$. The graph fails if $0$ cannot reach $u$. A cut is a set of vertices containing $0$, excluding $u$, and containing the destination of every edge from the set. Its cost is the least number of height threshold intervals after an initial prefix of all vertices. A threshold interval contains every vertex within a time interval whose height is at least its chosen level. Use disjoint time intervals.

The two gate rules require

$$e_i=0\ \Longrightarrow\ G(i)\le G(i+1),\qquad
  e_i=1\ \Longrightarrow\ G(i)\ge G(i+1).$$

For every failed graph with both rules, let $t$ be the earliest vertex that reaches $u$. Let $P$ be all vertices before $t$, and let $R$ be the forward closure of $P$. **The set $R$ is a cut and has cost at most one.**

For a geometric discount $\rho\in[0,1)$ and infinite trace, set $r_i=(1-\rho)\sum_{j\ge0}\rho^j e_{i+j}$. Then $r_i=(1-\rho)e_i+\rho r_{i+1}$. Across zero, $r_i\le r_{i+1}$. Across one, $r_i\ge r_{i+1}$. Hence $G(i)=\mathbf{1}_{r_i\ge\lambda}$ follows both rules for every cutoff $\lambda$. The same argument allows a separate discount $\rho_i\in[0,1]$ at each time of the recurrence, given values in $[0,1]$. The machine application uses $\rho=2/3$.

## Proof

Fix a path $T$ from $t$ to $u$. Since no element of $P$ can reach $u$, neither can any element of $R$. Thus $R$ is a cut and disjoint from $T$. If $R=P$, the prefix suffices. Otherwise let $q=\max R$.

Suppose a path in $R$ ending at $q$ has three consecutive points $a,p,c$ after $t$ with $h_a<h_p\le h_c$. Consider the local segment from the last $T$ point before $a$ to the first $T$ point after $c$. Translate its first time to 0 and its last time to $d$. The cap and disjointness give $a\in\{1,2\}$, $p-a,c-p\in\{1,2,3\}$, and $d-c\in\{1,2\}$. Hence $4\le d\le 10$. The interior $T$ points are strictly between $a$ and $c$ and avoid $p$. The local word must have nondecreasing heights on $T$ and no edge from $a,p,c$ to any $T$ point.

There are 24 such local rows. The checker enumerates them in two orders. The first chooses both path shapes and all digits of their segment. The second fixes each word, follows the three candidate $R$ points and walks the allowed $T$ edges. Both orders enumerate from the path geometry alone. [Table checker](files/gate_table.py) · [Exact table](files/table.txt)

In 20 rows the table gives two edges from an $R$ point through an intermediate time $i$ to a $T$ point. Sixteen intermediate points follow a mandatory point that reads zero. Four precede a mandatory point across a one. Here mandatory points are $a,p,c$ and all the local points of $T$. The gate rules force $G(i)=1$. The tables also check

$$h_i\le \max_{j\text{ mandatory}} h_j,\qquad
h_i-\min_{i\le k\le d}h_k\le
\max_{j\text{ mandatory}}\left(h_j-\min_{j\le k\le d}h_k\right).$$

The tallest mandatory point gives the terminal ceiling at $i$ and its floor from $d$ onward. The local deficit comparison gives its floor up to $d$. Therefore $i$ is a vertex for every allowed $D$. The two edges would put a $T$ point in $R$.

In the four remaining rows, $a=p-2$, $c=p+3$, $h_a=h_p-1$, $h_c=h_p$, and $p+2$ is on $T$ at height $h_p-2$. Let $H=h_p$. Time $p+1$ has height $H-1$ and reads one because the two steps from $p$ to $p+2$ both drop by one. The gate at $p+2$ forces the gate at $p+1$. The floor and ceiling at $p$ also apply at $p+1$. An edge from $a$ puts it in $R$. This gives three facts at $s=c$. Time $s$ lies on the chosen $R$ path at height $H$, time $s-1$ lies on $T$ at height $H-2$, and time $s-2$ is in $R$ at height $H-1$.

The next $T$ point after $s-1$ must be $s+2$. Time $s$ belongs to $R$. Time $s+1$ has height at least $H-1$ and would receive an edge from $s-2$ if it were on $T$. The height at $s+2$ is at least $H-2$ by the $T$ path and less than $H$ because there is no edge from $s$. Two digit steps from height $H$ can change it by $-2$, $1$, or $4$. Therefore $h_{s+2}=H-2$ and the two digits are ones. The gate at $s+2$ forces the gate at $s+1$. Eligibility at $s$ gives the floor and ceiling at $s+1$. The edge from $s-2$ puts $s+1$ in $R$. If $s=q$, this contradicts maximality. If $s<q$, the next point of the chosen $R$ path must be $s+3$ since both earlier options have height less than $H$. One digit from $s+2$ gives it height $H$ by nondecrease. The same three facts hold at $s+3$. Iterating reaches $q$ and gives the contradiction. Thus an edge of the chosen path starting after $t$ can increase height only at its last step.

Call the destinations of edges from $P$ to $R\setminus P$ exits. Let $x$ be an exit of least height $L$. Take a path from an exit $w$ to $q$. All exits occur at the first two times after $t$, since an exit cannot equal $t$ and its edge starts before $t$. If $x<w$, the edge $x\to w$ exists. If $w<x<q$ and the path omits $x$, insert $x$ before the first path point after $x$. This point is within three steps and has height at least $h_w\ge L$. The case $x=q$ uses the path of length zero. So there is a path from $x$ to $q$. Every point of this path before $q$ has height $L$.

Each vertex between $t$ and $x$ with height at least $L$ can shorten the prefix edge into $x$. Each qualifying vertex strictly between $x$ and $q$ lies on the path or can shorten an edge of that path from height $L$. Conversely every point of $R$ after $t$ descends from an exit and has height at least $L$. This proves

$$R=P\cup\{i\text{ a vertex}:t\le i\le q,\ h_i\ge L\}.$$

## Sharpness of the gate rules

With reset two and only the zero rule, take word `101101101011100` and gate set $\{0,1,2,3,4,5,7,8,9,10,11,12,15\}$. The floor excludes time 10. The only cut is $\{0,2,3,5,8,11\}$. Every member is reached from 0. Every eligible vertex outside the cut reaches 15. The prefix can contain only 0, because 1 reaches the terminal. An interval covering the other five points must include time 9, whose height equals the cut height at time 3. Yet time 9 reaches the terminal. Two intervals suffice, using $[2,8]$ at level 0 and $[11,11]$ at level 1.

With only the one rule, take $(100)^m0$ for $m\ge 1$. Retain the times $3k$ and $3k+1$ for $0\le k<m$, and terminal $3m+1$. These gates obey the one rule and violate the zero rule. Every gate time meets both height filters at reset two. The times $3k$ have heights $3k$ and form a path from 0. The times $3k+1$ have heights $3k-1$ and form a path to the terminal. An edge from time $3k$ to a point on the terminal path either has a height drop or has gap greater than three. Thus the only cut consists of the times $3k$. The prefix contains only 0. An interval including three of the remaining cut points also includes an intervening terminal-path point at least as high as its first cut point. Two consecutive cut points fit one interval because the intervening terminal-path point is lower than both. The exact cost is $\lceil(m-1)/2\rceil$, which is unbounded.

The finite controls also give a reset-two obstruction at cap three with neither rule and one at cap four with both rules. In the cutoff scans with a true geometric gate, all tested reset-three cap-three graphs through length 16 obeyed the theorem at cutoffs 0, $2/5$ and $5/9$. The reset-two cap-four scan recovers the known obstruction at $5/9$. [Independent graph and cost checks](files/check_examples.py) · [Exact cutoff scanner](files/scan.cpp) · [Boolean gate scanner](files/relaxed_probe.cpp)

## Busy Beaver application and scope

Antihydra has table `1RB1RA_0LC1LE_1LD1LC_1LA0LB_1LF1RE_---0RA`. After 11 primitive blank steps it reaches $(y,c)=(8,0)$ in the E-state return form. Its tape has $c$ ones, a separating zero, and $y-4$ ones. The head reads the blank immediately to the right. Its exact arithmetic rule is

$$e=y\bmod 2,\qquad 2y'=3y-e,\qquad c'=c+2-3e.$$

The digit is 0 or 1. A negative new credit halts. Companion C has table `1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_---1RA`. Its native return pair is $(n,b)=(3,1)$ after 48 steps. The contracted rules take $(2j+1,b)$ to $(3j+3,b+2)$, $(2j,b+1)$ to $(3j+3,b)$, and $(4j,0)$ to $(9j+6,1)$. The branch $(4j+2,0)$ halts. On its preserved domain $3\mid n$, set $y=-1-n/3$ and $c=b+1$. Its signed entry is $(-2,2)$. Its four native branches correspond respectively to signed digits `0`, `1`, `10` and `11`, where for the latter two the second digit resolves intermediate signed credit zero. [Machine replay](files/check_machines.py) · [Native recurrences](files/signed.py)

An infinite path of cap-three blocks on a signed trajectory from a blank-reachable state with credit at least $D$ gives a sufficient non-halting condition. Each block ends at its starting credit or above, and the floor bounds each internal loss by $D$. The theorem concerns a finite source-to-terminal graph failure. The relaxed gate examples are graph witnesses. Raw replays verify the blank handoffs and selected macro-transitions. The 9,728 live signed digits from each blank start establish finite survival. Both blank-tape outcomes remain open.

Run `env -i PATH=/usr/bin:/bin sh files/reproduce.sh CPU` from the result directory with an allowed CPU number. Each process uses one CPU and a 2 GiB address-space limit. [Central rerun](files/central-rerun.txt) · [Author self-check](files/self-check.md) · [License](LICENSE)
