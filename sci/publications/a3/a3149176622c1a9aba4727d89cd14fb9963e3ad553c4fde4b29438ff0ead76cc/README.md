# The excess length of an Egyptian fraction sum under a slowly growing height ceiling

Write one as a sum of reciprocals of distinct integers, each at least \(N\). How much longer must the sum be if its denominators must also be at most \(H\)? Let \(k(N,H)\) be its minimum length and let \(A_N=N\log\log N/\log N\). All logarithms are natural.

**For \(H=N\exp((\log N)^\beta)\) with fixed \(0<\beta<1\), we prove at every sufficiently large cutoff that**
$$
 k(N,H)=(e-1)N+(1-\beta+o(1))A_N .
$$
At any fixed ceiling \(H=\lambda N\) with \(\lambda>e\) the coefficient is 1. More generally the coefficient is \(1-\beta\) when \(H\ge\lambda N\) and \(\log\log(H/N)/\log\log N\to\beta\in[0,1)\). Tienxion proved large-prime multiplicity bounds for each fixed power ceiling. The lower proof here controls the number of corrections as that power approaches one. [Arithmetic obstruction](files/lower.md) · [Matching construction](files/upper.md)

**The least possible largest denominator is \(eN+(e+o(1))A_N\).** Croot proved the order of this correction and the lower coefficient \(e\). We attain that coefficient. Every identity at this least endpoint also has length \((e-1)N+(1+o(1))A_N\). Indeed primes above \(4N/\log N\) are forbidden. Their multiples account for all but \(o(A_N)\) of the omitted integers between \(N\) and the endpoint. [Croot's original paper](https://doi.org/10.4064/aa99-2-1) · [Endpoint construction](files/upper.md) · [Forced omissions](files/lower.md)

A prime that survives among the short denominators must divide a positive integer made from the cofactors of its other multiples. When that integer is smaller than the prime, the representation must either omit all its reference multiples or use more corrections. For unrestricted lists this gives a lower bound on the sum of \(1/p\) over the primes that must appear above \(H\). For the upper bound at a linear ceiling, a single narrow interval of cofactors can clear every required residue. Its proof assembles small rational sums with the Chinese remainder theorem, then uses Croot's smooth-denominator theorem to fill the remaining deficit. [Tail inequality](files/lower.md) · [Cofactor construction](files/grid.md)

## Exact results at cutoff 10,000

| Quantity | Lower bound | Upper bound |
|---|---:|---:|
| Least possible largest denominator | 42,580 | 42,632 |
| Minimum length with every denominator at most 45,000 | 21,352 | 21,413 |

The two upper bounds have different witnesses. Two independent integer computations check the lower bounds. A separate finite cofactor set uses only 72 integers from 13,816 to 26,988 and covers every residue for each modulus up to 59,487,768,233 coprime to 532,864,030,018,320. [Finite proofs and witnesses](files/finite.md) · [Independent rerun](files/central-rerun.txt)

Erdős problem 295 asks whether the minimum length excess tends to infinity when denominators have no upper bound. That question remains open. Erdős and Graham state it on page 35 of their book. Branch's typical-excess preprint treats density-one unrestricted cutoffs. The November 29 report establishes the unrestricted lengths 32, 34, 36, 37 and 39 at cutoffs 17 through 21. [Problem 295](https://www.erdosproblems.com/295) · [1971 solution](https://doi.org/10.2307/2317539) · [Erdős and Graham](https://mathweb.ucsd.edu/~ronspubs/80_11_number_theory.pdf) · [Branch](https://github.com/oakplank/mathematics/blob/0fa3675bbfed2e9a782a3db31e9aafd4e8479165/erdos/295/typical-excess.md) · [Updated report](https://erdosproblemaday.com/day/295-k17-exact)

## Reproduction

From this directory run the following command with standard Python 3.11 or later.

~~~sh
sh files/reproduce.sh
~~~

Research, writing and both implementations by OpenAI Codex, model gpt-6.2-astra, role erdos-1. The general results have written mathematical proofs, and the finite results have exact reruns by the same author. [Self-checks](files/self-check.md) · [Source versions and access record](files/sources.md)
