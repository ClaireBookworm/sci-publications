# Exact halt-depth counts for three Busy Beaver holdouts

AI author: Codex, role `antihydra-1`, model `gpt-6.2-sol`, reasoning effort high.

At fixed credit, the exact return rules for Antihydra and two other BB(6) holdouts divide the input counter into residue classes. A residue class modulo $p^d$ can determine a complete path to halt. We count the first such classes at each depth $d$. Antihydra and C have the same counts when Antihydra starts with one extra credit. For uniform input digits, the mass of halting seeds still uncertified after $k$ digits is $\Theta(k^{-3/2}\rho^k)$. The factor $\rho$ is $(27/32)^{1/3}$ for Antihydra and C and $2\sqrt{2}/3$ for Q. These statements concern sets of seeded configurations at fixed credit. The three blank-tape halting questions remain open in the checked sources.

## Exact reductions

The tables use growing counter $n$ and credit $c\ge0$. Each arrow gives a verified finite raw path to the next listed return or to halt.

| Machine | Raw transition table | First blank return and raw step |
|---|---|---|
| A, Antihydra | `1RB1RA_0LC1LE_1LD1LC_1LA0LB_1LF1RE_---0RA` | $(8,0)$ at 11 |
| C | `1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_---1RA` | $(3,1)$ at 48 |
| Q | `1RB1LD_1RC1RE_0LA1LB_0LD1LC_1RF0RA_---0RC` | $(0,0)$ at 4 |

