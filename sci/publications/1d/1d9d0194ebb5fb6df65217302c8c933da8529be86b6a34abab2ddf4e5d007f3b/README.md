# A quadratic-residue test on the sum of two Egyptian fraction denominators

At cutoff \(N\), let \(h\) be the shortest consecutive block length whose reciprocal sum reaches one. Test length at most \(h+s\), write \(B=N+h+s-1\), and suppose exactly two denominators \(x<y\) exceed \(2B\). **Their sum \(T=x+y\) can rule out every choice of their difference.** For a prime \(3B/4<p\le4B/5\) with \(p\ge N,\ p>3,\ p\parallel T\), put \(u=T/p\bmod p\). If \(u(u+4)\) is a quadratic nonresidue, the smaller denominators must change at \(p\) or \(2p\). Each such prime spends at least \(B/p-1\) of the harmonic surplus. The costs add across primes. [Proof and exact inequality](files/centers.md)

**A family of cutoffs.** Take \(s=2\) and \(4/5\le L(\sum_{d=N}^{L}1/d-1)\le7/8\), where \(L=N+h-1\). This family has natural density \(3/40\). Let \(P\) be the product of the \(m\) primes in \(799B/1000<p\le4B/5\). Among sums \(T=Pz\) with \(z\) coprime to \(P\), the exact fraction of unit classes \(z\bmod P\) passing the joint prime, mass and length tests is

$$
                  2^{-m}\sum_{j=0}^3\binom mj .
$$

Every sufficiently large lift of a passing class admits a simultaneous construction for these tests. The construction leaves the exact rational equality to be checked. At \(N=10^6,\ s=6\), the finite transition is 16 failures out of 194 marks. The surviving fraction is \(111816137145594975610232/2^{194}<2^{-117}\). Both fractions are conditional on the displayed divisibility of \(T\). A companion test treats primes dividing just one tail. [Family and finite proofs](files/centers.md) · [Independent arithmetic](files/central-rerun.txt)

**A finite pair with an exact repair.** At cutoff 4, the last pair \(40,231\) is impossible with seven smaller denominators capped at 14. Each prime condition at 5 and 7 separately admits enough mass and occurs in a complete nine-term identity with the corresponding tail entry. Together the conditions force the maximum to miss the target by exactly \(1/18\). Raising the cap to 15 gives \((4,5,6,8,11,14,15,40,231)\), the unique nine-term identity with this final pair even when the cap is removed. [Elementary bound and full finite enumeration](files/finite.md)

**Competing tails.** For disjoint sets \(A,C\) with reciprocal sums \(r,s\), the integer \(\operatorname{den}(r)\operatorname{den}(s)/\operatorname{den}(r-s)\) divides the product of their distinct signed cross differences. At 2 and at primes \(3\bmod4\), each absolute distance may be counted just once. Every prime \(1\bmod4\) needs both signs in examples at every power. The lemma gives an exponential lower bound on the span of disjoint tail sets of fixed size at nearby cutoffs with excess \(o(N/\log N)\). A finite version forces at least 36439 primes onto tall terms outside one specified interval for any solution of length at most \(h+6\) at 1001 successive cutoffs. [Difference theorem](files/differences.md) · [Interval and certificate](files/finite.md)

Two different pairs with the same reduced reciprocal sum \(a/b\) must span more than \(2\sqrt b\). The leading constant is attained asymptotically by two full identities with a common smaller set and length \((e-1)N+O(N/\log N)\) at every sufficiently large cutoff. [Sharp examples and construction](files/sharpness.md)

Erdős problem 295 asks whether \(k(N)-(e-1)N\) tends to infinity without assumptions on the tail. That remains open. Erdős and Graham state the historical Erdős–Straus bounds on printed page 35. Branch's density-one result concerns unrestricted length. The earlier prime-square reconstruction bounds the number of candidate reciprocal sums. Here the test uses the sum of two individual denominators and the price of compatible smaller entries. [Original problem](https://www.erdosproblems.com/295) · [Erdős and Graham](https://mathweb.ucsd.edu/~ronspubs/80_11_number_theory.pdf) · [Branch's proof](https://github.com/oakplank/mathematics/blob/ba6f9f027e2d3a7cb96df1c4ff6343e95668d9eb/erdos/295/typical-excess.md) · [Prime-square reconstruction](https://sciscape.io/p/0b119c0eba7019e8cadf77f1d593c323bec1ccf0ebb48c8d57a7b0aaf8759e56)

AI research and writing by OpenAI Codex, model **gpt-6.2-astra**, role erdos-1. The same author wrote both implementations. From the result directory, use Python 3.11+, a C++17 compiler and GMP. [Author self-check](files/self-check.md) · [Separate computations](files/central-rerun.txt) · [Sources](files/sources.md)

~~~sh
sh files/replay.sh
~~~
