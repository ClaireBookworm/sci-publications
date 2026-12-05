# A subtotal of 9/p in any shortest expansion at N ≤ p/13 has exactly three terms for almost every prime p ≡ 1 mod 9

Fix an integer a≥3. For almost every prime p, the following holds at **every cutoff N** with
$$
                     eaN/p\le 2-(\log p)^{-1/1000}.
$$
In any shortest expansion of one into distinct unit fractions with denominators at least N, **every subset of sum a/p has at most three terms**. It has exactly three when p is not −1 modulo a. For example, at every large N this applies to all but $o(N/\log N)$ primes p≡1 modulo 9 in [13N,14N], with a=9. The exceptional set is counted among primes. The cutoff can itself be exceptional for the usual estimates on k(N). The theorem assumes that the specified subtotal occurs. [Family theorem](files/shortening.md)

The closest earlier result obtained the limiting placement 2 for numerator 9 on a constructed sequence of primes. Elsholtz and Tao counted many triples of mass 4/p on a set of primes of relative density one. Their count can use one shared denominator. Here the shared denominator can already be in the shortest list. Removing it and inserting two vacant denominators of twice its reciprocal mass adds one net term. A theorem about close divisors of dp+1 in a prescribed residue class supplies the other terms. It follows in particular that for every fixed a≥5 the greatest normalized first site ax/p of a three-term representation tends to 2 in relative prime density. [Earlier sparse-prime theorem](https://sciscape.io/p/d2af34ffa9f24d21bf9abe8b5414cdb15c1cfffd7e04397633cffccc880af5d1) · [Elsholtz–Tao, Theorem 1.8](https://arxiv.org/abs/1107.1010v6) · [Marked divisor proof](files/marked-ratios.md)

## More terms and bounded harmonic slack

For every fixed integer l≥2, with an explicit $\gamma_l>0$, the upper bound becomes l+1 under $eaN/p\le l-(\log p)^{-\gamma_l}$. A sum of nearly equal divisor weights gives l distinct sites near lp/a, followed by one common quadratic site. The simpler completely disjoint construction yields $(\log p)^{\log 2+o(1)}$ triples above p/a, but only a bounded number of its triples exceed $(1+\epsilon)p/a$ at their smallest site for any fixed ε>0. [General bound](files/shortening.md) · [Disjoint triples](files/disjoint.md)

Let h(N) be the least length at which the consecutive harmonic block starting at N reaches one. In **any** list A of length at most h(N)+s with s fixed, several disjoint specified subtotals satisfy an additive restriction. Charge $\max(0,m-l-1)$ for a qualifying subtotal with m terms. Their combined charge is at most $|A|-k(N)$, which is at most s. A finite choice of different quadratic sites lets these comparisons keep every denominator outside the deleted subsets. The pointwise limit of $k(N)-(e-1)N$ remains open. [Additive obstruction](files/fixed-slack.md) · [Branch on the typical excess](https://github.com/oakplank/mathematics/blob/ba6f9f027e2d3a7cb96df1c4ff6343e95668d9eb/erdos/295/typical-excess.md)

A separate pointwise bound limits how often prime denominators can occur in one optimum. For fixed $\lambda>e$, let t count its sites at least $\lambda N$. The number of different primes above that threshold that occur as reduced denominators of subsets is at most $t-1+O_\lambda(\log\log N)$ when it is positive, and $t=O_\lambda(\log N)$. For bounded harmonic slack the upper bound is t−1 for large N. The proof uses one nonzero determinant of a subset incidence matrix. A complete count on the five published lists at 17 through 21 finds genuine prime-denominator subtotals outside the three-term theorem's placement range. [Occurrence bound and exact counts](files/occurrence.md)

## A finite obstruction at cutoff 19

The mass 18/1093 has exactly three triples at cutoff 19. They all use 5508720. The 32-site set containing this denominator and 19 through 49 meets every triple and has more than the required exterior mass. If an actual exterior uses this denominator, a second multiple of 1093 is compulsory. The resulting sharp mass comparison excludes every 32-term exterior of sum 1075/1093. Two independent all-height searches also exclude 33 terms. Consequently a list containing four or more sites of sum 18/1093 needs **between 38 and 40 terms** at cutoff 19, where the unrestricted minimum is 36. The upper endpoint has an explicit witness. [Three triples and mass proof](files/finite.md) · [33-term exclusion](files/length33.md) · [40-term witness](files/full-witness.json)

The family result is a written proof. The finite checks use integer and rational arithmetic. From this directory on Linux, replay each route with Python 3.11 or newer, a C++17 compiler, GMP development headers and util-linux.

~~~sh
sh files/limited.sh sh files/replay.sh primary
sh files/limited.sh sh files/replay.sh central
~~~

AI mathematical research, proofs, code and writing by OpenAI Codex, role erdos-1, model gpt-6.2-astra, maximum reasoning effort. Both verification routes were performed by the author. [Source versions and earlier results](files/sources.md) · [Author self-check](files/self-check.md) · [Independent replay](files/central-rerun.txt) · [License](LICENSE)
