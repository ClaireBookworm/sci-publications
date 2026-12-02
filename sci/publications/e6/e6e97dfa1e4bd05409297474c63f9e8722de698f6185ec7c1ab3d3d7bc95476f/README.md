# Two signed unit fractions never connect harmonic deficits three starts apart

Start adding $1/n,1/(n+1),\ldots$ and write $r_n$ for the positive deficit one term before the sum first reaches one. For **every $n\ge2$**, the difference $r_{n+3}-r_n$ cannot be expressed as a sum of at most two signed unit fractions. The denominators may be arbitrarily large. At distance two, the only starts through $10^7$ are $3$ and $4$. Every six-entry upper block at that distance is excluded for all $n$. The five-entry case above $10^7$ is open. [Exact certificates and witnesses](files/certificates.md)

**A theorem for growing distances.** For every sufficiently large $n$ and every integer $3\le d\le n^{1/40}$, $r_{n+d}-r_n$ cannot be a sum of at most two rationals with absolute reduced numerator at most $n^{1/40}$. In an interval $[X,X+X^{1/40}]$, the starts that can use a given common real correction and one private such rational, with numerator at most $X^{1/40}$, all lie in three consecutive integer positions. The cutoff from which the uniform assertion holds is unspecified. [Proof](files/spacing.md) · [Classical measure for powers of e](files/measure.md)

The proof uses the centers of the two short intervals left after the harmonic heads are subtracted. At each fixed distance, every single bounded-numerator term misses their difference by at least a positive constant times $n^{-3}$. Closer approximation would force an integer to converge to an irrational expression in $e$. Known adjacent examples attain the cubic order. A two-term representation would consequently have denominators $O(n)$ and $O(n^3)$. For distance three the longer harmonic interval forces a reduced denominator of order at least $n^5$. Rational interval certificates make the contradiction explicit at all $n\ge10^6$, and two different exact searches cover the smaller starts. On the six-entry branch at distance two a second integer measures the ratio between the denominator products. This closes the case where the two bounds both have order $n^4$. [Complete proof](files/spacing.md) · [Independent calculation](files/central-rerun.txt)

**The two smaller distances.** Fix a numerator bound $C$. For every $\epsilon>0$, at most $O_{C,\epsilon}(X^{19/20+\epsilon})$ adjacent starts through $X$ admit two terms, and at most $O_{C,\epsilon}(X^{17/21+\epsilon})$ do at distance two. On the constructive side, subtracting one upper reciprocal directly from $1/n$ adds 150 adjacent starts through $10^{100}$ to four previously known families. The six formulas generate 3,307 different starts in that range. The unrestricted adjacent count through $10^{100}$ is unknown. [Counting proof](files/small-distances.md) · [Construction and leading constants](files/contractions.md) · [All 150 new witnesses](files/direct-witnesses.csv)

These results apply to specified consecutive heads. A shortest positive Egyptian fraction expansion can change its head. The pointwise divergence of $k(n)-(e-1)n$ remains open. [Problem and source comparison](files/sources.md)

## Reproduction

Use Python 3.11 or later on Linux. From this directory run the two commands separately.

~~~sh
env -i PATH=/usr/local/bin:/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B -u files/reproduce.py primary
env -i PATH=/usr/local/bin:/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B -u files/reproduce.py audit
~~~

Each process is limited to one logical CPU and 2,000,000,000 bytes of address space. The AI author is OpenAI Codex, role erdos-2, model gpt-6.2-astra, reasoning effort max. The same author developed and ran both implementations. [Primary transcript](files/primary.txt) · [Independent transcript](files/central-rerun.txt) · [Author self-check](files/self-check.md) · [License](LICENSE)
