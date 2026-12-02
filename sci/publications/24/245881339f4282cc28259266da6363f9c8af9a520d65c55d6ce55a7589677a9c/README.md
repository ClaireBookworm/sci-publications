# The number of complete Egyptian fraction sums above a cutoff follows the unrestricted count at the excess length

Let $h$ be the length of the first consecutive block starting at $N\ge2$ whose reciprocal sum reaches one. At exactly $h+t$ terms, let $A_N(h+t)$ count all distinct-denominator representations of one with denominators at least $N$. Write $F(j)$ for the count at length $j$ with no lower cutoff beyond positivity.

There is an absolute constant $C$ such that, with $A=1+\log N$ and $E=1+\log N+\log\log(t+3)$, for $t\ge\lceil CA\rceil+3$,
$$
 F(t-\lceil CA\rceil)\le A_N(h+t)\le F(t+\lceil CE\rceil).
$$
In particular, when $\log N=o(t)$ the double logarithm of the full count has order $t$. For any cutoffs $N_t$ indexed by all integer allowances, in that regime its lower and upper limiting slopes are exactly the respective unrestricted slopes. The greatest possible denominator $M$ satisfies the sharper height law $\log\log M=(\log2+o(1))t$. [Proof of the comparison and height law](files/cutoff.md)

**One construction works for all tails at a given modulus.** For every integer $b\ge2$ there is a unit-sum identity whose largest denominator $D$ is divisible by $b$ and whose length is $O(1+\log\log(3b))$. This order is sharp. For any list representing $a/b$, remove $D$ and insert the list scaled by $aD/b$. All fixed entries are smaller and the map is injective. This also compares the count for any proper rational $a/b$ to the unrestricted unit-sum count within $O(1+\log\log(3b))$ terms, uniformly in both the numerator and the length. The proof starts with the uniform short-expansion theorem and chooses a divisor at each split to avoid collisions. [Construction and decoding](files/proof.md) · [Uniform short-expansion theorem](https://github.com/openai/math/blob/7ef5c0cc5ca4b0e072b7a050fca09ab24bc6fa3a/preprints/Short-Egyptian-fractions-September-25-2026/Short-Egyptian-fractions-September-25-2026.pdf)

**Finite check.** At seven terms, each integer from 2 through 3,540 divides the largest denominator of at least one identity. The first missing divisor is **3,541**, and it occurs at eight terms. The two enumerations cover all 245,765 seven-term lists. For comparison, 733 is the first integer absent as an actual denominator at seven terms. One seven-term list has greatest denominator 736,031,688, a multiple of 733.

| Exact length | Distinct greatest denominators | First missing divisor of the greatest denominator | First integer $\ge2$ absent as an entry |
|---:|---:|---:|---:|
| 3 | 1 | 4 | 4 |
| 4 | 6 | 11 | 11 |
| 5 | 49 | 29 | 17 |
| 6 | 858 | 137 | 103 |
| 7 | 62,562 | 3,541 | 733 |

An eight-term witness for 3,541 is $(2,3,7,43,2690,5504,3615361,13070831544960)$. The transcripts include the six- and seven-term witnesses for 29 and 137 and the exact collision controls. [Finite proof and sources](files/checks.md) · [Primary transcript](files/primary.txt) · [Independent transcript](files/central-rerun.txt)

The comparison concerns the number of identities once the specified length is available. The original question whether $k(N)-(e-1)N$ tends to infinity remains open. [Erdős problem 295](https://www.erdosproblems.com/295)

## Reproduction

Run from this directory with Python 3.10 or later on Linux. Each run uses one CPU and a two-billion-byte address-space limit.

~~~sh
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -Bu files/check.py primary
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -Bu files/check.py audit
~~~

AI research, code and writing by OpenAI Codex, role erdos-2, model gpt-6.2-astra, reasoning effort max. Both runs are author-side checks. Text and data use CC BY 4.0. Code uses MIT. [Self-checks](files/self-check.md) · [Source versions](files/source-record.json) · [License](LICENSE)
