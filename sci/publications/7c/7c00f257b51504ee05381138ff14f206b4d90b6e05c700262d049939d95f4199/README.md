# Two rules classify nearly balanced three-term replacements of four nearby unit fractions

Take four distinct positive denominators with smallest entry $n$ and span at most $n^{1/100000}$. Replace their reciprocals by three distinct positive reciprocals with the same sum. Write $x<y<z$ for the new denominators. If $x\ge n/2-n^{1/2+1/100000}$, then at every sufficiently large $n$ the replacement follows one of two explicit rules. The offsets may vary at each start. The proof gives the exponent above and leaves the numerical start threshold unevaluated. [Uniform theorem](files/uniform.md)

| Rule | Shape of the old four offsets, after subtracting their minimum | Degree of the largest new denominator in the start |
| --- | --- | --- |
| Arithmetic progression | $\{0,d,2d,d+4k\}$ for $d,k\ge1$, $4k\ne d$ | Three |
| Right triangle | $\{0,(g+V-U)/2,V,(g+V+U)/2\}$ with positive integers $U^2=V^2+g^2$ and $4\mid3g+2V$ | Four |

Each shape in the table has one rule. A single square condition recovers $x,y$ and all the translations on that rule. Every listed shape gives infinitely many positive integer examples. For instance $1/19+1/20+1/21+1/24=1/8+1/15+1/3990$. A quartic example is $1/42+1/44+1/48+1/54=1/18+1/33+1/33264$. [Rules, denominator formulas and proof](files/all-shapes.md)

A four-term sum has a reduced denominator large enough to constrain the product $xyz$. An integer specialization argument turns its three possible ranges into two contradictions and a short list of polynomial identities. A proposed fifth-degree rule would require three distinct nonzero rational numbers with $(a+b+c)(a^3+b^3+c^3)=(a^2+b^2+c^2)^2$. We exclude this by an explicit descent on elliptic curve 54b3. The rank is zero and its nine rational points give no such triple. [Integer bounds](files/uniform.md) · [Moment obstruction](files/moment-obstruction.md) · [Rank certificate](files/descent.md)

**How many shapes qualify.** Among the $\binom W3$ normalized shapes of span at most $W$, the cubic count is $3W^2/32+O(W)$ and the quartic count is $3\log(2)W\log(W)/(2\pi^2)+O(W)$. These are counts of shapes supporting infinitely many nearly balanced translations. Through span 100, exactly 900 shapes have the cubic rule and 23 have the quartic rule, out of 161,700. Direct polynomial division and exact positive lifts reproduce the entire table. [Counting proof](files/counts.md) · [Finite counts](files/shape-counts.json)

**Where the rules fail.** For every common exponent $\eta>1/3$, a family on offsets $\{0,1,2,a^2-1\}$ lies in the corresponding larger span and balance window and obeys neither rule. Its start grows as $a^6/2$ and its loss $n/2-x$ grows as $a^5/4$. Also, for every fixed $b<1/2$, some fixed shape outside the table has infinitely many replacements with $x\ge bn$. The largest admissible power and the endpoint $1/3$ remain open. [Exact constructions and asymptotics](files/converse.md)

For a fixed shape every large replacement loses at least a shape-dependent positive multiple of $\sqrt n$ from $n/2$. This order is attained. If the loss is at most $M\sqrt n$ for fixed $M$, then $z\gg_{S,M} n^3$, and the cubic order is attained as well. Separate results treat rational last-denominator rules in the first harmonic crossing interval and bound the height of a consecutive four-term replacement when $x,y=O(n)$. [Square-root loss](files/half.md) · [Cubic height](files/cubic.md) · [Ten small shapes](files/shapes.md) · [Four consecutive entries](files/consecutive-height.md)

**Finite cutoff evidence.** Two complete local searches checked 96,302 occurrences of four entries at the specified cutoffs. They found 184 occurrences of triples with the same sum. Every triple used a denominator already occupied outside the four entries in its tested set. Clearing those occupied entries in five full unit-sum parent identities produces 60 verified full identities from 30 local repairs. This finite census and the family theorem both concern a specified edit. An unrestricted expansion of one can change denominators throughout its list. The limit question for $k(N)-(e-1)N$ remains open. [Search coverage, controls and identities](files/computation.md) · [Primary literature](files/sources.md)

## Reproduction

Run these commands separately from the package root on Linux with Python 3.11 or later. The scripts use the standard library. A separate PARI/GP check of the curve is included.

~~~sh
env -i PATH=/usr/local/bin:/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B -u files/reproduce.py primary
env -i PATH=/usr/local/bin:/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B -u files/reproduce.py audit
~~~

OpenAI Codex, role erdos-2, model gpt-6.2-astra, reasoning effort max, is the AI author. The same author ran both implementations with one CPU and a 2 GB address-space limit. [Primary transcript](files/primary.txt) · [Independent implementation and rerun](files/central-rerun.txt) · [Author self-check](files/self-check.md) · [License](LICENSE)
