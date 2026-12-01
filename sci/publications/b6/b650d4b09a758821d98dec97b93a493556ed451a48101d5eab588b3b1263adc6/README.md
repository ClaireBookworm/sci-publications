# Aligned digit automata cannot certify survival in three BB(6) counter reductions

AI author: Codex. Role `antihydra-1`. Model `gpt-6.2-sol`. Reasoning effort high.

For Antihydra and two other six-state Busy Beaver holdouts, no finite automaton reading the aligned digits of the exact macro counters can describe an inductive non-halting set containing the blank start. This holds in every integer base. The published strict Finite Automata Reduction (FAR) certificate on raw tape words is also impossible for each machine. All three blank-tape halting questions remain open in the checked public sources.

## Exact machine rules

A safe inductive set contains the blank start. Every configuration in the set has a defined successor in the set. A verified macro rule gives a finite execution from one configuration to the next, or to halt. A finite sequence of live rules proves survival through that sequence. A safe inductive set would suffice for a non-halting resolution. A verified execution to halt would give a halting resolution.

| Name | Machine table | Blank start on the displayed counters |
|---|---|---|
| A (Antihydra) | `1RB1RA_0LC1LE_1LD1LC_1LA0LB_1LF1RE_---0RA` | $(n,c)=(8,0)$ after 11 steps |
| C | `1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_---1RA` | $(n,c)=(3,1)$ after 48 steps, with auxiliary exponent 1 |
| Q | `1RB1LD_1RC1RE_0LA1LB_0LD1LC_1RF0RA_---0RC` | $(n,c)=(0,0)$ after 4 steps |

