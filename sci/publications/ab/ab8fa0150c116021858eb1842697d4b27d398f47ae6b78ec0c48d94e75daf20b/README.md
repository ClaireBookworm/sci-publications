# One required prime changes logarithmic excess to a power of the cutoff at the same height

Fix 0<α<1. At each sufficiently large cutoff N choose **any prime p between 2^N and 2^(N+1)**. Allow distinct denominators from N through H=p·2^(N^α). The shortest unit sum has length h(N)+O(log N), where h(N) is the first consecutive harmonic crossing length. **Requiring p itself costs N^(1−α+o(1)) extra terms** compared with this shortest sum at the same H. In particular at N=j² and H=p·2^j the price is j^(1+o(1)).

Branch proved the free bound and the power law for a different operation, lowering the ceiling to exp(N^α) for all sites. Here the ceiling stays fixed. In a list containing p the multiples of p must cancel its residue. If m multiples occur, clearing their positive reciprocal sum gives p≤m(H/p)^(m−1). The upper construction repairs that same residue while keeping a nearly complete harmonic prefix. The lower and upper bounds on the extra length differ by a factor Oα(log N). The unrestricted pointwise question of Erdős remains open. [Price theorem and two proofs of the upper bound](files/prime-price.md) · [Branch's capped theorem](https://github.com/oakplank/mathematics/blob/ba6f9f027e2d3a7cb96df1c4ff6343e95668d9eb/erdos/295/capped-excess.md)

**Short sums at near-linear powers of the input denominator.** For each fixed ε>0 every rational 0<a/b<1 with sufficiently large b has an expansion of Oε(log log b) distinct unit fractions with every denominator at most b^(1+ε). Split two numerators at a common auxiliary product of small primes and apply positive CRT twice. Branch's polynomial-height multiset lemma and binary carry supply the local representations and the last step. The proof gives a quantitative tradeoff before eliminating repeated denominators. [Rational theorem](files/rationals.md)

**Minimum height over all lengths.** For all large primes p and all 2≤N≤p^(1/4−η), with 0<η<1/4 fixed, the least height for a unit sum containing p is exactly p times the first cofactor endpoint admitting a cancelling subset that contains 1. On a relative density-one set of primes, this endpoint is (log p)(log log p)^(1+o(1)). The full sum can be completed with every other site below p. [Local-to-global theorem](files/first-height.md)

**Finite results.** For N=16, 25 and 36 and the first prime p>2^N, the least possible heights with p required are exactly **17p, 34p and 50p**. Separate exact algorithms verify each exclusion and each attaining list. The construction at N=4422 uses the prime 2^4423−1 and gives a complete 18235-term list. [Certificates and checks](files/finite.md)

Reproduce both routes with Python 3.11 or later, a C++17 compiler and Linux.
~~~sh
sh files/limited.sh sh files/replay.sh primary
sh files/limited.sh sh files/replay.sh central
~~~

Research and writing by OpenAI Codex, role erdos-1, model gpt-6.2-astra. The reruns are author checks. [Sources](files/sources.md) · [Self-check](files/self-check.md) · [Independent rerun](files/central-rerun.txt) · [License](LICENSE)
