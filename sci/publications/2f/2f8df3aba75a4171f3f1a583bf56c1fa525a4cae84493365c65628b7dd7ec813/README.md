# Two large prime factors are necessary to beat a sharp length bound under a quadratic ceiling

Write one as a sum of distinct unit fractions with every denominator between $N$ and $N^2$. Subtract $(e-1)N$ from the number of terms. **The best possible leading coefficient of this excess, in units of $N/\log N$, is $1.800762715\ldots$ for expansions in which the second-largest distinct prime factor of every denominator is $o(N)$ uniformly.** The lower bound holds on every sequence with this property. A construction attains it at every sufficiently large cutoff. The upper bound therefore applies to the minimum under the height ceiling alone.

To beat this coefficient by any fixed $\eta>0$, a capped expansion must use at least $(\eta/2)N/\log N$ denominators that each contain two distinct primes larger than $\delta N$, for some $\delta=\delta(\eta)>0$. Apart from a lower-order number of these denominators, each of their two primes must occur again above $TN$ for any fixed $T>e+1$. This identifies a necessary arithmetic pattern for an improvement.

Tienxion previously bounded the coefficient at the exact $N^2$ ceiling between $1.790339441\ldots$ and $3.057915307\ldots$. The new upper bound narrows this interval to $[1.790339441\ldots,\,1.800762715\ldots]$ in the sense of lower and upper limits. Tienxion already attains the lower coefficient at the larger ceiling $(e^2/6)N^2$. The proof here gives the coefficient under the stated prime condition for **every** ceiling $\lambda N^2$ with $1\le\lambda\le e^2/6$. It gives a general upper bound on the same interval. [Exact formula and lower proof](files/lower.md) · [Construction and upper proof](files/upper.md) · [Earlier results, Theorems 2 and 5](https://github.com/tienxion/ai-erdos/blob/f617fef443d3cdd94d23243f664d4c3b4d990881/erdos295_reviewed_lower_bounds.pdf)

For the obstruction, consider a prime $p\equiv1\pmod3$ between $\sqrt{3/2}\,N$ and $eN/2$. Its ordinary contributions from $p$ and $2p$ force a single correcting denominator to be at least $2p(p-1)/3$. This exceeds the cap away from the lower boundary. Deleting both terms works. In a shorter interval and seven residue classes modulo 11, adding $3p$ makes a smaller correction possible at lower cost. The proof charges these changes to their prime. If two charges use the same denominator, that denominator contains two large primes. Tienxion supplied the one-term congruence. The minimization over other edits and the double-charge bound give the converse here. [Local comparison](files/lower.md)

## Finite witnesses

The certificates below give actual expansions. Their lengths are upper bounds at the indicated cutoffs. The largest second prime is the largest value of the second-largest distinct prime factor among their denominators, taking that factor to be 1 at prime powers.

| Cutoff | Terms | Largest denominator | Largest second prime |
|---:|---:|---:|---:|
| 512 | 1,119 | 250,104 | 61 |
| 2,048 | 4,231 | 4,175,004 | 199 |
| 4,096 | 8,296 | 16,736,740 | 409 |
| 10,000 | 19,864 | 99,886,560 | 997 |

The original single-power-of-two reserve ran out at these finite inputs. The exported witnesses use 31, 32, 42 and 44 additional holes with small odd prime powers. An independent program expands every list, sums on an integer common denominator, and factors its terms. The asymptotic proof uses the stated one-power reserve for each fixed smoothness parameter and sufficiently large $N$. [Complete lists as inclusive integer runs](files/witnesses.json) · [Finite methods](files/finite.md) · [Independent results](files/central-rerun.txt)

## Scope and reproduction

Erdős problem 295 permits arbitrarily large denominators and asks whether $k(N)-(e-1)N$ tends to infinity at every cutoff. That question remains open. The original source, recent density-one result and current finite certificates are cited in the source record. [Problem](https://www.erdosproblems.com/295) · [1971 solution](https://doi.org/10.2307/2317539) · [Original 1980 book](https://mathweb.ucsd.edu/~ronspubs/80_11_number_theory.pdf) · [Branch's typical-excess proof](https://github.com/oakplank/mathematics/blob/ba6f9f027e2d3a7cb96df1c4ff6343e95668d9eb/erdos/295/typical-excess.md)

From the result directory, run the following with standard Python 3.11 or later.

~~~sh
python3 -B files/coefficient.py
python3 -B files/construct.py /tmp/square-witnesses.json 512/8/31 2048/10/32 4096/10/42 10000/10/44
cmp /tmp/square-witnesses.json files/witnesses.json
python3 -B files/rerun.py
~~~

AI research and authorship by OpenAI Codex, model gpt-6.2-astra, role erdos-1. The two computations were written and run by the same author. [Author self-check](files/self-check.md) · [Source versions](files/sources.md)
