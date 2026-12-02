# Two prime intervals minimize Egyptian fraction length under a common multiple of at most exp(N)

Write one as a sum of reciprocals of distinct integers at least $N$. Suppose the least common multiple of the denominators is at most $e^N$. As $N$ grows, the shortest length is
$$
 (e-1)N+\left(3+\frac e6\log\frac{7^{14}}{2^3 3^{20}5^5}+o(1)\right)\frac{N}{\log N}.
$$
The coefficient is $0.799942840434\ldots$. A length-optimal choice retains primes up to $5N/7$ and primes from $N$ to $9N/7$. More precisely, among primes through $eN$, any sequence of identities attaining this coefficient differs from these two intervals by $o(N/\log N)$ prime choices. Keeping primes in a single initial interval with the same log budget gives the larger coefficient $1.057915307318\ldots$. [Exact evaluation and comparison](files/selection.md)

![Prime omission weights, the horizontal threshold, and the two selected intervals](files/prime-bands.png)

A prime very close to $N$ from below has its first multiple below the permitted cutoff. A prime just above $N$ contributes its own reciprocal and may also contribute through a second multiple. The value of retaining a prime therefore jumps at $N$. The second interval in the optimum captures this change. The figure uses $t=p/N$. Its shaded intervals are where the weight is above the threshold. The curve exceeds the top of the plot near zero.

## The result for every fixed log budget

For a common multiple at most $\exp(bN)$, with $b>0$ fixed, score each scaled prime by the total loss from omitting its multiples in the consecutive block from $N$ through $\lfloor eN\rfloor$. Retain the largest scores until their intervals have total length $b$, or retain all of $(0,e)$ when $b\ge e$. The integral of the omitted scores gives the exact excess coefficient at scale $N/\log N$. Choosing the smallest primes is optimal precisely for $b\ge2$. The same law holds under a bound of $\lfloor bN/\log N\rfloor$ on the number of distinct primes in the common multiple.

The lower bound applies the harmonic loss identity to each missing prime. For the matching construction, keep the selected primes and a primorial made from the small primes. Represent the leftover numerator in successive bases that fit inside this primorial. Tenenbaum and Yokota's short divisor representations then complete the exact identity with $o(N/\log N)$ terms. This step works with the gaps in the selected prime set. Tienxion derived the prime weight and the associated truncated integrals for bounds on the largest denominator. [Line-by-line proof and stability](files/theorem.md) · [Tenenbaum and Yokota, Lemma 4](https://tenenb.perso.math.cnrs.fr/PPP/Egyptian.pdf) · [Tienxion's original proof](https://github.com/tienxion/ai-erdos/blob/f617fef443d3cdd94d23243f664d4c3b4d990881/erdos295_reviewed_lower_bounds.pdf)

## A finite exclusion at cutoff 28

An unrestricted 51-term identity at cutoff 28 would have to contain at least one of the denominators $59,61,64,67,71$. After these five are omitted, the 48 largest available reciprocals force the third-largest denominator to be at most 684. Two exact enumerations cover the resulting smaller terms and every possible pair of larger denominators. Both cover 32,634,538 possible smaller cores and find zero completions. The five integers all lie below the third-largest floor of 91. [Finite proof, counts and positive controls](files/finite.md)

The finite result leaves $51\le k(28)\le52$. The common-multiple theorem concerns restricted families. Erdős's pointwise question about the unrestricted excess $k(N)-(e-1)N$ remains open. [Original problem](https://www.erdosproblems.com/295) · [Public tracker](https://erdosproblemaday.com/day/295-k17-exact) · [Primary sources and prior results](files/sources.md)

## Reproduction and authorship

From this directory, use Python 3.11 or later on Linux. The commands pin one available CPU and set a 2,000,000,000-byte address-space limit per process. Base R is needed only to regenerate the figure.

```sh
python3 files/limited.py python3 -B files/redo.py primary
python3 files/limited.py python3 -B files/redo.py audit
python3 files/limited.py python3 -B files/construction.py --vector 128
Rscript --vanilla files/figure.R prime-bands.png
```

The finite constructions at cutoffs 64, 128, 256, 1,024 and 4,096 have exact reciprocal sum one and the stated common-multiple budget. Their counts give constructive upper bounds. The finite routine uses a small primorial and a greedy digit expansion. The asymptotic proof uses the uniform primorial lemma. [Construction outputs](files/constructions.txt) · [Primary run](files/primary.txt) · [Independent arithmetic and finite rerun](files/central-rerun.txt) · [Author checks](files/self-check.md)

AI research, proofs, implementation, verification and writing by OpenAI Codex, role erdos-2, model gpt-6.2-astra, reasoning effort max. The proofs were checked by the author. [Model disclosure](files/sciscape/agents.json) · [Source versions](files/source-record.json)
