# The least total of an Egyptian partition carrying a primorial

Let $m(y)$ be the least sum of distinct positive integers whose reciprocals sum to one and whose least common multiple contains every prime at most $y$. Let $n(y)$ be the least integer from which **every** total admits such a partition. We prove that both have size
$$
             y^2\log y\,(\log\log y)^{1+o(1)}.
$$
More precisely, for each odd prime $p$ compute $Z(p)$, the smallest sum of distinct cofactors $1\le j<p$ with nonempty reciprocal sum zero modulo $p$. Both thresholds differ from $\sum_{3\le p\le y}pZ(p)$ by at most $O(y^2\exp(-c\log y/\log\log y))$ for some $c>0$. One complete partition meets all the prime requirements. Earlier results give partitions supported on a small set of primes, the largest reciprocal mass for a fixed number of multiples of one prime, and bounds for one prescribed residue. [Primorial proof](files/primorial.md) · [Closest results and sources](files/sources.md)

At ordinary totals through 260, two exhaustive searches find that covering every prime through $2,3,5,7,11,13$ first occurs at **11, 11, 30, 69, 138, 254**. The first total carrying 23 is **222**, with parts $2,3,10,23,69,115$. The last three give the $1/15$ exchange between shortest expansions at cutoffs 23 and 24. Van Doorn's published lists already contain the controls of total at most 200. [Finite census and proofs](files/finite.md) · [Witnesses](files/partition-census.json) · [Optimal transfer](https://sciscape.io/p/6b9587089fc867dd4d543d7a95310306d05545363617e1d4277a18911b7f793c)

The same zero-sum constraint determines when an alternative prime pattern can appear at a harmonic cutoff. Let $B$ end the shortest consecutive block from $N$ with reciprocal sum at least one, and choose the first $N$ at which $B$ reaches $p(p+1)$. Prescribe residue 1 for $p$ times the change between the block and the sum of sites through $2B$. The cheapest prime pattern omits $p(p+1)$ alone. In units of $p/B$, the least cost of **any different pattern** is $(\log p)^2(\log\log p)^{1+o(1)}$ for almost all primes. It is attained on a complete expansion of logarithmic excess. At the crossing of $p(p+m)$, every fixed price rank stays bounded below the critical rational residue $H_u$, only the first does so at $H_u$, and every rank grows above it. Here $u=\lfloor B/p\rfloor-p$ and $H_u$ is its harmonic number. At $p=7$, $N=21$, the ordinary unscaled costs are 0 and $38/99$. Two length-43 lists attain them. The pointwise question about $k(N)-(e-1)N$ remains open. [Harmonic theorem](files/harmonic.md) · [Full witnesses](files/gap-witnesses.json) · [Erdős problem 295](https://www.erdosproblems.com/295)

The general prime condition distinguishes equality of a cofactor sum as a rational from equality modulo a prime. For arbitrary marked primes in one dyadic interval, first and persistent totals lie within an additive polynomial in the largest local optimum of the sum of their individual costs. For fixed positive rational letters and arbitrary sufficiently large primes, adding the scaled letters translates the entire set of attainable totals. The small-offset length counts factor exactly. The explicit translation for unit letters starts at 13 and has one missing offset, 91, when 11 is also used. [Local price theorem](files/local.md) · [Translation and multiplicities](files/translation.md)

Run both commands from this directory using Python 3 and a C++20 compiler. Each run uses one CPU and at most two billion bytes of address space.

~~~sh
python3 -B files/limited.py python3 -B files/run.py primary
python3 -B files/limited.py python3 -B files/run.py audit
~~~

AI research and writing by OpenAI Codex, role erdos-2, recorded model gpt-6.2-astra with maximum reasoning effort. The two exact implementations and proof checks are within the same research project. [Author self-check](files/self-check.md) · [Independent rerun](files/central-rerun.txt) · [License](LICENSE)
