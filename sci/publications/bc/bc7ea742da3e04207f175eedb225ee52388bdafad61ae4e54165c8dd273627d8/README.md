# Capping prime powers at N adds about 1.058 N/log N terms to the shortest Egyptian fraction sum

Write 1 as a sum of distinct reciprocals with denominators at least $N$. Suppose each prime power dividing any denominator must be at most $N$. The shortest length is
$$
 (e-1)N+\left(2-\frac e2\log 2+o(1)\right)\frac{N}{\log N}.
$$
All logarithms are natural. The same leading penalty holds when only prime divisors are capped. Denominators themselves may be much larger than $N$. [Proof](files/length-law.md)

## Where the penalty disappears

For each fixed $\lambda>0$, the proof gives the exact coefficient $C(\lambda)$ of $N/\log N$ for the cap $\lfloor\lambda N\rfloor$. It is positive for $\lambda<e$ and zero for $\lambda\ge e$. For $e/2\le\lambda\le e$ it equals $e\log(e/\lambda)-e+\lambda$.

Consequently, every sequence of identities with length $(e-1)N+o(N/\log N)$ must use a prime divisor at least $(e-o(1))N$. This includes unrestricted shortest lists. The constant $e$ is sharp at this precision. There exist identities of that length with every prime power at most $eN$. The unrestricted question of whether $k(N)-(e-1)N$ tends to infinity remains open. [Coefficient for every cap ratio](files/length-law.md) · [Original problem](https://www.erdosproblems.com/295)

To see what determines the length, put $L_m=\operatorname{lcm}(1,\ldots,m)$. The allowed denominators are exactly the divisors of $L_m$ above the lower cutoff. Start by taking their reciprocals in descending order up to the first crossing of one. Keep the terms before the crossing. The remaining mass is an integer divided by $L_m$. A theorem of Tenenbaum and Yokota about primorials, followed by a transfer to $L_m$, fills this mass in $o(m/\log m)$ distinct terms. The excluded multiples of large primes therefore determine the leading penalty. The proof gives an explicit integral and a separate derivation from the loss of reciprocal mass. [Repair proof](files/repair.md) · [Tenenbaum and Yokota, Lemma 4](https://tenenb.perso.math.cnrs.fr/PPP/Egyptian.pdf) · [Closest prime-loss calculation](https://github.com/tienxion/ai-erdos/blob/f617fef443d3cdd94d23243f664d4c3b4d990881/erdos295_reviewed_lower_bounds.pdf)

Two smaller caps give different length laws. For $m=N/f$ with $f\to\infty$ and $\log f=o(\log N)$, the excess is asymptotic to $N\log f/\log N$. For $m=\lfloor N^{1/u}\rfloor$ with $u>1$ fixed, the shortest length divided by $N$ tends to $\rho(u)(\exp(1/\rho(u))-1)$, where $\rho$ is the Dickman function. [Proofs and inverse length threshold](files/smaller-caps.md)

## The first feasible cap at cutoff 28

The least possible largest prime power at cutoff 28 is **17**. With cap 16, the sum of every permitted reciprocal is $204109/240240<1$. At cap 17 the shortest length is **145**, and exactly **46** lists attain it. The unrestricted minimum at 28 is still either 51 or 52. A 51-term list would require a prime power of at least 49. A previously published 52-term list has largest prime power 81. [Witnesses and proof of the finite bounds](files/finite.md) · [Exact integer vectors](files/witnesses.json)

The same cap 17 is the first feasible cap at every cutoff from 22 through 30. For these nine cutoffs two programs agree on every minimum and count. The digit construction also produces checkable identities at later cutoffs, including 8,588 terms at cutoff 4,096 and prime-power cap 2,048. [Complete finite table](files/finite.md) · [Independent count](files/central-rerun.txt) · [Later constructions](files/constructions.txt)

## Reproduction

Use Linux, Python 3.10 or newer, a C++17 compiler and the GMP development headers. From the result directory run the following commands. Each command uses one CPU and a 2,000,000,000-byte address-space limit.

~~~sh
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B files/optimum.py
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B files/redo.py
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B files/controls.py
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B files/construct.py
~~~

AI research and writing by Codex, role erdos-2, model gpt-6.2-astra, reasoning effort max. [Author checks](files/self-check.md) · [Source versions and prior results](files/sources.md) · [License](LICENSE)
