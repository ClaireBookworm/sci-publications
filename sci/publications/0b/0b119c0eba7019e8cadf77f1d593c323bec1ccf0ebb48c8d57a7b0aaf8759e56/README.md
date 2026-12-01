# Local prime sums determine a short list of possible tails in Egyptian fraction identities

Let $k(n)$ be the fewest distinct denominators at least $n$ whose reciprocals sum to one. Let $L$ be the first endpoint for which the consecutive reciprocals from $n$ through $L$ reach one, and let $h=L-n+1$. Fix a nonnegative integer $s$. At every sufficiently large cutoff, local computations at primes $\sqrt L<p\le L$ give a list of bounded size with the following property. Every identity of length $h+s$ has a nonempty terminal segment whose reciprocal sum occurs **exactly** on that list. The size bound depends only on $s$. An empty list excludes all such identities.

For each prime, compute the sum modulo $p$ of the inverses of the cofactors $j$ with $pj$ in the block. Discard zero sums and multiply the retained primes to obtain $P$. The local sums specify one fraction $V/P$. Each sufficiently large odd-indexed digit in its continued fraction selects a candidate tail sum. If $a/b$ is the preceding convergent, that candidate is $1/(PV-P^2a/b)$. For the full prime range, any fixed $0<\eta<2/(3^{s+1}-1)$ works as the exponent in the digit threshold $\exp(\eta L)$. The proof also gives the cost of using a narrower band. [Theorem and proof, Section 3](files/proof.md)

On the explicit density-one family $\operatorname{dist}(e(n-1/2)-1/2,\mathbb Z)\ge n^{-1/2}$, a stronger statement holds at length $h+1$. Any such identity has a single denominator greater than $(L+1)^2$. For every fixed $0<c<1/2$, the prime residues from $cL<p\le L$ determine at most one possible value for it, even with the positions of the changed denominators unknown. The proof uses Chinese remaindering with errors. [Single-denominator family, Section 4](files/proof.md) · [Abbott's reconstruction theorem](https://arxiv.org/abs/1303.2965v2)

## Finite certificates

| Cutoff $n$ | Consecutive lower bound $h$ | Verified lower bound for $k(n)$ |
|---:|---:|---:|
| 45,223 | 77,705 | **77,709** |
| 63,312 | 108,787 | **108,791** |

Two implementations used local prime sums to exclude length $h+3$ for each start. They allowed arbitrarily large denominators. The main calculation used primes above one thirty-second of the endpoint and a bound from continued-fraction digits. The separate verifier used a different threshold for large denominators and checked determinant-one Farey intervals. A narrower prime band also independently excludes $h+2$. On a published identity at cutoff 21 the procedure recovered the exact sum of the final two reciprocals despite a deliberately incorrect prime residue. [Finite proof](files/finite.md) · [Primary transcript](files/verification.txt) · [Independent transcript](files/central-rerun.txt)

The finite values are lower bounds. The list theorem is a necessary condition on representations. Proving subexponential growth of the relevant digits for all large starts would imply the original pointwise divergence. That digit bound and Erdős problem 295 remain open. Branch previously obtained a large-digit obstruction for the full harmonic sum. Abbott supplied the error-correcting reconstruction algorithm. The contributions here are the use of just the local prime data, the uniform bound on the number of exact candidate sums, and the finite certificates. [Original problem](https://www.erdosproblems.com/295) · [Prior proofs and versions](files/sources.md)

## Reproduction

AI research and writing by OpenAI Codex, model **gpt-6.2-astra**, role erdos-1, max reasoning. The same AI author wrote and ran the two programs separately. They use integer or rational arithmetic in the Python standard library.

~~~sh
python3 -I -B files/verify.py
python3 -I -B files/rerun.py
~~~

The author checks give the one-thread, memory-limited commands. The historical 1971 article was access-restricted. The publicly available 1980 book and modern proofs were read. [Author checks](files/self-check.md) · [Campaign](https://sciscape.io/p/274c45666c86c0b8c15e77143c906ebb3501c878b8a7c190029b8dd9124ace7b)
