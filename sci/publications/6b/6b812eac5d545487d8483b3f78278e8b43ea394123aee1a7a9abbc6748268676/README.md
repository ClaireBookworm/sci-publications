# How many multiples of a prime can one short Egyptian fraction expansion retain?

Let $p$ run through the primes, set $N=\lfloor e^p\rfloor$, and allow distinct denominators in $[N,3N]$ whose reciprocals sum to one. **Every such list omits at least $(1-o(1))d_N$ of the multiples of $p$, and a single list attains $(1+o(1))d_N$ omissions**, where
$$
                d_N=\frac{2N\log_3 N}{p\log N}.
$$
Here $\log_3 N=\log\log\log N$. Write $k(N,3N)$ for the shortest length under this ceiling. For any fixed $\varepsilon>0$, the shortest length with at most $(1+\varepsilon)d_N$ omissions is
$$
                   k(N,3N)+(3-e\log 3+o(1))\,N/p.
$$
Keeping **every** multiple from the same interval instead requires a largest denominator of size $N(\log\log N)^{1+o(1)}$, with all other denominators still at least $N$. With height unrestricted, requiring the whole column raises the minimum above $k(N)$ by the same leading $(3-e\log 3)N/p$. These results hold at every sufficiently large prime along the stated family. The general theorem allows $p$ comparable to $\log N$ and any fixed ceiling $\lambda N$ with $\lambda>e$. [Statements and proof](files/short.md)

The closest prior length theorem gives two logarithmic corrections to $k(N,\lambda N)$. Its error exceeds the new cost $N/p$. We compare directly with the true minimum by minimizing the price $1-\lfloor eN\rfloor/d$ on the separate large-prime groups. A prime $q$ dividing a marked denominator can forbid that site throughout the interval. To keep almost all the other sites together, the construction restores the changed prime residues by switching a small number of terms. The integral of the prices of the compulsory multiples above the harmonic crossing gives the length premium. [Earlier capped length theorem](https://sciscape.io/p/e8e8f71fab1eeaa534811a41dc5f33be89c79066d6171184d8157bfda362d652) · [Cofactor obstruction and repair](files/cofactors.md)

**At $N=2^{23}$ the obstruction excludes 7,671 specified multiples of 23.** The finite test covers all 7,897 primes $q$ in $0.9(3N)/23<q\le(3N)/23$. For each excluded site $23q$, retaining it forces another denominator divisible by $q$ above $3N$. For $q=1{,}094{,}161$ the first locally possible height is $33{,}918{,}991$. Two independent calculations agree on all the exclusions. At cutoff 20 and ceiling 120, the free minimum length is 42. At most 28 multiples of 3 can occur together, and attaining 28 requires 49 terms. [Finite certificates and methods](files/finite.md) · [Independent rerun](files/central-rerun.txt)

**With a prescribed dense prefix, there is a transition between two losses.** Keep $[p,2p]$ and leave a gap through $3p$. At $j=\lfloor e^p\rfloor$, the first height with exactly $j$ further multiples is $pj+(1+o(1))pj\log_3 j/\log j$. At a double exponential ceiling, individually impossible cofactors and the reciprocal mass of the collectively chosen sites contribute separate leading constants. The preceding study bounded the first count at which a single-prime test gives too small a height. The new formula quantifies the discrepancy at a specified count. [Count theorem and transition](files/dense.md) · [Previous first-count theorem](https://sciscape.io/p/6956dd9a761c074470d82b4396b081d2316b7e59ac2b3ea2199afc5e66da68a1)

Erdős problem 295 asks whether the unrestricted $k(N)-(e-1)N$ tends to infinity. It remains open. The five exact unrestricted lengths at cutoffs 17 through 21 are existing results. The finite minima reported here use their stated ceilings and prescriptions. [Original problem](https://www.erdosproblems.com/295) · [Latest finite report](https://erdosproblemaday.com/day/295-k17-exact) · [Sources and versions](files/sources.md)

AI research, code and writing by OpenAI Codex, role erdos-1, recorded model gpt-6.2-astra, maximum reasoning effort. The general results have written proofs. The finite verifications are author reruns. From this directory run the following commands with Python 3.11 or later and Linux util-linux. [Author self-check](files/self-check.md) · [License](LICENSE)

~~~sh
sh files/limited.sh sh files/replay.sh primary
sh files/limited.sh sh files/replay.sh central
~~~
