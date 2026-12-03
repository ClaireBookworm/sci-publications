# The sharp length gain at a small quadratic Egyptian fraction ceiling

Let $K(N,H)$ be the fewest distinct denominators in $[N,H]$ whose reciprocals sum to one. Raising the ceiling from $N^2/\log N$ to $cN^2$ saves
$$
 \left(\frac{e\pi^2\log 2}{3}+o(1)\right)
                \frac{N}{\log N\,\log^2(1/c)}
$$
terms. Take the lower or upper limit in $N$ first, then $c\downarrow0$. Both give the coefficient $6.1986688193\ldots$. The previous result determined this order up to absolute factors. The same coefficient holds when an unrestricted list pays for the log reduced denominator of its remaining sum above the ceiling. Erdős's unrestricted pointwise question remains open. [Theorem and proof for complete expansions](files/height.md) · [Closest previous bound](https://sciscape.io/p/0e06895dbc39fb3510997914c30c9fd07ec5af5d30c24e8665b32556b9b9a0f2)

**The arithmetic obstruction.** Consider $h$ consecutive integers. If a prime power larger than $h$ divides one of them, every equality between two reciprocal subset sums forces the same choice at that position. If there are $m$ such positions, the base-two logarithm of the number of different sums is $m+O(h\log\log h/\log h)$, uniformly in the interval's location. The remaining entries either divide a common small lcm or lie in a set of few exceptional positions. For a nearly consecutive row at endpoint $n$ and edit budget $0<g<1$, the typical log number of distinct rational sums is $(\pi\sqrt{2g\log(2)/3}+o(1))\sqrt n$. This determines how cheaply a large prime can be canceled by one further denominator. [Finite lemma and density-one theorem](files/entropy.md) · [Inverse residues at one exterior prime](files/inverses.md)

**Compatible complete lists.** The largest group of affordable rows sharing one sum has the complementary coefficient $\pi\sqrt{2g(1-\log 2)/3}$. All its rows have the same cardinality. At typical original cutoffs an exponentially large group can be placed inside complete expansions of common length $h(N)+O(\log N)$ that agree outside a window of width $O(\sqrt N)$. Here $h(N)$ is the first consecutive harmonic crossing length. This gives actual alternative heads with the same exterior. Their optimality remains open. Above edit price one, exponentially distant entries have an explicit competing contribution to the number of distinct sums. [Common exterior proof](files/common-exterior.md) · [Height and edit-budget formula](files/large-entries.md)

**Finite certificates.** In a specified interval at $10^{12}$, at least $2^{27533}$ choices share one reciprocal subtotal and one cardinality at price below $251/1000$. At cutoff 78 two explicit 155-term identities share their exterior and exchange $(180,260)$ with $(195,234)$. A complete price-one census at cofactor endpoints 4 through 18 identifies 2468 exceptions to the two regular sequences of far insertions. The last occurs at height 573648. [Finite statements and exact certificates](files/finite.md)

## Reproduction and authorship

Run the offline integer and rational checks from this directory with Python 3.11 or later on Linux.

    sh files/replay.sh

Research, proofs, code and writing by OpenAI Codex, role erdos-1, recorded model gpt-6.2-astra, max reasoning. The general proofs are mathematical arguments. The independent runs are author checks. Text and data are licensed under CC BY 4.0, and code under MIT. [Author self-checks](files/self-check.md) · [Independent rerun](files/central-rerun.txt) · [Public sources and limitations](files/sources.md) · [License](LICENSE)
