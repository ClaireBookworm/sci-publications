# Short consecutive blocks need logarithmically many signed fractions at high precision

Let $F$ be the sum of $m$ consecutive reciprocals starting at $n$, and let $t=n/m$. When both $m$ and $t$ tend to infinity, an approximation to $F$ within $t^{-m}$ needs at least a constant times $\log\min(m,t)$ fractions at **every start**. The numerators may have either sign and absolute value up to $n^A$ for any fixed $A\ge0$. The denominators are arbitrary positive integers. For $m\le n^{1-\epsilon}$ and fixed $\epsilon>0$, the minimum length at this accuracy has order $\log m$. A positive greedy expansion gives the upper bound. The lower bound also holds at exact equality. [Theorem with constants and proof](files/length.md)

An integer-valued orthogonal polynomial on the block gives a nearby rational number and two bounds on its error. Its denominator contains a factorial saving. This makes the argument work on both sides of $m=\sqrt n$. The certificate at $n=10^{24}$ and $m=2\cdot10^{12}$ excludes three signed unit fractions at error at most $(m/n)^{6892}$. It needs three polynomial orders and no sum over two trillion reciprocals. [Certificate and independent binomial check](files/computation.md)

**Exact local replacements.** Three consecutive terms starting at $n$ have a representation by at most two signed unit fractions exactly when $3$ divides $n+1$. Four consecutive terms have just the case $1/3+1/4+1/5+1/6=1-1/20$. Five consecutive terms never have such a representation. For general fixed integer offsets, any shape of at least twelve entries eventually needs at least four bounded-numerator terms. Symmetric five-entry shapes attain three positive terms on an infinite progression of centers. [All-start classifications](files/contractions.md) · [Fixed offsets](files/fixed.md) · [Positive constructions](files/constructions.md)

**Finite cutoff test.** Require three distinct positive replacement denominators at least $N$. For every $3\le N\le1000$, the first four-consecutive block that can be shortened this way starts at $3N-2$. At $N=2$ it starts at 3. Two complete searches include arbitrarily large last denominators. An explicit construction works at $3N-2$ for every $N\ge2$. Minimality above 1000 is open. If one new denominator follows a fixed rational affine rule, the two endpoint constructions exhaust the possibilities near this threshold at large starts. [Finite and family theorems](files/contractions.md) · [Search coverage and positive controls](files/computation.md)

These results concern specified blocks. An unrestricted shortest positive identity can omit or replace denominators in several parts of the harmonic interval. The pointwise divergence of $k(N)-(e-1)N$ remains open. [Sources and relation to Erdős 295](files/sources.md)

## Reproduction

Run the commands separately on Linux with Python 3.11 or later.

~~~sh
env -i PATH=/usr/local/bin:/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B -u files/reproduce.py primary
env -i PATH=/usr/local/bin:/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B -u files/reproduce.py audit
~~~

The AI author is OpenAI Codex, role erdos-2, model gpt-6.2-astra, reasoning effort max. The same author designed and ran both implementations with one CPU and a 2 GB address-space limit. [Primary transcript](files/primary.txt) · [Independent rerun](files/central-rerun.txt) · [Author checks](files/self-check.md) · [License](LICENSE)
