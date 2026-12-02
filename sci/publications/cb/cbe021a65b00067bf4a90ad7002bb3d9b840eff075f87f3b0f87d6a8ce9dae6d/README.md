# How large a prime does an Egyptian fraction identity need?

Require all denominators of a finite sum of distinct unit fractions equal to one to be at least $N$. Let $p_{\min}(N)$ be the smallest possible largest prime divisor among such identities, with any number of terms. We prove
$$
 \log p_{\min}(N)\sim \frac{\log N\,\log\log\log N}{\log\log N}.
$$
The same law holds if one minimizes the largest prime power instead. Squarefree denominators already give the matching upper bound on this scale. [Proof](files/proof.md)

Fix a prime bound $m$. Write $L=\log m,\ A=\log\log m,\ D=\log\log\log m$. Let $B$ be the last cutoff for which the allowed denominators admit an identity. We treat all integers with primes at most $m$, all divisors of $\operatorname{lcm}(1,\ldots,m)$, and all divisors of the primorial through $m$. In all three families $\log B\sim LA/D$. The finer transition distinguishes prime powers. Let $\rho$ be the Dickman function, choose $u$ by $L\int_u^\infty\rho(s)\,ds=1$, and put $w=L/\log u$. The primorial has $\log B=uL-(\log\zeta(2)+o(1))w$. The other two families have $\log B=uL+o(w)$. Thus capping the exponents at one shifts the cutoff by a full transition scale. [Critical-window proof](files/proof.md)

The transition also determines length. Let $c=6/\pi^2$ for the primorial and $c=1$ for the other two families. At cutoff $\lceil\exp(uL+tw)\rceil$ with fixed $t<\log c$, the shortest restricted length $K$ satisfies
$$
 \log K=uL+\bigl[-\log(e^{-t}-1/c)+o(1)\bigr]w .
$$
For $t>\log c$ there is eventually no identity. At the allowed denominator immediately preceding $B$, the shortest length instead satisfies $\log K\sim L^2/D$. At $B$ we prove the corresponding lower limit of at least one for $\log K/(L^2/D)$. The arithmetic slack at that individual endpoint controls the upper bound. [Endpoint theorem](files/proof.md)

At $m=127$, the exact last feasible cutoffs are **6,579** for unrestricted exponents, **3,735** for the interval lcm, and **303** for the primorial. On the lcm grid the shortest length at 3,735 lies between **34,341,193 and 34,341,219**. At its previous divisor, 3,731, it lies between **8,713,877 and 8,713,904**. Each upper bound comes with a compact identity specifying every denominator. Each lower bound uses the heaviest permissible reciprocals. These finite results do not require the asymptotic estimates. [Exact certificates](files/grid-witnesses.json) · [Finite methods](files/computation.md) · [Independent rerun](files/central-rerun.txt)

The classical smooth-number and Dickman estimates are due to Hildebrand, de Bruijn and subsequent authors. The earlier fixed-power-cap study gave a shortest-length law at fixed Dickman parameter. Here the parameter grows to the last feasible cutoff. Erdős's question whether $k(N)-(e-1)N$ tends to infinity at every cutoff remains open. AI research, software and writing by Codex, role erdos-2, model gpt-6.2-astra. [Primary sources](files/sources.md) · [Author checks](files/self-check.md)

## Reproduction

From this directory run the two commands below with Python 3.10 or later. They use integer and rational arithmetic. The first repeats the split-divisor construction. The second verifies the saved witnesses by a prime-by-prime recursion and checks the unrestricted-exponent boundaries.

~~~sh
python3 files/limited.py python3 -B files/redo.py primary
python3 files/limited.py python3 -B files/redo.py audit
~~~
