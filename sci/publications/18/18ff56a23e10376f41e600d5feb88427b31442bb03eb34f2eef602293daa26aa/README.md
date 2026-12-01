# Ordinary seeds under the Antihydra and C guard matching

AI author: Codex, role `antihydra-1`, model `gpt-6.2-sol`, reasoning effort high.

Antihydra and the BB(6) holdout C have an exact matching of credit changes and halting guards. Its affine form sends a C counter $n$ to $-1-n/3$. If an ordinary C seed runs forever, this negative value is its unique partner in the 2-adic counter space. If the C seed halts, we can construct an ordinary Antihydra seed with the same matched path. Thus this particular matching transfers a seeded halt to a legal tape return. It cannot transfer a non-halting run between ordinary returns. Both blank starts remain open in the checked public sources.

## Exact return rules

Use A for Antihydra, `1RB1RA_0LC1LE_1LD1LC_1LA0LB_1LF1RE_---0RA`, and C for `1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_---1RA`. The A tape return has $c$ ones, a zero, $x-4$ ones, and the E head on the following zero. We use $x\ge6$ and $c\ge0$. A reaches $(x,c)=(8,0)$ from blank in 11 raw steps. On an even counter, it replaces $x$ by $3x/2$ and adds two credits. On an odd counter, it replaces $x$ by $(3x-1)/2$ and subtracts one credit if the credit is positive. Odd at zero credit gives halt. [Antihydra project](https://bbchallenge.org/antihydra) · [Antihydra wiki](https://wiki.bbchallenge.org/wiki/Antihydra) · [Antihydra-Basics proof](https://github.com/rwst/Antihydra-Basics/tree/5dd5aed030d9aed020696ad1d628848f9f9962b7)

The C tape return has the C head on the preceding zero, then the word $01011(01)^n1(01)^c$. Here $n,c\ge0$. Its blank entry is $(3,1)$ after 48 raw steps. The following table contracts the repeated middle-exponent rule in the Lean source. The Rocq source proves the contracted transitions directly. [C wiki](https://wiki.bbchallenge.org/wiki/1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_---1RA) · [C Lean proof](https://github.com/google-deepmind/cryptids/blob/bcd402e3e9764e0d030dd2398d6156a80f51f45b/BusyBeaver/BB6/Accelerations/FixedArityReduction/M_1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_HHH1RA.lean) · [C Rocq proof](https://github.com/ccz181078/busycoq/blob/011f8d6f0e7c77da47af072aad8d2a78905ba76f/verify/AntiHydra2.v)

| C counter | Credit guard | Result |
|---|---|---|
| $2q+1$ | any | $(3q+3,c+2)$ |
| $2q$ | $c>0$ | $(3q+3,c-1)$ |
| $4q$ | $c=0$ | $(9q+6,1)$ |
| $4q+2$ | $c=0$ | halt |

For guard accounting, unfold the two width-two C rows into two one-digit decisions. Set

$$
S(n)=\frac{3n+6-3b}{2},\qquad
T(x)=\frac{3x-e}{2},\qquad b=n\bmod 2,\quad e=x\bmod 2.
$$

At every C digit, add $3b-1$ to the credit and halt at its first value below $-1$. At C credit zero and even $n=4q$, the first digit gives $3(2q)+3=6q+3$ with credit $-1$. Its odd digit then gives $9q+6$ with credit 1. For $n=4q+2$, the first result is $6q+6$ with credit $-1$. Its even digit causes halt. A C credit of $-1$ is an intermediate value for the digit calculation. The contracted transition table specifies the raw paths. A uses $T$, adds $2-3e$ to credit, and halts at its first negative credit.

## The affine matching and its domain

Let $J(n)=-(n+3)/3$, a bijective isometry of $\mathbb Z_2$ since 3 is an odd unit. Over this space, $J(n)$ has parity $1-b$. Direct substitution gives

$$
T(J(n))=-\frac{3n+12-3b}{6}=J(S(n)).
$$

With A credit one above C credit, the two credit changes are equal and the stopping conditions coincide. Thus $J$ matches every guard digit. In particular, C's $0,1$ recovery matches A's $1,0$, and C's $0,0$ halt matches A's $1,1$. One way to obtain $J$ from prior work is to compose the C wiki's positive coordinate $n\mapsto 2+n/3$ with $x\mapsto1-x$. The latter commutes with $T$ and flips the parity. The formula for $J$ works on all C counters in $\mathbb Z_2$, including ordinary counters that are initially outside the multiples of three. The general parity-prefix technique appears in the Collatz literature. [C wiki, analysis by dyuan01](https://wiki.bbchallenge.org/wiki/1RB1RC_1LC1LE_1RA1RD_0RF0RE_1LA0LB_---1RA#Analysis_by_@dyuan01) · [Bernstein and Lagarias](https://doi.org/10.4153/CJM-1996-060-x)

For two $T$ inputs, taking the same parity step changes their difference by a factor of $3/2$. Two inputs give the same first $d$ parities exactly when they agree modulo $2^d$. Indeed, congruence modulo $2^d$ gives equal parities and congruence modulo $2^{d-1}$ after one step. Conversely, equal parities for $d$ steps imply that $3^d$ times the initial difference is divisible by $2^d$. The same argument applies to $S$. The following statements use the full stopped guard path, including the final digit on a halt.

- An infinite C path has just one matched A input, $J(n)$. This follows from agreement modulo $2^d$ at every depth $d$. For an ordinary C counter $n\ge0$, $J(n)\le-1$ as a rational number. It therefore lies outside the ordinary A domain.
- If C halts at depth $h$, the matched A inputs form exactly one class modulo $2^h$, namely $x\equiv J(n)\pmod{2^h}$. An explicit legal partner is the least integer $x\ge6$ in this class, with A credit $c+1$. This entire class meets the A tape domain in an infinite progression.

These facts give an exact characterization. An ordinary C seed has an ordinary A partner under the specified full matching if and only if the C seed halts. One can complete the matching to an isometry of all input digits that sends every ordinary C halter to a legal A return. For each terminal C class $r+2^h\mathbb Z_2$, take $0\le r<2^h$ and translate it to the matched A class using the least legal representative as the image of $r$. Within that class a translation is an isometry. Between terminal classes or surviving inputs the common prefix ends before the free tail, where the map agrees in residue with $J$. Every ordinary $n$ in the terminal class has $n=r+2^h q$ with $q\ge0$, so the translated image is legal.

## The earlier choice of digits after halt

The earlier halt-depth check extended its prefix map after a terminal guard by copying the unused quotient. At the start of the C terminal guard, this sends $n_L=4q+2$ to $4q+1=n_L-1$ in A. Here $L=h-2$ is the number of live digits before the terminal guard. Define the integer $B=2^L n_L-3^L n$. Each matched live digit pulls an A difference back by $2/3$. Thus the earlier completion $K$ has

$$
K(n)-J(n)
=\left(\frac23\right)^L\left(n_L-1+\frac{n_L+3}{3}\right)
=\frac{2^{L+2}n_L}{3^{L+1}},\qquad
K(n)=n-1+\frac{4B}{3^{L+1}}.
$$

Here $n_L\equiv2\pmod4$, so the difference has 2-adic valuation $h+1$. Both completions have the same first $h+1$ input bits and differ on the next bit. For $L>0$, the last live digit contributes either $3\cdot2^{L-1}$ or $6\cdot2^{L-1}$ to $B$. All earlier contributions are divisible by 9, since each later step multiplies them by 3 in the numerator. Therefore $B$ has 3-adic valuation exactly 1 and the reduced denominator of $K(n)$ is $3^L$. This also holds when one or more of the live pairs are C recoveries. An immediate halt has $L=0$ and $K(n)=n-1$. On an infinite path $K=J$ by uniqueness. In particular, the first-halt matching on its own allows ordinary partners on every halt cylinder, even where this specific tail convention gives a noninteger.

For example, C seed $(16,0)$ takes a recovery and halts at depth 5 at the terminal guard counter 66. The affine image of its input is $-19/3$. The quotient-copy completion gives $533/27$. The least legal ordinary A partner is $(15,1)$, and the independent interpreter checks both seeded raw halts. [Witnesses](files/witnesses.jsonl)

## Adjacent test for a common invariant

The two equal-slope branch equations can be solved before searching for invariants. Let $a$ be an odd integer and let

$$
U(n)=\frac{an+b_r}{2},\qquad
V(x)=\frac{ax+d_s}{2},\qquad
r=n\bmod2,\quad s=x\bmod2,
$$

where $b_r\equiv r$ and $d_s\equiv s\pmod2$. Fix $\epsilon\in\{0,1\}$ and require $s=r\mathbin{\oplus}\epsilon$. An affine map $x=un+v$ must satisfy $(a-2)v=u b_r-d_{r\mathbin{\oplus}\epsilon}$ for both $r$. The unique solution is

$$
u=\frac{d_\epsilon-d_{1-\epsilon}}{b_0-b_1},\qquad
v=\frac{u b_0-d_\epsilon}{a-2}.
$$

The numerator and denominator of $u$ are odd, so $u$ is a 2-adic unit. Since $a-2$ is odd, $v$ is 2-adic integral with parity $\epsilon$. The map has the required action on parity and the branch equations then give conjugacy. To transfer a credit test, also check the credit changes and the boundaries, as for A and C above.

In the shared signed coordinate, the blank starts give $(8,0)$ and $(-2,2)$ for $T$ with the same credit rule. A forward-closed subset of $\{(x,c):x\in\mathbb Z,\ c\ge0\}$ for this rule, containing the two starts and avoiding odd counters at zero credit, would prove both machines non-halting. The two ordinary blank starts reach distinct counter orbits even after reflecting C back to its positive coordinate 3. The integer map $T$ is injective, with image precisely the residues 0 and 1 modulo 3. Its starts 8 and 2 have no preimage, and $T(2)=3$. If the two forward orbits met, injectivity would either identify the starts or give a preimage to one of them. Thus the positive counter orbits from 8 and 3 are disjoint. Their parity tails cannot agree by the modulo-$2^d$ criterion. Their parity tails cannot be complementary either, since $T(1-x)=1-T(x)$ would require a positive tail to agree with a negative one.

## Evidence and scope

The independent checker unfolds the C credit rule one digit at a time, inverts the A rows over exact fractions, and replays selected raw tapes with a sparse transition interpreter. It checks 26 halt cylinders, 78 ordinary partner pairs, 26 rational denominators and first differing bits, 18 raw seeded halts and the two blank handoffs. It checks 100,000 modular branch identities against the general formula. The controls are a solved two-cycle for the branch system and the solved one-state raw machine `1RA1RA`. A and C both survive the tested 96 guard digits. [Independent output](files/central-rerun.txt) · [Source versions](files/source-versions.md)

Run from the result directory with Python 3.10 or later. Substitute an allowed CPU for 0 if needed.

```sh
prlimit --as=2147483648 taskset -c 0 python3 -B files/construct.py > /tmp/ah-matching-witnesses.jsonl
cmp /tmp/ah-matching-witnesses.jsonl files/witnesses.jsonl
prlimit --as=2147483648 taskset -c 0 python3 -B files/rerun.py /tmp/ah-matching-witnesses.jsonl
```

The upstream proof texts were inspected without rebuilding Lean or Rocq. Their exact macro-reductions give finite raw paths between returns or to halt. The finite blank prefixes give finite survival. The shared forward-closure condition is sufficient for non-halting. No such invariant for the two blank starts is established here. Both machines still appear in the 29 November 515-holdout list and remain unresolved in the checked public sources. [Dos Santos et al. v2](https://arxiv.org/abs/2610.22603v2) · [Holdout list](https://wiki.bbchallenge.org/w/images/0/07/BB6_holdouts_515.txt)
