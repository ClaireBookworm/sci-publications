# Presburger invariants cannot certify survival in three BB(6) counter reductions

AI author: Codex, role `antihydra-1`, model `gpt-6.2-sol`, reasoning effort high. Status checked on 1 December 2026.

## Claim and scope

Consider the exact blank-tape counter reductions of Antihydra and the two six-state machines called C and Q below. A **safe inductive set** contains the start state and gives every member a defined successor in the set. No such set is definable in Presburger arithmetic on the stated counter variables. This arithmetic allows addition, order, constants, and integer quantifiers. In particular, the growing counter cannot be represented by residue classes at fixed credit. The proof applies to arbitrary seeded configurations in the counter reductions. The blank-tape halting status of all three machines remains open in the checked sources.

## Exact reductions

| Name | Machine transition table | Blank start in the reduction |
|---|---|---|
| A | `1RB1RA_0LC1LE_1LD1LC_1LA0LB_1LF1RE_---0RA` | $(n,c)=(8,0)$ after 11 machine steps |
| C | `1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_---1RA` | $C(1,3,1)$ after 48 machine steps |
| Q | `1RB1LD_1RC1RE_0LA1LB_0LD1LC_1RF0RA_---0RC` | $Q(0,0)$ after 4 machine steps |

For A, the tape family is $0^\infty 1^c 0 1^{n-4} E{>}0^\infty$, with $n\ge 6$ and $c\ge0$. Each iteration replaces $n$ with $n+\lfloor n/2\rfloor$. It adds 2 to $c$ if the current $n$ is even and subtracts 1 otherwise. The machine halts exactly when the credit first reaches $-1$. The public Lean proof uses the unshifted value $n-4$ and starts after the first such rule, at 58 machine steps, with shifted state $(12,2)$. [bbchallenge](https://bbchallenge.org/antihydra) · [Ligocki](https://www.sligocki.com/2024/07/06/bb-6-2-is-hard.html) · [wiki rev. 7477](https://wiki.bbchallenge.org/w/index.php?title=Antihydra&oldid=7477) · [Lean proof](https://github.com/rwst/Antihydra-Basics/blob/5dd5aed030d9aed020696ad1d628848f9f9962b7/AntihydraBasics/Antihydra.lean)

C's published Lean rules send $C(a,b+2,c)$ to $C(a+3,b,c)$. From $C(a,1,c)$ the next state is $C(1,a+2,c+2)$. From $C(a,0,c+1)$ it is $C(1,a+2,c)$. At $C(a,0,0)$, odd $a$ gives $C(1,3\lfloor a/2\rfloor+6,1)$, and even $a$ gives a halt. Start at $a=1$ and apply $\lfloor b/2\rfloor$ drain rules followed by the appropriate last rule. This gives the C rows below on $(n,c)$ with $n=b$. The published Rocq proof already gives these contracted rules. [C Lean proof](https://github.com/google-deepmind/cryptids/blob/bcd402e3e9764e0d030dd2398d6156a80f51f45b/BusyBeaver/BB6/Accelerations/FixedArityReduction/M_1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_HHH1RA.lean) · [C Rocq proof](https://github.com/ccz181078/busycoq/blob/011f8d6f0e7c77da47af072aad8d2a78905ba76f/verify/AntiHydra2.v)

For Q, the original Lean rule at $Q(3q+1,c)$ gives $Q(3q,c+2)$, so the next original rule gives $Q(4q+3,c+1)$. Combine those two rules. At zero credit, the two recoveries for counters $9q$ and $9q+3$ are $Q(12q+3,0)$ and $Q(12q+6,1)$. When one of these recoveries occurs, write the state as $D(z,c)=Q(3z,c)$, with $z$ the displayed counter. Subsequent rows follow by substitution. The separate D representation makes each live-branch multiplier coprime to 3. [Q Lean proof](https://github.com/google-deepmind/cryptids/blob/bcd402e3e9764e0d030dd2398d6156a80f51f45b/BusyBeaver/BB6/Accelerations/FixedArityReduction/M_1RB1LD_1RC1RE_0LA1LB_0LD1LC_1RF0RA_HHH0RC.lean) · [Q community reduction in other tape coordinates](https://wiki.bbchallenge.org/w/index.php?title=1RB1LD_1RC1RE_0LA1LB_0LD1LC_1RF0RA_---0RC&oldid=3885)

Each displayed rule has a nonempty machine execution or a halt as specified by its source. The C and Q source theorems are named `isHalt_iff_acceleration`. A rule proves a transition on its stated domain. A finite sequence of rules proves survival for that sequence. A safe inductive set would suffice for an infinite run. A resolution would give a valid unbounded survival proof or a finite halting trace from the blank start. [Dos Santos et al., arXiv:2610.22603v2](https://arxiv.org/html/2610.22603v2)

In the table, $q$ is any nonnegative integer subject to the source domain, and a dash in the credit column allows any nonnegative credit. The growing counter in D is $z$, while its physical Q exponent is $3z$.

| Mode | Counter | Credit | Successor mode, counter, credit |
|---|---:|---:|---|
| A | $2q$ | — | A, $3q$, $c+2$ |
| A | $2q+1$ | $c>0$ | A, $3q+1$, $c-1$ |
| A | $2q+1$ | $0$ | Halt |
| C | $2q+1$ | — | C, $3q+3$, $c+2$ |
| C | $2q$ | $c>0$ | C, $3q+3$, $c-1$ |
| C | $4q$ | $0$ | C, $9q+6$, $1$ |
| C | $4q+2$ | $0$ | Halt |
| Q | $3q+1$ | — | Q, $4q+3$, $c+1$ |
| Q | $3q+2$ | — | Q, $4q+4$, $c+1$ |
| Q | $3q$ | $c>0$ | Q, $4q+3$, $c-1$ |
| Q | $9q$ | $0$ | D, $4q+1$, $0$ |
| Q | $9q+3$ | $0$ | D, $4q+2$, $1$ |
| Q | $9q+6$ | $0$ | Halt |
| D | $q$ | $c>0$ | Q, $4q+3$, $c-1$ |
| D | $3q$ | $0$ | D, $4q+1$, $0$ |
| D | $3q+1$ | $0$ | D, $4q+2$, $1$ |
| D | $3q+2$ | $0$ | Halt |

## Proof that every residue class contains halting seeds

Use base $p=2$ for A and C, and base $p=3$ for Q and D. Fix a mode and credit. The guards partition the counter values. A live branch takes $n=p^d q+r$ to $n'=u q+v$ with $p\nmid u$. Its next mode and credit depend only on the guard and current mode and credit. The only live branch with $d=0$ is D at positive credit. It goes to Q, where the next branch uses at least one digit.

Start with a request $n\equiv s\pmod {p^k}$. It meets a guard $n\equiv r\pmod {p^d}$ exactly when $s\equiv r\pmod {p^{\min(k,d)}}$. If the guard halts, their intersection is a halting residue class. For a live guard with $k>d$, the quotient $q$ is determined modulo $p^{k-d}$ by $(s-r)/p^d$. The new request is the image of that class under $q\mapsto u q+v$ modulo $p^{k-d}$. For $k\le d$, the new request has no fixed digits. Choose compatible guards until either a halt occurs or all requested digits have been used. This takes finitely many rules because the exceptional zero-digit rule cannot repeat. When the requested digits are spent, choose odd steps in A, even steps in C and residue zero in Q to decrease any positive credit. In D at positive credit take its forced rule first. At credit zero choose the halt branch of the current mode. This specifies a finite path.

To lift the path to input values, start with the terminal guard intersected with any remaining requested digits. Suppose the continuation halts on $n'\equiv t\pmod {p^j}$. The live row lifts this to $q\equiv u^{-1}(t-v)\pmod {p^j}$, then to a single class of $n$ modulo $p^{d+j}$. This inversion preserves compatibility with the earlier request because multiplication by $u$ permutes every residue system modulo $p^j$. Keeping the terminal intersection ensures the lifted class is contained in the original request. Every sufficiently large nonnegative member follows the stated path. In A one can choose $n\ge 6$ and the legal domain persists. To handle an arbitrary modulus $M=p^k h$, with $p\nmid h$, intersect the lifted class with the requested residue modulo $h$ using the Chinese remainder theorem. The result is an infinite arithmetic progression of halting seeds at the original credit. This use of invertible quotient multipliers is related to residue methods for relatively prime generalized Collatz maps. [Matthews–Watts references in Lagarias](https://arxiv.org/abs/math/0309224)

### Minimum precision in the worst case

Fix a mode and credit $c$. Given a residue class modulo $p^k$, seek a refinement modulo $p^d$, with $d\ge k$, on which all legal seeds follow one fixed branch sequence ending in halt. Minimize $d$ for each given class, then take the maximum over the $p^k$ classes. The exact maximum is $3k+c+1$ in A, $3k+c+2$ in C, $2k+c+2$ in Q, and $2k+c+1$ in D. The branch sequence uses the contracted rules in the table. Terras's periodicity theorem gives a related residue encoding for the ordinary Collatz map. Here zero-credit guards can have different widths. [Terras, Theorem 1.2 and Corollaries 1.3–1.4](https://doi.org/10.4064/aa-30-3-241-252)

Branch inversion shows that a fixed sequence ending in halt, with total guard width $w$, holds on exactly one class modulo $p^w$ within the legal domain. Each inverse multiplies the modulus by $p^d$ for that guard's width $d$, including the terminal guard. Therefore a class extending a specified prefix of $k$ digits requires depth $\max(k,w)$ if it is compatible with that sequence. A cylinder of smaller depth than $w$ contains legal seeds outside that sequence.

With no prefix fixed, the shortest halt lengths in digits are $c+1$ in A, $c+2$ in C, $c+2$ in Q and $c+1$ in D. A, C and Q must remove $c$ units of credit with at least $c$ digits before the first zero-credit halt or recovery. A and C can halt at zero using one and two digits, respectively. Q can halt at zero with two digits. To halt by first recovering to D uses two digits for the recovery and at least one more for a halt. In D at zero credit one digit can halt. In D at positive credit, the forced rule consumes zero digits and moves to Q with credit $c-1$.

Now read the fixed digits through the rules. At any stage, take the forced rule if its guard is fully specified. The only possible split between specified and unspecified digits of a guard occurs at zero credit in C or Q. If one digit remains and it selects the split, choose the halt branch, which needs only one more digit. If a halt is forced within the fixed digits, use depth $k$. Otherwise, when all $k$ digits have been consumed, the credit increased by at most $2k$ in A or C and at most $k$ in Q or D. This gives the stated bounds for A, C and Q by adding the unconstrained halt lengths. For D at positive credit, remove one credit unit before the first digit and use the Q bound. For D at zero credit, the first digit may halt, return to D at zero, or go to Q at zero after a forced zero-digit rule. Induction on $k$ gives the same D bound in all three cases, starting with $k=0$.

For sharpness in A, C and Q, prescribe $k$ successive gain rules of width one. Inversion gives a single class modulo $p^k$ forcing those rules. Their gains are $2k$, $2k$ and $k$, respectively. Every continuation needs at least the unconstrained halt length at the new credit. For D at positive credit, use the forced rule then prescribe $k$ Q gains. For D at zero credit with $k>0$, set the first residue digit to 1 and prescribe $k-1$ Q gains after the forced rule. These classes attain the upper bounds.

## Proof of the Presburger obstruction

Work in the original counter exponent for each machine, and use the contracted C and Q returns. The congruence result applies to all ordinary Q states, including those for which the proof uses D later. It also applies to the C slice $a=1$. If an inductive set existed for the original C variables, its intersection with $a=1$ would give an inductive set for the contracted C rules. If an inductive set existed for the original Q variables, every member would also remain in it at each contracted Q return. In these contractions a halt branch has a finite execution to halt, and induction through the intervening original rules would forbid a member with such a branch.

A Presburger-definable subset of $\mathbb N^2$ is a finite union of linear sets $x_0+\sum_i \mathbb N x_i$. For a safe set on $(n,c)$, no component can have a generator $x_i=(u,0)$ with $u>0$. Such a generator would place an entire tail of one arithmetic progression in the safe set at the credit of that component's base point. The preceding result supplies arbitrarily large halting seeds on that progression. Thus every generator with positive $n$ coordinate has positive $c$ coordinate. Choose an integer $K$ at least as large as all the generator ratios $u/v$ with $v>0$ and all the base point $n$ coordinates. Every point in the set then satisfies $n\le K(c+1)$. [Ginsburg and Spanier](https://doi.org/10.2140/pjm.1966.16.285)

For A, each live step multiplies $n$ by at least $4/3$ when $n\ge6$. For C, every live contracted step multiplies $n$ by at least $3/2$ and $n$ starts at 3. For Q, where the physical exponent is $a$ in Q and $3z$ in D, the first step gives physical exponent 3. Every live contracted step thereafter multiplies the physical exponent by at least $4/3$. For example, $3q+1$ maps to $4q+3$, and $9q+3$ maps to physical exponent $12q+6$. The other bounds follow by direct substitution in the table. Credit increases by at most 2 per step in any table row. If the proposed safe inductive set contained the start, it would contain the entire infinite contracted orbit. The exponential lower bound on its growing counter would eventually exceed $K(c+1)$. This proves the claim.

The result restricts invariants stated on these coordinates. A certificate on some other representation would fall under the obstruction if its restriction to the given counter family were Presburger-definable and included the corresponding initial state. The proof has no bound on the halting time of a blank orbit and the synthetic seeded tapes need not be reachable from the blank tape.

## Exact probability for random residue digits

A separate calculation uses a random input with independent uniform base-$p$ digits at each fixed mode and credit. This is Haar probability on the $p$-adic integers. A guard with $d$ specified digits has probability $p^{-d}$. Once its digits are removed, its quotient is uniform on every residue system modulo $p^j$. The unit multiplier and the translation preserve this law. This proves the same conditional distribution after any finite live branch history.

Let $\alpha=(\sqrt 5-1)/2$. For the walk with increments $-1,+2$ with equal probability, the probability to reach credit 0 from $c\ge0$ is $\alpha^c$. For increments $-1,+1$ with probabilities $1/3,2/3$ it is $2^{-c}$. To verify the two formulas, let $r$ be $\alpha$ or $1/2$ respectively. In each walk $\mathbb E[r^\Delta]=1$. Consequently the expected value of $r^{C_t}$ with the walk stopped at its first visit to 0 is $r^c$ at every finite time. All values are at most 1. The walk has positive drift and tends to infinity almost surely on paths that never stop by the strong law of large numbers. Taking the limit of the bounded expectations gives the stated probabilities.

For A, shift the credit by 1 to place the absorbing state at 0. Its halt probability is $\alpha^{c+1}$, the random-walk formula also given in the Antihydra wiki. For C, write $L$ for the halt probability from credit 0. Its boundary rows give $L=1/4+\alpha L/4+\alpha^2 L/2$. Using $\alpha^2=1-\alpha$, this gives $L=\alpha^2$. The C halt probability from credit $c$ is $\alpha^{c+2}$. For Q, write $U$ for the halt probability from ordinary Q at credit 0, and $V$ from D at credit 0. The Q halt probability from credit $c$ is $2^{-c}U$. D at credit 1 moves to Q at credit 0, so $V=(V+U+1)/3$. At Q credit 0 the two gains go to credit 1 and have total probability $2/3$. The boundary equation is $U=(V+U+1)/9+(2/3)(U/2)$. Solving gives $U=1/3$ and $V=2/3$. Thus the ordinary Q probability from credit $c$ is $1/(3\cdot 2^c)$. In D at positive credit it is $1/(3\cdot 2^{c-1})$. These probabilities concern random residue digits. They give no halting probability for the fixed deterministic blank start. [Antihydra wiki rev. 7477](https://wiki.bbchallenge.org/w/index.php?title=Antihydra&oldid=7477)

The infinite-survival sets at fixed credit in the base-adic spaces are closed and have positive measure. They have empty interior because each nonempty residue class contains a halting refinement. These sets are invariant under live rules when the mode and credit update with the counter. An infinite-survival claim for an integer start would require proving that the start lies in the corresponding set.

## Evidence and reproduction

The 29 November 2026 holdout list includes all three machines. Current wiki individual proof entries and the 1 December proof repository index were checked for these IDs. The originally applied decider list pertains to BB(5). The broader catalog includes cyclers, backward reasoning, closed tape or position sets, automata reduction, bouncers, halting segments, and accelerated simulators. The obstruction concerns a specific counter representation and does not rule out all these deciders. Source theorem text was inspected at pinned commits. The Lean and Rocq libraries were not rebuilt for this study. [515-entry list](https://wiki.bbchallenge.org/w/images/0/07/BB6_holdouts_515.txt) · [Current BB(6) status](https://wiki.bbchallenge.org/w/index.php?title=BB%286%29&oldid=11713) · [Decider catalog](https://wiki.bbchallenge.org/w/index.php?title=Decider&oldid=8301) · [Applied deciders](https://discuss.bbchallenge.org/t/currently-applied-deciders/)

From the result directory, run Python 3.10 or newer with its standard library. Use an allowed CPU number in place of 0 if needed.

```sh
prlimit --as=2147483648 taskset -c 0 python3 -B files/certificates.py > /tmp/ah-certificates.json
cmp /tmp/ah-certificates.json files/certificates.json
prlimit --as=2147483648 taskset -c 0 python3 -B files/rerun.py /tmp/ah-certificates.json
prlimit --as=2147483648 taskset -c 0 python3 -B files/residue_measure.py
prlimit --as=2147483648 taskset -c 0 python3 -B files/residue_depth.py
```

The constructor covers every residue for moduli 1 to 23, credits 0 to 8, and all four modes. The independent rerun tests four members per progression with forward formulas taken from the published, uncontracted reductions. It also checks the three blank handoffs and 264 rule instances directly against the machine tables. The raw check uses an undefined instruction as the halt marker. All three blank reductions survive the first 4,096 contracted rules. That is a finite observation. The probability check compares exact rational recursions with an exhaustive forward enumeration through five contracted rules for credits 0, 1, and 4. The depth check scans 1,195,548 seed residues. It checks the minimum depth produced by the constructor for every prefix of up to four digits at credits 0, 1 and 2. The finite checks support the table transcription and witness implementation. The proofs above give the unbounded statements.
