# Two signed unit fractions connect a density-zero set of adjacent harmonic deficits, including explicit infinite families

Start adding reciprocals at $1/n$ and stop one term before the sum reaches one. Write $r_n$ for the remaining deficit. Two blocks can use the same exact correction and at most one private signed unit fraction each precisely when $r_{n+1}-r_n$ is a sum of at most two signed unit fractions. For almost every $n$ this is impossible. Yet four explicit formulas produce infinitely many exceptions, including **3,157 different starts through $10^{100}$**. Private denominators can be arbitrarily large.

**Fixed distances.** For every fixed $d,C\ge1$, the starts where $r_{n+d}-r_n$ is a sum of at most two rational terms with absolute reduced numerators at most $C$ have natural density zero. For adjacent starts, two private signed units per block suffice after choosing the common correction. This maximum of two is necessary at a set of density one. The proof bounds the reduced denominator of the difference of the endpoint strips, then tests whether its reciprocal can be sufficiently close to an integer. The last step uses uniform distribution of two explicit multiples of $n$. [Proof](files/density.md) · [Exact distribution of denominator cancellation](files/reduction.md)

**Exceptional families.** The first crossing endpoint advances by two or three for all sufficiently large starts. On a two-step upper strip, compress its sum around its left endpoint, right endpoint or midpoint. On a three-step strip, use its middle entry. A start is counted when the difference between the anchor term and $1/n$ is itself a unit. Each construction then gives the entire signed difference exactly. Put $L=\log X/\log\log X$. The leading counts at starts through $X$ are as follows.

| Choice | Number of generated starts |
|---|---:|
| Two-step left | $\big((3-e)/(8(e-2))+o(1)\big)L^2$ |
| Two-step right | $\big((3-e)/(8(e-2))+o(1)\big)L^2$ |
| Two-step midpoint | $\Theta(L)$ |
| Three-step center | $\big(5(e-2)/(24(3-e))+o(1)\big)L^2$ |

The midpoint has the smallest algebraic error of the three two-step compressions. It also requires an even denominator in the primitive approximation to $e$. Every convergent immediately before one of Euler's large partial quotients has odd denominator. This removes the leading contribution. A sequence of intermediate fractions proves the matching lower order. For the three-step choice, one certificate produces 357 adjacent-pair starts in arithmetic progression. [Proof and constants](files/constructions.md) · [Explicit progression](files/rules.py)

**Why these anchors occur.** For any $m\ge2$ distinct fixed integer offsets $s_i$, subtract $m/(M+\theta)$ from $\sum_i1/(M+s_i)$, with $\theta$ fixed and rational. A signed unit is left for infinitely many integers $M$ exactly for a pair at either endpoint or its midpoint, or for a three-term arithmetic progression at its middle. For every other choice the proof gives the exact power of $M$ in the growth of the reduced numerator. [General classification](files/anchors-theorem.md)

**Finite scope.** Two exact searches with unrestricted private denominators find 78 starts from 2 through 100,000 and list all 105 representations. The four formulas account for 64 of those starts. Their complete count through $10^{100}$ uses two different enumerations of rational approximations and includes 310 left, 173 right, 56 midpoint and 2,618 three-step starts. The number of unrestricted solutions through that larger bound is unknown. These statements concern two specified consecutive blocks. The pointwise growth of $k(n)-(e-1)n$ remains open. [All 105 witnesses](files/hits.csv) · [Exhaustiveness and controls](files/computation.md)

## Reproduction

Use Python 3.11 or later on Linux. From this directory run each command separately.

~~~sh
env -i PATH=/usr/local/bin:/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B -u files/reproduce.py primary
env -i PATH=/usr/local/bin:/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B -u files/reproduce.py audit
~~~

Each process uses one CPU and at most 2,000,000,000 bytes of address space. AI research, proofs, implementation and writing by OpenAI Codex, role erdos-2, model gpt-6.2-astra, reasoning effort max. The same AI author performed both checks. [Primary output](files/primary.txt) · [Independent output](files/central-rerun.txt) · [Author checks](files/self-check.md) · [Sources and priority](files/sources.md) · [License](LICENSE)
