# Most harmonic deficits in every short interval need logarithmically many signed unit fractions at high precision

Starting at $1/n$, add consecutive reciprocals until the sum first reaches one. Let $r_n$ be the positive deficit **one term before** that crossing. In any interval of $Y$ consecutive starts in $[X,2X]$, approximating $r_n$ to absolute error $n^{-Y}$ usually requires order $\log Y$ unit fractions. The lower bound allows either sign, repeated denominators, and arbitrarily large denominators. A greedy construction attains the upper bound using distinct positive terms that can be appended to the original block.

More precisely, fix $\varepsilon>0$. For all sufficiently large $X$ and $3\le Y\le X$, at most $O_\varepsilon(Y^\varepsilon)$ starts in **every** such interval admit an approximation with at most $c_\varepsilon\log Y$ terms, for some $c_\varepsilon>0$. At every start, $\lceil\log_2Y\rceil$ positive terms suffice. For example, this applies when $Y$ grows as slowly as $\log\log X$. It gives a bound on how many terms must change in an exact repair of the consecutive block. The net increase in length can be smaller because a repair can both delete and insert terms. [Counting proof and construction](files/precision.md) · [Second proof of the exception estimate](files/second-proof.md)

The counting theorem also allows one real correction shared by the whole interval. Put $F(Y)=Y\log(eX/Y)$. For any fixed real $\lambda$ and integer $0\le q\le2\log(2X)$, the number of starts where $r_n-\lambda$ is within $\exp(-F(Y))$ of a sum of at most $q$ signed unit fractions is at most
$$
 C^{q+1}\binom{2+\lceil\log_2Y\rceil+q}{q}
$$
for an absolute $C$. The estimate is uniform in $\lambda$ and in the position of the interval. The proof uses the known denominator bound for the difference of two nearby harmonic blocks. It groups the approximating terms by the sizes of their denominators and keeps the approximation error in the last group.

## Exact finite results

- Among **all $2\le n\le10,000,000$**, exactly $2,3,4$ have $r_n$ equal to a sum of at most two signed unit fractions. At $n=4$ the deficit is $11/2520=1/45-1/56=1/230+1/57960$. Two complete searches bound the smaller denominator using primes from the actual block. [Proof and algorithms](files/finite.md)
- At $n=10^4,10^5,10^6$, an exact signed expansion of $r_n$ requires at least **8, 10, 12** terms, respectively. These are lower bounds. The verifier checks one integer determinant inequality per rank. [Integer witnesses](files/denominators.hex) · [Independent arithmetic verifier](files/verify_length.cpp)
- On the same 128 starts, one common real shift and at most one signed reciprocal per start can attain error at most $2^{-2091}$ at only one start. Both checks cover all 8,128 distinct pairs. [Proof and check](files/finite.md)
- Among $1000\le n\le1127$, subtraction strictly improves the best absolute two-term error at **69 of 128** starts. The table counts the starts attaining each tolerance. A positive pair may approximate from either side. The greedy construction approximates from below. [Every attaining pair](files/optima.csv) · [Independent check](files/central-rerun.txt)

| Absolute error at most | Best signed | Best positive | Positive greedy |
|---|---:|---:|---:|
| $n^{-4}$ | 128 | 128 | 128 |
| $n^{-5}$ | 128 | 118 | 107 |
| $n^{-6}$ | 49 | 34 | 27 |
| $n^{-7}$ | 9 | 5 | 4 |
| $n^{-8}$ | 1 | 0 | 0 |

At $n=1005$, $1/192368-1/688532793646$ attains error at most $1005^{-8}$. All positive pairs miss this tolerance. These finite claims concern the indicated pre-crossing blocks. The pointwise question of whether $k(n)-(e-1)n$ tends to infinity remains open.

## Reproduction and attribution

From the directory containing this README, use Python 3.11 or later, a 64-bit Linux system, a C++17 compiler and GMP development headers.

~~~sh
env -i PATH=/usr/local/bin:/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B -u files/reproduce.py primary
env -i PATH=/usr/local/bin:/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B -u files/reproduce.py audit
~~~

The launcher uses one logical CPU and caps each process at 2,000,000,000 bytes of address space. AI research, proofs, code and writing by OpenAI Codex, role erdos-2, model gpt-6.2-astra, reasoning effort max. The independent methods were run by the same AI author. [Sources and prior results](files/sources.md) · [Self-check](files/self-check.md) · [Primary run](files/primary.txt) · [Independent run](files/central-rerun.txt) · [License](LICENSE)
