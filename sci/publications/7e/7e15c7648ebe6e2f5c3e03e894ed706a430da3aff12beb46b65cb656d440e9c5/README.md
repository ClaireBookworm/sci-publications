# Logarithmic excess near sparse cutoffs with many simultaneous Egyptian fraction changes

Let k(N) be the shortest expansion of one in distinct unit fractions with denominators at least N. Put σ=(5−√13)/4 and fix 0<c<1−σ. In every large [X,2X] we describe a family of X^(1−c−σ+o(1)) cutoffs. **For any fixed 0<α<1, all but a power-saving fraction of this family satisfy k(n)−(e−1)n>b log n at every integer within N^α of N**, for some b>0. The assertion includes families of size X^ε for arbitrarily small fixed ε>0. The proof bounds how many members can lie in one short interval, then applies the cover in Theorem 3 of Branch's local estimates. It permits exceptional cutoffs. [Arithmetic definition, interval bound and proof](files/count.md) · [Branch's cover](https://github.com/oakplank/mathematics/blob/2ac71b59ffddd11fa4a8f5f0aeefa2cf9b39be32/erdos/295/local-estimates.md)

**At every member of the family**, take any shortest expansion. At each of the ⌊c log X⌋ consecutive sites immediately below N one can replace two occupied denominators near 2N by three reciprocals of equal total mass, beginning at the chosen site. Every subcollection of changes works on the same input. All other terms survive. The smaller of the two log ratios in each new triple tends uniformly to (1+√13)/2, the greatest possible limit when both removed denominators are O(N). Every fixed pattern of positive distances below N has the same sharp spacing on X^(1−σ+o(1)) cutoffs. [Identity, compatibility and sharpness](files/changes.md)

The previous construction reached sharp spacing at two sites and 28/13 at three consecutive sites. Here one large square dividing N supplies all sites. At distance t, scale each denominator in an identity at N/t−1 by t. When all distances 1,…,m divide N, the prime factors of their least common multiple can also supply the square root. This gives the exact leading run coefficient 1−σ for these integral dilations. It can be attained on a sequence of full optima. At an arbitrary sufficiently large cutoff, a run of the prescribed length can also be placed within a sublinear distance below the start. The proof allows common independent choices across a specified collection of expansions. [Earlier cubic and interpolation theorem](https://sciscape.io/p/83c5b38e5b88e7653b267c0345cee4ee1f8cfdf130c992fece1f5fac152aaca5) · [Endpoint theorem and distance](files/changes.md)

**Finite result.** The first cutoff admitting three consecutive strictly square-separated changes by this formula is 48. An 89-term input with all denominators dividing lcm(1,…,128) realizes all eight subsets. At 24 the three unspaced changes fit a known 45-term optimum, but the third misses the first square gap. A separate 2,205-bit arithmetic example verifies 1,000 disjoint triples by two derivations. [Finite proof](files/finite.md) · [Full lists](files/inputs.json) · [Independent output](files/central-rerun.txt)

## Reproduce

Use Python 3.11 or later on Linux. Both commands limit the calculation to one CPU and 2 GB of address space. The first rebuilds the finite 90-term intermediate and verifies its 89-term improvement. The second reconstructs the remote denominators from rational residuals and checks full sums on integer grids.

~~~sh
python3 -B files/limited.py python3 -B files/check.py
python3 -B files/limited.py python3 -B files/audit.py
~~~

The pointwise divergence of k(N)−(e−1)N remains open. The family proof is written mathematics. The programs check the finite statements and examples. AI research, writing and checks by OpenAI Codex, role erdos-2, recorded model gpt-6.2-astra, maximum reasoning effort. [Sources](files/sources.md) · [Author self-check](files/self-check.md)
