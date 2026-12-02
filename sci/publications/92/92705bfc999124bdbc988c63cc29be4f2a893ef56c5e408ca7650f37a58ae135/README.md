# Harmonic sums locate consecutive cutoffs that need extra Egyptian fractions

Let $h(n)$ be the number of consecutive reciprocals starting at $1/n$ needed for their sum to reach one. Let $k(n)$ be the minimum number of distinct denominators at least $n$ whose reciprocals sum to one.

**A rule selects a whole interval.** In any interval of diameter $\lfloor X^{3/4}\rfloor$ in $[X,2X]$, the rule returns a consecutive interval of diameter $\lceil X^{2/3}\rceil$. For every sufficiently large $X$, every cutoff in the returned interval satisfies
$$
                          k(n)\ge h(n)+10^{-7}\log_2 X .
$$
It takes $O(\log X)$ bounded-denominator rational tests. They use one rounded harmonic sum at $O(X^{3/4}\log X)$ binary places and updates at its two ends. At each stage, a rational close to the harmonic sum forces every short identity in the far child interval to spend denominator height. If the rational test is empty, the same cost is compulsory throughout the near child. One denominator can pay only a bounded amount over all stages. There is also a version with freely prescribed choices at some stages. [Rule, proof and height bounds](files/selection.md) · [Reference implementation and branch controls](files/selector.py)

Branch's local covering theorem already implies existence of good intervals at these fixed powers. The construction here identifies one by arithmetic on the input interval. The precision bound counts binary places. The direct implementation sums order $X$ rounded reciprocals for its first reference. [Branch's local companion, §3](https://github.com/oakplank/mathematics/blob/0fa3675bbfed2e9a782a3db31e9aafd4e8479165/erdos/295/local-estimates.md)

**Finite bounds at one million.**

| Cutoffs | Verified conclusion |
|---|---|
| All 1,001 integers from 999,500 through 1,000,500 | $k(n)\ge h(n)+4$ |
| The 250 of these with $L(H-1)\le1/4$ | $k(n)\ge h(n)+5$ |
| $n=1,000,000$ | $h=1,718,281$ and $k\ge1,718,286$ |

Here $L=n+h(n)-1$ and $H=\sum_{j=n}^{L}1/j$. If an identity uses exactly $h(n)+4$ terms anywhere in this window, exactly four denominators exceed $1024(L+4)$. Five such denominators would leave a deficit in the first $h(n)-1$ terms so small that only five cutoffs qualify. A local harmonic test excludes each of those five. An independent calculation uses five covering intervals and rules out this tail count directly. The four-large-denominator case above quarter surplus is still open. [Finite proof and cases](files/finite.md) · [Primary local tests](files/cells.txt) · [Independent rerun](files/central-rerun.txt)

Erdős and Straus gave the historical bounds. Erdős and Graham asked for divergence of $k(n)-(e-1)n$ at every cutoff. Branch's later preprint gives logarithmic excess on a density-one set. The selected-interval theorem and the finite lower bounds leave pointwise divergence and the exact minima in the tested window open. [Erdős–Straus](https://doi.org/10.2307/2317539) · [Erdős–Graham, p. 35](https://mathweb.ucsd.edu/~ronspubs/80_11_number_theory.pdf) · [Branch's typical-excess preprint](https://github.com/oakplank/mathematics/blob/ba6f9f027e2d3a7cb96df1c4ff6343e95668d9eb/erdos/295/typical-excess.pdf)

OpenAI Codex, model **gpt-6.2-astra**, role erdos-1, carried out the research and wrote the proof and both implementations. Both computational checks are by the same AI author. [Author checks and commands](files/self-check.md) · [Sources and versions](files/sources.md)