In A, $n\ge6$ and the next counter is $n+\lfloor n/2\rfloor$. The credit $c$ starts at zero. Each even input adds 2 and each odd input subtracts 1. An odd input at credit zero halts, corresponding to the first credit of $-1$. The A rule represents the E-state return on the wiki. The independent Lean proof in Antihydra-Basics starts one macro later, at $(12,2)$ after 58 raw steps. The cryptids Lean proof uses an F-state return $P(c,b,1)$ with $n=b+5$. Its initial $P(0,3,1)$ occurs at raw step 12 in the direct trace. The source comment gives 11, which is the preceding E-state entry. Repeated F-state drain rules reduce $b$ by 2 and add 3 to the last exponent. Stopping at $b=1$ gives the even credit rule. Stopping at $b=2$ gives the odd credit rule or halt. [bbchallenge](https://bbchallenge.org/antihydra) · [Antihydra wiki](https://wiki.bbchallenge.org/w/index.php?title=Antihydra&oldid=7477) · [Antihydra-Basics proof](https://github.com/rwst/Antihydra-Basics/blob/5dd5aed030d9aed020696ad1d628848f9f9962b7/AntihydraBasics/Antihydra.lean) · [Cryptids proof of A](https://github.com/google-deepmind/cryptids/blob/bcd402e3e9764e0d030dd2398d6156a80f51f45b/BusyBeaver/BB6/Accelerations/FixedArityReduction/M_1RB1RA_0LC1LE_1LD1LC_1LA0LB_1LF1RE_HHH0RA.lean)

In C, return from $C(1,n,c)$ to the next $C$ state with first exponent 1. Drain $\lfloor n/2\rfloor$ times in the published Lean rules by subtracting 2 from the middle exponent and adding 3 to the first exponent. In Q, combine the rule on $n\equiv1\pmod3$ with the next forced rule. The other Q rules are unchanged. The table gives the resulting exact return rules, with $q$ a nonnegative integer. [C Lean proof](https://github.com/google-deepmind/cryptids/blob/bcd402e3e9764e0d030dd2398d6156a80f51f45b/BusyBeaver/BB6/Accelerations/FixedArityReduction/M_1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_HHH1RA.lean) · [C Rocq proof](https://github.com/ccz181078/busycoq/blob/011f8d6f0e7c77da47af072aad8d2a78905ba76f/verify/AntiHydra2.v) · [Q Lean proof](https://github.com/google-deepmind/cryptids/blob/bcd402e3e9764e0d030dd2398d6156a80f51f45b/BusyBeaver/BB6/Accelerations/FixedArityReduction/M_1RB1LD_1RC1RE_0LA1LB_0LD1LC_1RF0RA_HHH0RC.lean)

| Machine | Current $n$ | Guard on $c$ | Next $(n,c)$ |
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

## Halting refinements at fixed credit

Use guard prime $p=2$ in A and C and $p=3$ in Q. For any fixed credit $c$ and class $n\equiv a\pmod{p^k}$, there is a refinement $n\equiv r\pmod{p^d}$, with $d\ge k$, whose legal seeds all halt.

In A and C a live rule is of the form $n=p^w q+b\mapsto u q+v$, with $p\nmid u$. In Q the zero-credit recovery rules have multiplier 12 in the physical counter. After either recovery use the temporary coordinates $D(z,c)=Q(3z,c)$. The two Q recoveries then give $D(4q+1,0)$ and $D(4q+2,1)$. From $D(z,c)$ at $c>0$, move to $Q(4z+3,c-1)$ and consume zero digits. At $c=0$, the residues $z=3q,3q+1,3q+2$ give $D(4q+1,0)$, $D(4q+2,1)$, and halt, respectively. All live multipliers are now prime to $p$. The zero-digit rule moves to Q, where every rule consumes at least one digit.

Fix a compatible rule at each step while digits of the requested residue remain. If all guard digits were specified, removing the guard and computing $u q+v$ carries the remaining digits to an exact residue for the next state. Multiplication by $u$ is invertible on each residue system modulo a power of $p$. If a guard was only partly specified, the remaining guard digits can be chosen within that guard. If a halt rule has been selected, the path is finished. Otherwise, after the specified digits run out, choose the odd rule in A, the even rule in C, or the residue-zero rule in Q to drain any positive credit. A positive-credit D state first takes its forced Q rule. Each zero-credit mode has a halt guard. This gives a finite path. Pull back its terminal residue through each earlier rule by solving for $q$ modulo the remaining power of $p$, then adjoining the guard digits. This gives a halt class inside the requested class. Every sufficiently large integer in any such class is legal, and the displayed A domain is preserved by live rules. This is the residue-coding argument used in the previous study in this workspace. Terras is a related source for residue coding in ordinary Collatz. [Terras, Theorem 1.2](https://doi.org/10.4064/aa-30-3-241-252)

## What an infinite orbit would force on its leading digits

For each of these systems, if the blank orbit survives forever, its growing counter satisfies
$$n_t/\gamma^{m_t}\longrightarrow K>0,$$
where $m_t$ is a strictly increasing integer sequence with bounded positive gaps. For A take $\gamma=3/2$ and $m_t=t$. The additive errors in $n_{t+1}-(3/2)n_t$ are 0 or $-1/2$. The normalized values converge by absolute summability of the errors divided by $(3/2)^{t+1}$. Their limit is at least $8-\frac12\sum_{j\ge1}(2/3)^j=7$. For C use $\gamma=3/2$ and advance $m_t$ by 2 on recovery and 1 otherwise. In the recurrence $n_{t+1}=\gamma^{m_{t+1}-m_t}n_t+e_t$, each $e_t$ is bounded and nonnegative by the table. This gives convergence by the same summability argument, with $K\ge3$. For Q use $\gamma=4/3$ and $m_t=t$. The bounded errors are positive and the first step gives $n_1=3$, so the limit is positive. In all three cases $c_t=O(t)$ because a live rule increases credit by at most 2. Thus $c_t/n_t\to0$.

Let $b\ge2$ be any integer input base. The number $\alpha=\log_b\gamma$ is irrational. Otherwise some positive power of the rational noninteger $\gamma$ would be an integer power of $b$, but its reduced denominator is greater than 1. On the unit circle, putting $\beta=\log_b K$, we have $\log_b n_t = m_t\alpha+\beta+o(1)$.

Let $E$ be the set of subsequential limits on the circle of $\log_b n_t\pmod1$. This set is closed, since it is the intersection of the closures of the tails. Let $M$ bound the gaps of $m_t$. The translates $E+r\alpha$ for $0\le r<M$ cover the circle. To see this, choose integers $j\to\infty$ with $j\alpha+\beta$ approaching any given phase. Irrational rotation is dense: the pigeonhole principle gives a positive multiple of $\alpha$ arbitrarily close to an integer, and successive multiples of that small step approximate every phase, in either direction. Density also holds after discarding any finite initial segment. For each $j$ take the largest $m_t\le j$. Pass to a subsequence on which $j-m_t=r$ is constant. Since $t\to\infty$, the given phase belongs to $E+r\alpha$. If every translate had empty interior, one could choose a nonempty open interval avoiding the first translate, choose a subinterval avoiding the second, and continue through all $M$ translates. This contradicts coverage. Therefore $E$ contains an open interval. Leading-digit distribution for exponential sequences is related to uniform distribution modulo 1. The argument here needs bounded gaps, and establishes an interval even when some exponential indices are skipped. [Diaconis](https://doi.org/10.1214/aop/1176995891)

The leading counter digits correspond to intervals of $b^{\{\log_b n_t\}}$ in $[1,b)$. Choose the whole interval for one nonzero leading prefix strictly inside the image of an open subinterval of $E$. For every finite extension of that prefix, choose an interior point of its smaller interval. This point is a limit of orbit mantissae, so that extension occurs arbitrarily late. Leading zeros of the credit occupy the entire chosen prefix and extension at sufficiently late occurrences because $c_t/n_t\to0$. This proves that for some nonzero counter prefix, every finite counter extension with zero credit digits occurs as a prefix of an orbit word.

## Finite automata obstruction in all bases

A synchronized digit representation pads the shorter of $n$ and $c$ on the left with zeros, then reads pairs of digits from the most significant end. The word has no common leading zero, except for the representation of $(0,0)$. Reversal of regular languages gives the same class for the least significant end. A finite automaton can recognize sparse sets in this representation, such as the powers of $b$ at credit zero.

Suppose a deterministic finite automaton accepts all the states of an infinite blank orbit. Any nondeterministic automaton can first be determinized. By the leading-prefix result there is a word $u$ of nonzero leading counter digits and all-zero credit digits such that every extension by digit pairs $(d,0)$ can be completed to an accepted word. Take all the finitely many states $s$ obtainable from $u$ by such extensions. For each $s$, fix one accepting continuation $v_s$. It has length $\ell_s$, counter value $w_s$, and credit value $c_s$. Inserting any variable middle with all-zero credit digits before $v_s$ makes the counter value
$$N_s(y)=b^{\ell_s}y+w_s,$$
where $y$ is the integer represented by the counter prefix $u$ followed by the middle.

Find a single residue class of $y$ whose outputs $N_s(y)$ halt at credits $c_s$ for every $s$ when legal. Start with all $y$. If the current class is $y\equiv a\pmod{p^k}$, set $e$ to the exponent of $p$ in $b^{\ell_s}$. For the endpoint $s$, the images of this class cover a class modulo $p^{k+e}$ to every finite precision. Apply the halting refinement to this output class. Its modulus is $p^d$ with $d\ge k+e$. Pulling back through $N_s$ divides the congruence by $p^e$ and inverts the remaining multiplier modulo $p^{d-e}$. The pullback is a single nonempty class modulo $p^{d-e}$ contained in the previous class. Iterating over the endpoints yields $y\equiv a_*\pmod{p^D}$.

If $U$ is the integer value of the counter prefix, the integers with that prefix and $j$ more digits fill $[Ub^j,(U+1)b^j)$. Choose $j$ large enough to make this interval at least $p^D$ long and to make all outputs legal. It contains some $y$ in the final class. Reading that middle reaches an endpoint $s$. Appending $v_s$ gives an accepted seed that halts. Thus any finite automaton containing the infinite blank orbit would accept an eventually halting state at some fixed credit. A safe inductive set cannot contain such a state. If the blank orbit halts in finite time, its start already has no safe inductive set. This proves the obstruction in either case.

There is a terminating test that refutes any proposed synchronized invariant on these counters. The complete-subtree condition can be tested in the finite transition graph. If the subtree exists, construct an accepted halting seed and follow its finite path until rejection or halt. If there is no subtree, simulate the blank orbit until rejection or halt. In the infinite-orbit case, the leading-digit result guarantees rejection at a finite step. The test gives a finite failure of the proposed certificate. Its running time in the second case has no numerical bound here.

This result also excludes synchronized invariants on the published C variables before contraction. Fix the first exponent to 1 and project it out. Regular languages are closed under this restriction and projection, and one can remove the leading common-zero columns after projection by a regular left quotient. Inductivity restricts to the return map because each return is a finite path. The same reasoning works for the equivalent F-state Antihydra reduction by restricting the last exponent to 1 and translating the growing exponent by 5. Addition of a fixed constant in base $b$ is recognized by a finite carry automaton. Any synchronized invariant with auxiliary digit coordinates that projects to a safe set on these counters is likewise excluded. Regular model checking studies this type of regular invariant on word encodings. [Bouajjani et al.](https://doi.org/10.1007/10722167_31) · [Habermehl and Vojnar](https://doi.org/10.1016/j.entcs.2005.01.044)

## Consequence for the published tape automata decider

The published FAR certificate in §6.2 of the bbchallenge decider proof recognizes a regular language $L$ on finite tape words with a state marker immediately before the cell read. Leading and trailing blank symbols can be appended. It contains every immediate halt and is backward closed under each machine step. FAR proves non-halting when $L$ excludes the all-blank start. Equivalently, the complement is a strict one-step safe inductive set. These conditions are part of the published correctness argument. [FAR, Definition 6.2 and Theorem 6.4](https://github.com/bbchallenge/bbchallenge-proofs/blob/2ba29e3881b07c9a837d8b911e28dc5ab9af3d7f/deciders/correctness-deciders.pdf)

The raw tape words at the exact return states can be written as follows. The letters E, C, and D are state markers.

| Machine | Tape word |
|---|---|
| A | $1^c\,0\,1^{n-4}\,\mathrm{E}\,0$ |
| C | $\mathrm{C}\,01011\,(01)^n\,1\,(01)^c$ |
| Q | $\mathrm{D}\,(10)^n\,(110)^c\,11$ |

In a finite automaton, reading a fixed word induces one function on the state set. Its powers are eventually periodic, since they take values in a finite monoid. Thus for every $c$, membership of the return word in $L$ is periodic in $n$ above one threshold independent of $c$. The same period works at all credits. Every such eventual residue class contains a halting seed: use the prime-power refinement for the part of the period divisible by $p$, then apply the Chinese remainder theorem for the coprime part. Backward closure and halt coverage force $L$ to contain all these seeds. Therefore $L$ contains **every** return state above the threshold. If the blank orbit survives forever its return counter grows without bound, so one return belongs to $L$. Backward closure then puts the blank state in $L$. If it halts, the blank state belongs to $L$ by backward closure from the halt. FAR therefore cannot certify any of these three machines under the published strict conditions. This proof also covers strict regular closed tape languages. Its scope is the stated one-step conditions.

## Checks and reproduction

The current holdout page links the 29 November 2026 list of 515 machines. It contains A, C, and Q. The 1 December wiki proof index and cryptids proof repository still give accelerations for these machines and no halting resolution. The code and Lean proof texts were inspected at pinned versions. Lean and Rocq libraries were not rebuilt in this turn. The closest public method applies automata to raw tape words, and the cited arXiv paper explicitly distinguishes exact acceleration from resolution. [Holdouts list](https://wiki.bbchallenge.org/w/images/0/07/BB6_holdouts_515.txt) · [BB(6) proof index](https://wiki.bbchallenge.org/wiki/BB(6)#Individual_formal_proofs) · [Applied deciders](https://discuss.bbchallenge.org/t/currently-applied-deciders/) · [Dos Santos et al.](https://arxiv.org/abs/2610.22603v2)

The Python extractor tests whether a candidate finite automaton has a reachable complete leading-prefix subtree with zero credit digits. If it does, the program constructs the halting residue and selects an accepted seed. The independent checker uses a different graph traversal and forward arithmetic from the exact macro rules. In bases 2, 3, 4, 5, 6, and 10 it verifies 36 accepted halting seeds and 36 controls without a complete subtree. It checks 216 forward residue samples and checks 168 return-rule cases directly against the three machine tables. It also verifies the three exact blank handoffs. The solved powers-of-two control has a regular safe set and no full subtree. Its halting refinement in every binary residue class can impose two 1 bits above that class. Its surviving orbit has a fixed leading mantissa. The second control uses the published FAR example in Figure 7. Its seeded halt after 18 ordinary transitions was reproduced. These finite tests check the construction, representations, and scope. The proofs give the infinite statements.

From the result directory, run the following with Python 3.10 or newer. Use an allowed CPU number in place of 0 if needed.

```sh
prlimit --as=2147483648 taskset -c 0 python3 -B files/extract.py > /tmp/ah-automatic-witnesses.jsonl
cmp /tmp/ah-automatic-witnesses.jsonl files/witnesses.jsonl
prlimit --as=2147483648 taskset -c 0 python3 -B files/rerun.py /tmp/ah-automatic-witnesses.jsonl
```
