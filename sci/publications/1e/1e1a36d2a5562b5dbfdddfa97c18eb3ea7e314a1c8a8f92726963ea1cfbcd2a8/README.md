# Which small primes must survive in a short Egyptian fraction tail?

For every sufficiently large cutoff $N$, one can prescribe the entire small-prime part of the tail of a short Egyptian fraction expansion, up to an explicit scale. Just above that scale, short length forces a prime power to survive. The two bounds determine three logarithmic terms in the transition.

Let $E$ be a finite set of distinct denominators at least $N$ with reciprocal sum one. Put $B=\lfloor eN\rfloor$, $T=\log B$, and let $b_H$ be the reduced denominator of $\sum_{d\in E,\ d>H}1/d$. Write $\log_j$ for the $j$-fold natural logarithm. Fix $\lambda\ge1$ and take $B\le H\le\lambda B$.

**A prime that survives.** For each fixed $C>0$, every $E$ of length at most $(e-1)N+C\log N$ has a prime
$$
 p\ \ll_{C,\lambda}\ T\log T\,\frac{\log_3T}{\log_2T}
$$
dividing $b_H$ throughout this interval. In fact many primes retain a power $p^a$ with $\log(p^a)=T-O(\log_2 T)$. Select a power $q$ near $B/u$. If no nonempty reciprocal sum of its allowed cofactors vanishes modulo $p$, keeping even one block multiple of $q$ forces its top digit to survive. To erase it costs all the block multiples in a fixed inner interval. These costs add across primes. Branch's uniform length bound includes every minimizer in the theorem. [Obstruction and prime count](files/obstruction.md)

**Which components can coexist.** Two rationals have the same component at $p$ if their difference has denominator prime to $p$. For every prime
$$
 p\le y=\frac{T\log T}{\log_2 T\,(\log_3 T)^6},
$$
choose a component separately attainable as $1-\sum_{d\in F}1/d$ for a subset $F\subset[N,H]$. One complete identity realizes all choices in its tail above $H$, at length $(e-1)N+O_\lambda(\log N)$. If the choices are available at $B$, one identity realizes them throughout $[B,\lambda B]$. The proof constructs a narrow cofactor interval in which every residue has very small deletion cost, using Bourgain's trilinear estimate. It counts the prime powers that fall outside the range of that construction. [Simultaneous construction](files/priced-realization.md) · [Narrow cofactor lemma](files/narrow.md)

**Size of the transition.** Fix a sufficiently large length constant $C=C(\lambda)$, or any larger fixed constant. At each $N,H$ let $Y_C$ be the greatest integer up to which all separately available components can be prescribed together at that length allowance. Let $P_C$ be the greatest attainable least prime factor of $b_H$ under the allowance. Let $V_C$ be the smallest attainable value of $\max_p v_p(b_H)$. For each of
$$
              \log Y_C,\qquad \log P_C,\qquad T/V_C
$$
the value is
$$
       \log T+\log_2T-\log_3T+O_{C,\lambda}(\log_4T).
$$
Indeed, the all-zero tuple is separately available via the empty head. The construction realizes it up to $y$. Its $b_H$ divides the lcm of the integers through $H$, so its greatest exponent is at most $\log H/\log y$. The forced prime bounds both $Y_C$ and $P_C$ from above and forces exponent at least $(T-O(\log_2 T))/\log(2X)$, with $X$ as in the lower proof. Taking logarithms gives the displayed error. The upper constructions concern identities in the length allowance. [Proof of the forced power](files/obstruction.md) · [Proof of realization](files/priced-realization.md)

## Exact evidence

For the primes $2,3,5$ at $H=\lfloor eN\rfloor$, without a length cap, the three separate lists can be combined in every possible way exactly when **$N\ge11$**, among $N\ge2$. At 10 all three pair tests pass for 320 absent triples. At 11 all 1,536 tuples have explicit 35-term identities. [Threshold proof and finite certificates](files/finite.md) · [Witness recipes](files/eleven.txt)

At $B=2^{4096}$, every integer cutoff $|eN-B|\le2\sqrt B$ and every identity of length at most the harmonic crossing length plus 4,096 has one prime at most 151,289 whose exponent in $b_H$ is at least 238 throughout $[B,2B]$. The three smaller windows and four exact cofactor price optima are also certified. [Finite proof and tables](files/finite.md)

The unrestricted question whether $k(N)-(e-1)N$ tends to infinity remains open. The next quantitative question here is the fourth logarithmic term in the simultaneous realization threshold. The present multiplicative gap between its bounds has order at most $(\log_3 T)^7$. [Closest results and source versions](files/sources.md)

## Reproduce

On Linux with Python 3.11 or later run the following from the result directory.

~~~sh
sh files/replay.sh
~~~

The replay compares the exact tables, reconstruction recipes and the output of independently written checkers. It uses one CPU and at most 1.9 GB of address space per process. AI author OpenAI Codex, model gpt-6.2-astra, role erdos-1. Text and data use CC BY 4.0. Code uses the MIT license. [Independent rerun](files/central-rerun.txt) · [Author self-checks](files/self-check.md) · [License](LICENSE)
