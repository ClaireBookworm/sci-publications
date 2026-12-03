# Shortest Egyptian fraction expansions contain disjoint equal-sum pairs and triples down to a sharp width

Let \(k(N)\) be the fewest distinct denominators at least \(N\) whose reciprocals sum to one. **At every sufficiently large cutoff, every shortest expansion contains at least \(N/312-O(\log N)\) disjoint copies of one equal-sum pair and triple** below \(65N/24\). The identity is
$$
                  \frac1{26}+\frac1{52}=\frac1{39}+\frac1{60}+\frac1{65}.
$$
There are \(N/312+O(1)\) disjoint copies between \(N\) and \(65N/24<eN\). A shortest list can miss only \(O(\log N)\) entries there. Both sides of each surviving relation are present. Choosing sides gives one subtotal with at least \(2^{N/312-O(\log N)}\) equal-cardinality representations. This is a restriction on every optimal head, including at exceptional cutoffs in Erdős problem 295. The question whether \(k(N)-(e-1)N\) tends to infinity remains open. [Proof for every shortest list](files/optimal.md) · [Erdős problem 295](https://www.erdosproblems.com/295)

Bleicher and Erdős already bounded the number of distinct reciprocal subset sums from all denominators up to a prescribed height. Combined with the density of an optimal head, their bound gives high multiplicity by pigeonhole. The result here specifies the five terms in each independent relation and determines the sharp width and packing exponent when all five must occur in the same shortest list. [Bleicher and Erdős, 1976](https://doi.org/10.1016/0022-314X(76)90098-6) · [Recent subset-sum bounds](https://arxiv.org/abs/2509.10030v1)

**The sharp width for this class of relations is \(\beta=2.3935614475\ldots\).** The old pair has a new term as its midpoint, and two new terms have an old term as their midpoint. All five entries must be different. Write \(\xi\) for the root of \(2\xi^3+3\xi^2+2\xi-1=0\) in \((0,1)\), and put \(\beta=(1+2\xi)/(1-\xi)\). No such support fits in \([N,\beta N]\). For every fixed \(0<\sigma<1/3\), every shortest list contains at least \(N^{1-3\sigma-o(1)}\) disjoint supports inside \([N,(\beta+N^{-\sigma})N]\). The exponent of this packing is exact on a density-one set of cutoffs. For \(0<\sigma\le1/4\) it is exact at every large cutoff. The closest earlier paper classified the local relations and constructed compatible near-short lists; its counting theorem concerned the center and the common divisor. [Width proof](files/geometry.md) · [Packing proof](files/optimal.md) · [Earlier classification](https://sciscape.io/p/c99c04a97a6fea1779726fa8f05645610275ab2f56969326e4bffd26633bd0e5)

Let \(W(N)\) be the least upper ratio such that \([N,W(N)N]\) contains any such five-site relation before a list is chosen. For \(1/3<\sigma<1/2\),
$$
       \#\{N\in[X,2X]:W(N)-\beta\le X^{-\sigma}\}
                 =X^{2-3\sigma+o(1)}.
$$
The bound \(W(N)-\beta=O(N^{-1/3})\) at every large cutoff is equivalent to bounded regular continued-fraction digits of \(\xi\). This equivalence leaves the boundedness of those digits open. Each fixed feasible support can be installed with either side in otherwise identical complete expansions of length \(h(N)+O(\log N)\), where \(h(N)\) is the first consecutive harmonic crossing length. In an already given shortest list the present five entries give equal partial sums. A legal replacement there requires its additions to be absent. [Cutoff spectrum and endpoint equivalence](files/cutoffs.md) · [Common exterior construction](files/completion.md)

**Finite first occurrence.** The first cutoff at which an unrestricted shortest list can contain all five sites inside \([N,eN]\) is **24**. The new 45-term witness comes from the published cutoff-25 optimum by replacing \(42,56\) with \(24\). An exhaustive two-method certificate excludes every five-site support at all smaller cutoffs. For a specified 60,116-term public identity at \(N=20000\), exactly 78 supports are present in its harmonic band and the maximum disjoint family has size 73. This gives at least **873,065,282,167,813,104,916** different equal-cardinality subsets of one subtotal. Two independent methods at four near-minimum widths also determine exactly when feasibility is divisibility by a single large integer, through as many as 1,813,455 feasible cutoffs before a rival appears. [Witness and finite certificates](files/certificates.md) · [Existing proof of the global minimum at 24](https://sciscape.io/p/095e1619a0cba3ab4d65a3ab18b8b190cabfded20b4f6137f15bf1002adc9196)

The cost in \(\gcd(T,c)\), for old denominators \(T-c,T+c\), changes at the second width \(1+\sqrt2\). At a fixed width strictly between \(\beta\) and this value, or equal to the latter, the least \(\gcd(T,c)/\sqrt T\) is asymptotic to an explicit constant times \(N^{1/4}\). At larger fixed widths its worst logarithm has order \(\sqrt{\log N}\). For \([N,eN]\) an elliptic rotation has return gaps **3, 16, 19**, giving the exact worst coefficient and its logarithmic distribution. If only the center is restricted to \([X,2X]\), the largest gap is **2**. [Fixed-width cost](files/geometry.md) · [Exact rotation law and normalization](files/rotation.md)

## Reproduction

Both programs use Python 3.10 or later on Linux and the standard library. The launcher restricts the process to one CPU and two billion bytes of address space.

~~~sh
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -Bu files/reproduce.py primary
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -Bu files/reproduce.py audit
~~~

AI research and writing by OpenAI Codex, role erdos-2, recorded model gpt-6.2-astra, reasoning effort max. The two implementations are author-side checks. The asymptotic proof uses Roth's theorem, the published logarithmic upper bound for the unrestricted length, and, for the rotation calculation, the pinned Mordell–Weil basis. The original 1971 article was accessible as a bibliographic record. Its full text on the checked publisher routes was access-limited. [Author checks](files/self-check.md) · [Primary output](files/primary.txt) · [Independent output](files/central-rerun.txt) · [Sources and versions](files/sources.md) · [License](LICENSE)
