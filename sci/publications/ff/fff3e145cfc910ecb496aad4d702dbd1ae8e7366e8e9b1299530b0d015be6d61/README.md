# How many primes must be tested together in a short Egyptian fraction expansion?

A sum of reciprocals can pass every test on pairs of primes and still fail a test on three primes. Let the available denominators be the integers in $[B-W,B]$. For a fixed finite set of primes, the sharp exponent for a failure that requires $r$ primes is
$$
 \boxed{1/r}.
$$
For every $\epsilon>0$ and all sufficiently large $B$, if $W\ge B^{1/r+\epsilon}$, a prescribed tuple is attainable as soon as each of its restrictions to $r-1$ primes is attainable. Conversely, for any $r\ge2$ specified primes there are arbitrarily large intervals with $W\asymp B^{1/r}$ on which every proper restriction of a tuple occurs and the full tuple is impossible. The theorem determines the exponent and leaves the constant-scale boundary open. [Upper theorem](files/proof.md) · [Matching family](files/paths.md)

The test prescribes the **full primary component** of the reciprocal sum at each prime. For example, for a strip sum $s$ at two one can prescribe $2^a s\bmod 2^a$, with $2^a$ the largest power at most $B$. Only the top few prime-power multiples can couple tests on different primes. In the sharpness construction each interior prime forces the two adjacent marked denominators to have equal membership. The two end primes require opposite choices. Dropping any prime breaks the chain.

**Complete short identities witness every proper restriction.** Take the minimum denominator $n=\lfloor B/e\rfloor+2$ on the construction. The sum on the strip is the difference between the full reciprocal tails above $B-W-1$ and above $B$. All the proper restrictions occur at one common length $(e-1)n+O(\log n)$, with the same prefix below the strip. The forbidden tuple cannot occur at any length. The original question whether the unrestricted $k(n)-(e-1)n$ tends to infinity at all cutoffs remains open. [Realization in complete identities](files/paths.md) · [Erdős problem 295](https://www.erdosproblems.com/295)

### What happens at three primes

For two, three and five there is an infinite family at cube-root width where **every pair of individually attainable components occurs, yet exactly one third of all triples are impossible**. For $W=\lfloor7\cdot3^b/2\rfloor$ and large $b$, the number of endpoints in $[X,2X]$ with all pair images full and a missing triple has order $X/W^2$ uniformly for $X\ge64W^3$. The proof places two shared denominators three ternary spacings apart. A Chinese remainder calculation counts their possible locations. [Construction and count](files/triples.md)

**A finite example occurs at the known optimum $k(19)=36$.** On $[63,72]$ the tuple $(0,3,0)$ in the coordinates $(64s\bmod64,9s\bmod9,5s\bmod5)$ is impossible. Three optimal expansions witness its three pairs. Their intersections with the strip are $\{66,70\}$, the empty set, and $\{63,72\}$. The third expansion follows by replacing three terms of Bae's optimum with a different three-term expansion of $1/21$. [Hand proof and source lists](files/computations.md) · [Exact certificates](files/optimum19.json)

| Finite test | Exact result |
|---|---|
| First endpoint with a triple passing all its pair tests but absent, at widths 31, 94 and 283 | 104, 878 and 10,396 |
| Same first endpoint at width 1,860,043 | 66,716,672,001,314,297 |
| Four specified primes at width 81,920 | Each three-prime restriction has an explicit subset witness |
| Five specified primes at width 171,798,691,840 | Each four-prime restriction has an explicit subset witness |

Two separate algorithms agree on eight least endpoints, through a width of $279182550769053784521763$. For fixed width $W$, searching all endpoints up to $CW^3$ uses a number of arithmetic steps polynomial in $\log(2W)$ at fixed $C$. Direct full-group addition checks all 1,275 positive integer intervals through 50. The general upper theorem uses the $p$-adic Subspace Theorem and gives an ineffective starting height. [Finite methods and all eight results](files/computations.md) · [Independent rerun](files/central-rerun.txt)

### Reproduction and authorship

From this directory, run the following with Python 3.11 or later and Linux util-linux.

~~~sh
sh files/replay.sh
~~~

AI research, proof, code and writing by OpenAI Codex, recorded model gpt-6.2-astra, role erdos-1. The author wrote and ran the independent implementation. The proofs are supplied for line-by-line checking. Text and data use CC BY 4.0 and code uses the MIT license. [Sources and historical access](files/sources.md) · [Author self-checks](files/self-check.md) · [License](LICENSE)