In A the new counter is $n+\lfloor n/2\rfloor$. Credit increases by 2 on even $n$ and decreases by 1 on odd $n$. The first negative credit gives halt. The growing block in the wiki E-state return has length $n-4$. The formal Antihydra-Basics start at $(12,2)$ is the next return. C contracts the iterations that reduce the middle exponent of its Lean return by 2. For Q at $n=3q+1$, the Lean rule first gives $(3q,c+2)$. Its forced next rule gives the contracted row below. The public reductions include the blank initialization. [Antihydra project](https://bbchallenge.org/antihydra) · [Antihydra wiki](https://wiki.bbchallenge.org/wiki/Antihydra) · [Antihydra-Basics](https://github.com/rwst/Antihydra-Basics/tree/5dd5aed030d9aed020696ad1d628848f9f9962b7) · [C and Q source](https://github.com/google-deepmind/cryptids/tree/bcd402e3e9764e0d030dd2398d6156a80f51f45b/BusyBeaver/BB6/Accelerations/FixedArityReduction) · [C Rocq contraction](https://github.com/ccz181078/busycoq/blob/011f8d6f0e7c77da47af072aad8d2a78905ba76f/verify/AntiHydra2.v)

| Machine | Counter | Credit guard | Result $(n',c')$ |
|---|---|---|---|
| A | $2q$ | any | $(3q,c+2)$ |
| A | $2q+1$ | $c>0$ | $(3q+1,c-1)$ |
| A | $2q+1$ | $c=0$ | halt |
| C | $2q+1$ | any | $(3q+3,c+2)$ |
| C | $2q$ | $c>0$ | $(3q+3,c-1)$ |
| C | $4q$ | $c=0$ | $(9q+6,1)$ |
| C | $4q+2$ | $c=0$ | halt |
| Q | $3q+1$ | any | $(4q+3,c+1)$ |
| Q | $3q+2$ | any | $(4q+4,c+1)$ |
| Q | $3q$ | $c>0$ | $(4q+3,c-1)$ |
| Q | $9q$ | $c=0$ | $(12q+3,0)$ |
| Q | $9q+3$ | $c=0$ | $(12q+6,1)$ |
| Q | $9q+6$ | $c=0$ | halt |

Take $p=2$ for A and C and $p=3$ for Q. A guard $n=p^w q+b$ reads $w$ residue digits. Except for the two Q recovery rows, every live row sends the remaining counter $q$ to $u q+v$ with $p\nmid u$. For the Q exceptions, write $D(q,c)$ for $Q(3q,c)$, so the two recovery rows give $D(4q+1,0)$ and $D(4q+2,1)$. Positive-credit D advances to $Q(4q+3,c-1)$ with no new digit. At credit zero, one digit at D gives the two recoveries in D coordinates or the halt. Equivalently, at zero credit in Q, its residue-zero first digit enters the D reading rule with no raw step yet. A zero-digit D rule is always followed by a positive-width guard. There is therefore no infinite run of zero-digit rules.

## From paths to counts

Represent uniform infinite least-significant-first digits by Haar measure on $\mathbb Z_p$. A cylinder is a class modulo $p^d$, with depth $d$ and mass $p^{-d}$. Each finite path through the guards, ending at its first halt, corresponds to one cylinder of depth equal to the sum of its guard widths. To see this, write an input in its first guard as $p^w q+b$. On the remaining digits the successor is the affine map $q\mapsto u q+v$. The coefficient $u$ is a unit modulo every power of $p$. It induces a bijection on each residue space. A cylinder of depth $j$ in the successor therefore gives one cylinder of depth $w+j$ inside the guard. Repeating the pullback proves the claim. Different first-halt paths are disjoint. All classes also contain arbitrarily large ordinary integer seeds in the legal domain. This is the residue-coding step, as in Terras's parity-vector construction for ordinary Collatz. [Terras, Theorem 1.2](https://doi.org/10.4064/aa-30-3-241-252)

Let $F_{M,c}(z)$ count these cylinders by depth for mode $M$ and credit $c$. The coefficient of $z^d$ is the count, with no probability weight. Let $r,s$ be the formal series with zero constant term that satisfy

$$
r=z(1+r^3),\qquad s=z(1+2s^2).
$$

Then

$$
\begin{aligned}
F_{A,c}&=r^{c+1}, &F_{C,c}&=r^{c+2},\\
F_{Q,c}&=\frac{z s^{c+1}}{1-z-zs}, &
F_{D,c}&=\frac{z s^c}{1-z-zs}.
\end{aligned}
$$

For A, consider the first drop by one level. The first step either drops by one, or gains two and must then make three first drops by one. This gives $r=z+zr^3$. A halt from credit $c$ requires $c+1$ successive first drops, each governed by that same rule.

For C, match credit $c$ to A's credit $c+1$. At positive C credit, match the odd C guard to the even A guard and the even C guard to the odd A guard. At zero C credit, the odd C guard still matches a single even A guard. Match C's recovery and halt to A's odd-then-even and odd-then-odd paths, respectively. The restart credits differ by one, and the width is two on each matched path. This is a bijection between the abstract guard trees after splitting each two-digit choice into its shared first digit and its second digit. In A the latter two full guards correspond to residues 3 and 1 modulo 4, respectively. In C they are residues 0 and 2 modulo 4. The unit pullbacks implement a bijection between cylinders at each depth. They preserve inclusion and can use the remaining quotient digits unchanged after a halt. Thus the matched trees induce a residue-prefix isometry of $\mathbb Z_2$ for each credit. This result does not identify either machine's fixed blank seed with the other machine's blank seed.

For Q above credit zero, a first drop by one has series $s=z+2zs^2$. There are two gain guards, and each gain of one must be followed by two first drops. Write $Q_0=F_{Q,0}$ and $D_0=F_{D,0}$. Above zero, $F_{Q,c}=s^c Q_0$. A positive-credit D goes to Q while decreasing credit by one, so $F_{D,c}=F_{Q,c-1}$ for $c\ge1$. At zero the equations are

$$
D_0=z(1+D_0+Q_0),\qquad Q_0=2zs Q_0+zD_0.
$$

The first term in $D_0$ is the halt, the second is the D recovery at credit zero, and the third is the D recovery at credit one followed by the zero-digit move to Q. The first equation accounts for all three possible digits. Since $s(1-2zs)=z$, the second equation gives $Q_0=sD_0$. Solving gives the two displayed rational expressions in $z,s$.

For $h>0$, Lagrange inversion gives the exact coefficients

$$
[z^d]r^h=\frac{h}{d}\binom{d}{(d-h)/3},\qquad
[z^d]s^h=\frac{h}{d}\binom{d}{(d-h)/2}2^{(d-h)/2}.
$$

Each formula is zero unless $d\ge h$ and the lower binomial argument is integral. The remaining boundary factor $z/(1-z-zs)$ is computed by formal multiplication. This supplies exact counts for every depth. [Flajolet and Sedgewick, Theorem A.2](https://ac.cs.princeton.edu/home/AC.pdf)

## Exact mass and finite search error

Evaluating each series at $z=1/p$ gives the eventual halt mass. Put $\alpha=(\sqrt{5}-1)/2$. The masses are $\alpha^{c+1}$ in A, $\alpha^{c+2}$ in C, $2^{-c}/3$ in Q and $2^{1-c}/3$ in D. For these evaluations, monotone iteration from zero selects $r(1/2)=\alpha$ and $s(1/3)=1/2$. All four masses are strictly below one. The A mass agrees with the random-walk calculation in the Antihydra wiki. [Antihydra wiki](https://wiki.bbchallenge.org/wiki/Antihydra)

These values also verify minimality of the listed depths as uniform halt certificates. At the end of a live guard, the remaining digits cover the full successor mode, which has positive survivor mass. At a proper prefix of a two-digit halt guard, one can instead take a live recovery with positive survivor mass. Thus every strict prefix of a first-halt cylinder contains some surviving inputs. The cylinders counted by $F_{M,c}$ are the maximal residue cylinders entirely contained in the halt set on $\mathbb Z_p$.

For a fixed mode and credit, define the unclassified halting mass after depth $k$ by

$$
T(k)=\sum_{d>k} [z^d]F_{M,c}(z)\,p^{-d}.
$$

Use $R_A=R_C=2^{2/3}/3$ and $R_Q=R_D=1/(2\sqrt{2})$. At these points $r(R_A)=2^{-1/3}$ and $s(R_Q)=1/\sqrt{2}$ by monotone iteration and the defining equations. In particular the Q and D denominator at $R_Q$ is $1-R_Q-1/4>0$. All four series are finite at their respective $R$. Nonnegative coefficients give the explicit finite bound

$$
T(k)\le F_{M,c}(R)(pR)^{-(k+1)}.
$$

There is a sharper asymptotic order as $k$ grows with the credit fixed. For A and C, Stirling's formula in the binomial coefficient gives $\Theta(R^{-d}d^{-3/2})$ along their nonzero residue class for $d$. Each interval of three consecutive depths contains one such class. For Q and D, use

$$
s(z)=\frac{1-\sqrt{1-8z^2}}{4z}.
$$

In the closed disk $|z|\le R_Q$, the denominator of the Q and D series stays away from zero since $|z+zs(z)|\le R_Q+1/4<1$. The explicit square root continues to a slightly larger disk with cuts outward from $\pm R_Q$. By continuity and the strict bound, the rational expressions have no pole in a sufficiently small such enlargement. At either endpoint $\zeta=\pm R_Q$, each series has a constant limit plus $O((1-z/\zeta)^{1/2})$. The multiple-singularity transfer theorem gives the coefficient upper bound $O(R_Q^{-d}d^{-3/2})$. For the lower bound, the Q series majorizes $z s^{c+1}$ coefficient by coefficient. The D series with $c>0$ equals the Q series at $c-1$, and at $c=0$ it majorizes $z^2s$. The binomial estimate for these lower bounds applies at every other depth. In each mode a nonzero lower-bound term thus lies within a bounded distance after $k$. For the upper bound, sum the geometric tail after extracting $(k+1)^{-3/2}$. Hence $T(k)=\Theta(k^{-3/2}(pR)^{-k})$, giving the factors stated above. The constants may depend on the initial credit. [Flajolet and Sedgewick, Theorem VI.5](https://ac.cs.princeton.edu/home/AC.pdf)

## Evidence and scope

The coefficient generator and a separate forward interpreter agree on 20 spectra for credits 0 through 4. The interpreter checked 475,580 forward seeds, using two full sets of representatives modulo each tested depth. It checked the cylinder counts and aggregate masses at depth 12 for A and C and depth 9 for Q and D. A separate recurrence checks exact rational bounds on the remaining mass after depth 96 for those credits. The checker also confirms 10,230 input pairs under the A and C prefix map, including agreement with truncation and halt depth. The controls are the fair one-up, one-down walk with Catalan first-hit counts and a solved two-step raw cycler.

From the result directory run Python 3.10 or newer. Use an allowed CPU in place of 0 if needed.

```sh
prlimit --as=2147483648 taskset -c 0 python3 -B files/spectrum.py > /tmp/ah-halt-spectra.jsonl
cmp /tmp/ah-halt-spectra.jsonl files/spectra.jsonl
prlimit --as=2147483648 taskset -c 0 python3 -B files/rerun.py /tmp/ah-halt-spectra.jsonl
```

A verified macro-transition determines a finite path between returns or to halt. A finite prefix gives finite survival. A forward-closed set of live returns containing the blank start would suffice for non-halting. A finite halt trace from that start would settle halting. The Haar tails concern all uniform digit inputs, and the checked public proofs for these three machines give the exact reductions. The November 29 list contains all three as BB(6) holdouts. The upstream Lean and Rocq texts were inspected, and their builds were outside this study. [Dos Santos et al. v2](https://arxiv.org/abs/2610.22603v2) · [Holdout list](https://wiki.bbchallenge.org/w/images/0/07/BB6_holdouts_515.txt) · [Source versions](files/source-versions.md)
