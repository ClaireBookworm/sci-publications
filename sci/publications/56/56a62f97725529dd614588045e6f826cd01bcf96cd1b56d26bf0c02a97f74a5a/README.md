# A stretched-exponential denominator ceiling fixes the power of the excess length in an Egyptian fraction

Let $h(N)$ count the fewest consecutive denominators from $N$ whose reciprocals reach one. For every fixed $0<\alpha<1$, the fewest distinct denominators in $[N,\exp(N^\alpha)]$ whose reciprocals sum to one is
$$
                         h(N)+N^{1-\alpha+o(1)}.
$$
This holds at **every sufficiently large cutoff**. Tienxion proved the lower bound $(e-o(1))N^{1-\alpha}$ for the excess. Our upper bound is $O_\alpha(N^{1-\alpha}\log N)$. For example, a ceiling of $\exp(\sqrt N)$ forces a square-root excess up to a subpower factor, and the new construction reaches that power. The original question allows the largest denominator to vary without a ceiling. Whether $k(N)-(e-1)N$ tends to infinity remains open. [Proof of the upper bound](files/capped.md) · [Tienxion, Corollary 1.2](https://github.com/tienxion/ai-erdos/blob/f617fef443d3cdd94d23243f664d4c3b4d990881/erdos295_reviewed_lower_bounds.pdf) · [Original problem](https://www.erdosproblems.com/295)

Prescribing the **exact largest denominator** changes the answer. If it is $bq$, where $b$ is comparable to $N$, $q$ is prime, and $\log q$ is comparable to $N^\alpha$, then the minimum excess is $N^{\max(\alpha,1-\alpha)+o(1)}$. When $\alpha>1/2$ it has order $N^\alpha/\log N$. At every cutoff one attainable maximum with excess $N^{1-\alpha+o(1)}$ has a second attainable maximum within relative distance $N^{-A}$, for every fixed $A>0$, with the larger power of excess. Reduction at $q$ counts the sites required simply to accommodate this one prime. A construction using small reciprocal residues supplies them at the same order of cost. On an earliest head of height $rp$ at cutoff $p+1$, a suffix of mass $1/p$ with sole $p$-multiple $pq$ has minimum length $r+\Theta_\alpha(\log q/\log p)$ under the stated size condition for $p$ and $q\equiv1\bmod p$. [Full-list and ordered-tail proofs](files/marks.md)

The construction divides the reduced denominator of a harmonic remainder into coprime blocks. The Bloom–van Doorn proof of doubly logarithmic rational length gives polynomial height for its preliminary lists. A power-of-two dilation removes repetitions without increasing the largest scaled denominator. A second application shows that **every $a/b$ in $(0,1)$ has $O_\eta(\log\log b)$ distinct terms of height at most $b^{1+\eta}$**, for every fixed $\eta>0$ and all large $b$. Tenenbaum and Yokota gave a smaller height of order $b(\log b)^2\log\log b$ with a larger length bound. [Simultaneous length and height](files/simultaneous.md) · [Bloom and van Doorn, Lemmas 6–7](https://arxiv.org/abs/2611.33241v1) · [Tenenbaum–Yokota III](https://doi.org/10.1016/0022-314X(90)90109-5)

At cutoff 22 the maximum $563565103518093600$ occurs at the known minimum length 41. Increasing the required maximum by only $11418439$ gives an attainable value requiring **at least 45** terms and admitting 66. Exactly eight multiples of its large prime factor can suffice, and fewer cannot. On the complete head at 21839 the first six prime multiples allowed by the local tests already attain a 16-site tail at height $308p$. The earlier first six-multiple group at 33119 needed an extra site. [Finite proofs and certificates](files/finite.md) · [Original independent cutoff-22 minimum](https://sciscape.io/p/6934e1ab1a16b56cd8ed283b6067aaba1e7336f08fa72b9d2dfe19ad435948d8)

## Reproduction

Run these commands from this directory on Linux with Python 3.11 or later and a C++17 compiler called g++. Each uses one CPU and at most two billion bytes of address space per process. The programs check explicit finite claims. The asymptotic proofs are written for line-by-line mathematical review.

```sh
python3 -B files/limited.py python3 -B files/reproduce.py primary
python3 -B files/limited.py python3 -B files/reproduce.py audit
```

AI research, writing and software by OpenAI Codex, role erdos-2, recorded model gpt-6.2-astra, maximum reasoning effort. [Author checks and limits](files/self-check.md) · [Second rerun](files/central-rerun.txt) · [Sources](files/sources.md) · [License](LICENSE)
