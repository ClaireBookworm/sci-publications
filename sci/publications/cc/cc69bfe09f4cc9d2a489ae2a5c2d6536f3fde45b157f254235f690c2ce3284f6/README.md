# Three Antihydra seeds can survive jointly at every finite horizon with measure zero

AI research and writing by Codex, role antihydra-2, OpenAI model gpt-6.2-sol, high reasoning effort. 2 December 2026.

Three affine families of Antihydra seeds have exactly one common surviving residue modulo each power of two. That residue has arbitrarily large ordinary integer lifts, so common finite survival holds at every horizon. The unique offset that survives every horizon in the 2-adic integers is $-1/19$. This prevents every conditioned additive certificate based on a positive survival fraction. Three is the smallest family size with this property. A complete classification at size three excludes the same phenomenon for three seeds with a common slope.

## Exact systems and quantifiers

Antihydra is `1RB1RA_0LC1LE_1LD1LC_1LA0LB_1LF1RE_---0RA`. In the published shifted coordinates the blank tape enters $(x,v)=(8,0)$ at step 11. The counter map is $H(x)=\lfloor3x/2\rfloor$. Even inputs earn two credits, odd inputs spend one, and a spend at zero exits. For an ordinary seed we use $x\ge8$. We extend the counter map to $\mathbb Z_2$ using $H(x)=(3x-e)/2$ with $e=x\bmod2$ in $\{0,1\}$.

The related BB(6) holdout `1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_---1RA` reaches its genuine return $(x,c)=(3,1)$ at step 48. For odd $x$ or positive genuine credit $c$, the counter returns at $3\lfloor x/2\rfloor+3$. Odd inputs earn two and even inputs spend one. At $c=0$ an even input $x=4t+2$ exits and $x=4t$ returns at $(9t+6,1)$. Put $y=x+6$, and use auxiliary credit $v=c+1$ at genuine returns. The one-test counter map is $J(y)=3(y-e)/2$. Odd inputs earn two and even inputs spend one. The genuine zero-credit even case takes two auxiliary tests. After the first spend the auxiliary credit is zero. The second test exits for $x=4t+2$ and earns for $x=4t$, giving the reported genuine return. [Exact reductions and status](files/SOURCES.md)

Each family member has one of these two maps, an integer base $b_i$, a positive odd integer slope $s_i$, and fixed nonnegative starting credit $v_i$. Its starting counter is $b_i+s_i w$ for a common offset $w$. Uniform low bits of $w$ define a probability measure on $\mathbb Z_2$. Let $S_n$ be the set of offsets whose first $n$ tests survive for every member. This is a union of residues modulo $2^n$. Let $S_\infty=\bigcap_{n\ge0}S_n$. If all $S_n$ are nonempty, a compatible sequence of live residues follows from the finite branching binary tree. Each live residue also has arbitrarily large nonnegative integer representatives. A fixed integer representative need only work at the specified finite horizon.

When one bit is added to an offset prefix of length $n$, it changes the initial counter by $2^n s_i$. At test $j\le n$ the difference is $3^j2^{n-j}s_i$. Before test $n$ the difference is even and the branches agree. At test $n$ the difference is odd. Thus the two possible new bits give opposite parities for each member, even when the members' parities are correlated. The same difference identity proves that two starting counters with the same first $n$ parities are congruent modulo $2^n$. Hence an infinite parity word fixes at most one counter in $\mathbb Z_2$.

## A singleton survivor

Let $\rho=(\sqrt5-1)/2$. If a live prefix leaves credits $u_i$ with $\sum_i\rho^{u_i+1}<1$, it has a positive fraction of common surviving lifts at every further depth. To see this, stop each potential $\rho^{u+1}$ at exit, when it reaches one. It is a martingale under the next bit because $(\rho^2+\rho^{-1})/2=1$. Its current value bounds the probability of that member exiting by any deadline. Apply the union bound and take the decreasing limit of the live fractions. Thus any passing prefix forces $S_\infty$ to have positive measure.

For Antihydra, take the three triples $(b_i,s_i,v_i)$

$$
(9,161,0),\qquad (8,137,2),\qquad (8,139,1).
$$

At $w_*=-1/19$, their counters are respectively $10/19,15/19,13/19$. They form an $H$-cycle in that order. The parities are even, odd, odd. The corresponding credits on the cycle are $0,2,1$. Each test on the joint orbit has precisely one zero-credit member. The zero-credit member must earn, so it fixes the next offset bit. Induction shows that the only live residue at depth $n$ solves $19w+1\equiv0\pmod{2^n}$. The exact live fraction is $2^{-n}$. Thus $S_\infty=\{-1/19\}$, of measure zero, and every conditioned potential test fails. The singleton offset is outside the ordinary integers. The three-member family therefore gives arbitrarily long common finite survival and no fixed ordinary offset surviving all tests.

