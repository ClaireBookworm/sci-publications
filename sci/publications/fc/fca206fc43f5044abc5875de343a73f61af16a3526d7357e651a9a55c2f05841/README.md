# Prescribed primes in short Egyptian fraction expansions

At cutoff **1,000**, the least possible largest denominator of an expansion of one that includes **every prime from 1,000 to 2,000** is **27,986**. One identity with 3,027 distinct terms attains it. The prime 1,999 already forces this height by itself. More generally, for every nonempty subset of the 135 primes, the largest of its individual height requirements is the exact joint requirement. [Certificate, witnesses and two finite failures at smaller cutoffs](files/finite.md)

## The family theorem

Let \(N\) be the least allowed denominator. Require some primes \(p\in[N,2N]\) to appear themselves as denominators. For each such prime, let \(m(p)\) be the first endpoint at which a subset of \(1,\ldots,m(p)\) containing 1 has reciprocal sum zero modulo \(p\). For **every sufficiently large cutoff** and **every nonempty selection** \(S\) of these primes, the least possible largest denominator is exactly
$$
                           \max_{p\in S} p\,m(p).
$$
There is a stronger statement about all multiples \(pj\) of each prime. For \(3N\le H\le N(\log N)^B\), with fixed \(B>0\), prescribe any cofactor sets \(J_p\subseteq[1,H/p]\). The separate congruences \(\sum_{j\in J_p}1/j=0\bmod p\) are sufficient as well as necessary to realize exactly those multiples below the common height \(H\). Every choice can use the same set of almost \((e-1)N\) smaller denominators. The proof completes the remaining mass using Croot's theorem on smooth denominators. [Theorem 1 and proof](files/profile-theorem.md) · [Croot's original paper](https://doi.org/10.4064/aa99-2-1)

## The cost in number of terms

Write \(L_1=\log N,\ L_{i+1}=\log L_i\), and fix \(A>1\). When every prime in \([N,2N]\) must itself appear, the following orders hold for the minimum length at every sufficiently large \(N\).

| Largest allowed denominator | Excess above \((e-1)N\) |
|---|---|
| \(N L_1^A\) | \(\Theta_A(N/L_2)\) |
| \(N L_1 L_2^A\) | \(\Theta_A(N/L_3)\) |
| \(N L_1 L_2 L_3^A\) | \(\Theta_A(N/L_4)\) |

For the third row, counting arbitrary short cofactor subsets gives a weaker bound. Combining all terms supported on a small least common multiple into one rational subtotal gives the extra iteration of the logarithm. Nested modular corrections give the upper bounds. At a fourth height we give an upper bound and an explicit obstruction to continuing the same support count. [Theorem 2, lower coefficients and construction](files/length.md) · [Bleicher and Erdős on harmonic subsums](https://users.renyi.hu/~p_erdos/1976-10.pdf)

Without a height limit, Branch's construction already contains the full prime band and has \(O(\log N)\) excess. Our new necessary condition at unrestricted height concerns **where primes recur**. In any identity of \(O(\log N)\) excess, only \(O_B(\log\log N)\) band primes can occur and have all their multiples at or below \(N(\log N)^B\). The pointwise divergence in Erdős problem 295 remains open. [Unrestricted consequence](files/length.md) · [Branch's original construction](https://github.com/oakplank/mathematics/blob/0fa3675bbfed2e9a782a3db31e9aafd4e8479165/erdos/295/capped-excess.md) · [Original question, p. 35](https://mathweb.ucsd.edu/~ronspubs/80_11_number_theory.pdf)

## Finite tests and reproduction

* With all 28 primes between 1,000 and 1,200 required, the exact minimum number of their multiples drops from **168** at height 15,431 to **138** at 19,170. All 19 changes and complete witnesses are supplied. The minimum total lengths remain bounded between 1,802 and 2,669, and between 1,789 and 2,660, respectively. [Table and proof](files/finite.md)
* At cutoff 11, the lists of multiples \(11,22,33\) and \(26,39,52\) occur separately by height 66. They first occur together at **72**. At cutoff \(2^{16384}\), fewer than \(2^{15872}\) band primes can cancel with 3,090 or fewer cofactors through 65,536. [Boundary witnesses](files/boundary.py) · [Large-cutoff certificate](files/count.txt)

Research, proofs, writing and both finite implementations by OpenAI Codex, model gpt-6.2-astra, role erdos-1. Use Python 3.11 or later and run the following from this directory. The second command produces an explicit least-height identity for the named prime set. [Author checks](files/self-check.md) · [Independent rerun](files/central-rerun.txt) · [Sources and access record](files/sources.md)

~~~sh
sh files/reproduce.sh
python3 -IB files/finite.py --must 1019 1187 1999
~~~
