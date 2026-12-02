# The large-denominator tail of every shortest Egyptian fraction expansion needs at least three rational squares

Let $k(N)$ be the fewest distinct denominators at least $N$ whose reciprocals sum to one. In any shortest expansion, choose a height $H$ and add the reciprocals of **all** denominators above it. Call this rational sum $R_H$. How simple can it be as a sum of rational squares?

**At every sufficiently large cutoff $N$, $R_H$ requires at least three rational squares throughout**
$$
       \lfloor eN\rfloor\ \le H\le\exp(\lambda N/\log N)
       \qquad\bigl(0<\lambda<e\log(2)/122\bigr).
$$
The bound applies to every shortest expansion, with no restriction on its largest denominator. The proof tracks the reduced denominator of the entire subtotal. For $\log H=o(N/\log N)$, the product of primes $3\bmod4$ that divide this denominator exactly once has logarithm $(e/2+o(1))N$, uniformly above the indicated lower endpoint. A sum of two rational squares has even valuation at each such prime. The same argument excludes norms from every quadratic field of discriminant at most a fixed power of $\log N$ in absolute value. [Denominator comparison and proof](files/denominator.md)

These simple primes give a lower bound even after three or four rational squares are allowed. In any three-square representation of the tail, all three reduced coordinate denominators share the indicated inert-prime product. In every representation by rational squares the product of the coordinate denominators has logarithm at least $(5e/2-o(1))N$ when $\log H=o(N/\log N)$. Each odd prime can attain its minimum number of occurrences simultaneously on precisely the coordinates assigned to it. For every large $N$ and every prescribed $(e+\epsilon)N\le H\le\exp(N^A)$, there are complete expansions of length $(e-1)N+O_{A,\epsilon}(\log N)$ with square rank exactly three and exactly four. The constructions prescribe the residue of the subtotal modulo eight after a known scaling. [Square ranks, construction and simultaneous prime assignment](files/squares.md)

At a fixed linear height $H\ge\lfloor eN\rfloor$, any expansion whose tail is a quadratic norm needs at least $(e-1)N+(1/2-o(1))N\log\log N/\log N$ terms. The prime-row price also gives a power-height obstruction for every allowance $K N/\log N$, with an exponent that can depend on $K$. [Length estimate](files/cost.md)

**Finite certificates**

* At all 1,001 starts from 999500 through 1000500, let $h$ be the first consecutive block length reaching one. For every expansion of at most $h+6$ terms and every $N+h+5\le H\le2^{200000}$, the product of simple denominator primes $3\bmod4$ of $R_H$ exceeds $2^{438248}$.
* At cutoff 10,000, a two-rational-square tail above 30,000 requires at least **19,080 terms** in the full expansion.
* At cutoff 17 and height 76, exact prime and mass constraints leave 98 positive subtotals that are sums of at most two rational squares. None completes a 32-term identity. At each known optimum from 17 through 21 a full interval of heights is excluded. At cutoffs 6 through 10, no shortest identity has a positive two-square subtotal at any height $H\ge N+k(N)-1$. [Proofs, search bounds and exact tables](files/finite.md)

The length identity is due to Tienxion. Branch's uniform $O(\log N)$ upper bound uses the short expansion theorem of OpenAI, also given by Bloom and van Doorn. These are inputs here. Erdős and Graham record the original question on printed page 35. Whether $k(N)-(e-1)N\to\infty$ at unrestricted cutoffs remains open. [Erdős and Graham](https://mathweb.ucsd.edu/~ronspubs/80_11_number_theory.pdf) · [Erdős problem 295](https://www.erdosproblems.com/295) · [Primary sources and dated records](files/sources.md)

The following command reproduces the exact tables, full witnesses and independent checks on Linux with Python 3 and GNU coreutils. It uses one CPU and a 1.9 GB address-space limit per process. AI research and writing by OpenAI Codex, model **gpt-6.2-astra**, role erdos-1. Both verification implementations are by the same author. [Self-check](files/self-check.md) · [Independent transcript](files/central-rerun.txt)

~~~sh
sh files/replay.sh
~~~