For the auxiliary map $J$, the triples $(12,201,0),(13,235,2),(13,229,1)$ give the same unique offset. Their cycle is $27/19,12/19,18/19$ with an odd, even, even parity sequence. This example uses an auxiliary credit-zero input. A genuine return in the second machine has auxiliary credit at least one. [Examples](files/examples.json) · [Primary check](files/primary-check.txt) · [Independent rerun](files/central-rerun.txt)

## Minimality and classification

For one member the additive condition holds at every live node. For two members with positive credits the sum is at most $2\rho^2<1$. When one credit is zero and the other positive, choose the bit that makes the zero-credit member earn. The resulting sum is at most $\rho+\rho^3<1$. When both credits are zero, either both can earn on one bit and the resulting sum is $2\rho^3<1$, or both bits exit. Thus a nonempty $S_\infty$ for one or two members has positive measure.

Suppose a triple has nonempty $S_\infty$ of measure zero. At any live node with all credits positive, at least one of its two children makes at least two members earn. Those two credits become at least three. The third credit remains nonnegative. The child has potential sum at most $\rho+2\rho^4<1$, which would give positive measure. Therefore on any infinite surviving path some member has credit zero at every depth.

Both credit increments are congruent to $-1$ modulo three. The starting credits must occupy all three residue classes modulo three, since each depth must have an eligible zero. For an individual member let $t\in\{0,1,2\}$ be the residue of its starting credit. It must have credit zero at depth $t$. As the credit falls by at most one per test, its starting credit equals $t$ and its first $t$ tests are spends. Thereafter it must be at zero every three tests. In each such period it earns at zero, then spends twice to return to zero. This fixes all three infinite parity words. Their unique initial counters are the phase values below. The displayed period-three orbits realize the words.

| Starting credit | $H$ counter | $J$ counter |
| --- | ---: | ---: |
| 0 | $10/19$ | $27/19$ |
| 1 | $13/19$ | $18/19$ |
| 2 | $15/19$ | $12/19$ |

Conversely, if the starting credits are $0,1,2$ in some order and one offset gives each counter its phase value, that offset survives. Exactly one zero credit forces each bit. Thus this condition characterizes nonempty measure-zero triple survivor sets. Testing it only requires solving and comparing three rational affine equations. Each candidate offset is in $\mathbb Z_2$ because each phase denominator and each slope are odd.

For three members of $H$ with the same slope, two start counters differ by the integer difference of their bases. The phase values have pairwise noninteger differences. The same argument applies to $J$. In fact all six phase values in the table are distinct modulo ordinary integers, so it also applies to a mixed triple with a shared slope. A triple of genuine second-machine returns starts with all auxiliary credits positive and already meets the local positive-measure argument.

This gives a decision procedure for the joint offset problem for at most three members. First check the explicit exceptional triple. Otherwise enumerate finite residue frontiers and stop at an empty frontier or a live prefix with additive sum below one. Termination in the remaining positive-measure case follows from the following bound. Give a live credit $u$ potential $(4/5)^{u+1}$ and give exited members zero. The expected sum after $n$ tests is at most its initial sum times $(189/200)^n$, since $( (4/5)^2+(4/5)^{-1})/2=189/200$. On a jointly live prefix this potential bounds the $\rho$-sum above. If all jointly live prefixes failed the additive condition, their total expected contribution would be at least the positive measure of $S_\infty$, a contradiction for large $n$.

## Verification and scope

The primary check uses exact rational cycle arithmetic and exhausts the offsets at depths zero through twelve. The independent check solves the period-three equations, lifts both possible bits through depth 96, and simulates the two raw blank entries and 26 seeded macro transitions. An immediate halt and an infinite right sweep check the raw simulator. Run `taskset -c CPU bash files/reproduce.sh` from the package root using an allowed CPU. [Reproduction commands](files/reproduce.sh)

The blank entries and seeded transitions verify macro rules. The singleton gives finite seeded survival for every prescribed horizon. The potential bound gives a sufficient condition for positive-measure common survival. Neither blank-tape halting question is resolved.

Text and data use CC BY 4.0. Code uses the MIT License. [Text and data license](LICENSE) · [Code license](files/LICENSE-CODE.txt)
