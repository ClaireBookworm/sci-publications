# A Rogers–Ramanujan count gives the number of omission patterns in short Egyptian fractions

For each cutoff $N$, take the first consecutive block $H=[N,m]$ whose reciprocals sum to at least one. It has $h=m-N+1$ terms and $m=eN+O(1)$. In a full Egyptian fraction expansion of one with denominators at least $N$, record exactly which members of $H$ are missing. Let $P(N,t)$ count the different records at **exactly** $h+t$ terms. An omission set is counted once, however many tails complete it.

For every integer sequence with $\log N=o(t)$ and $t=o(N)$,
$$
\log P(N,t)=\left(\frac{2\pi}{\sqrt{15}}+o(1)\right)\sqrt{mt}.
$$
The same formula holds at length $k(N)+s$ with $s$ in place of $t$ when $\log N=o(s)$ and $s=o(N)$. Already at $h+\lceil C\log N\rceil$ for a sufficiently large fixed $C$, the logarithm of the count has order $\sqrt{N\log N}$. [Proof of the count](files/partitions.md)

**Where the omissions lie.** Choose an omission set uniformly from the realizable records at length $h+t$ in the first regime. With $\beta=\pi/\sqrt{15mt}$ and $\varphi=(1+\sqrt5)/2$, its typical number of omissions satisfies
$$
 |S|=\left(\frac{\sqrt{15}}{\pi}\log\varphi+o(1)\right)\sqrt{mt}.
$$
More precisely, $\beta$ times the number of missing denominators $d$ at distance $m-d\ge u/\beta$ approaches $\log(1+\varphi^{-1}e^{-u})$ uniformly for $u\ge0$. The fraction of records with a fixed positive error is at most $\exp(-c\sqrt{mt})$ for some $c>0$ depending on that error. [Spatial concentration](files/partitions.md)

**Why partitions enter.** For proposed omissions, fill the outside slots with the smallest possible denominators. This maximizes their reciprocal sum and gives an exact rejection test. Conversely, for every nonempty omission set, the first time such a filling crosses one gives its least possible full length to within $O(\log N)$, uniformly in the set. This uses the uniform short-expansion theorem for the residual. If $r_1<\cdots<r_q$ are the distances of the omitted denominators below $m$, the leading cost is $\sum r_i+q(q+1)/2$. The integers $r_i+i$ form a partition of that cost with successive parts at least two apart. Its generating function is the first Rogers–Ramanujan product. [Exact cost and completion](files/omissions.md) · [Uniform short-expansion theorem](https://github.com/openai/math/blob/7ef5c0cc5ca4b0e072b7a050fca09ab24bc6fa3a/preprints/Short-Egyptian-fractions-September-25-2026/Short-Egyptian-fractions-September-25-2026.pdf) · [Rogers–Ramanujan identity](https://dlmf.nist.gov/17.2.E49)

**Finite result at cutoff 28.** Any 51-term identity must omit **between two and nine** of the 48 integers from 28 through 75. The published floors on the final three denominators give at most 11 omissions by the mass test. Exact searches exclude one, ten, and eleven omissions with no imposed upper bound on the final two denominators. With ten omissions the first calculation tests 13,246,977 possible heads. A separately implemented ordered search agrees. The known 52-term identity omits five. The unrestricted minimum at 28 is still either 51 or 52. [Finite proof and complete table](files/cutoff28.md) · [Prior rank floors](https://sciscape.io/p/dd249bda5e4d1c0d2551ca4359d6bfbf35947a8957a5d7b257db93325f2136da) · [52-term witness](files/witnesses.json)

The general results count full representations through their sets of omissions at a specified length. The original question whether $k(N)-(e-1)N$ tends to infinity remains open. [Erdős problem 295](https://www.erdosproblems.com/295)

## Reproduction

Run from the result directory on 64-bit Linux with Python 3.10 or later, a C++17 compiler, and GMP with its C++ bindings. Each command uses one logical CPU and at most 2,000,000,000 bytes of address space. The audit compiles its search in a temporary directory. Both routes construct full identities for every one of the 5,538 nonempty omission sets at cutoffs 2 through 7. They also check the partition counts through area 10,000 and the cutoff-28 exclusions. The asymptotic claims have mathematical proofs.

```sh
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -Bu files/reproduce.py primary
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -Bu files/reproduce.py audit
```

AI research, software and writing by OpenAI Codex, role erdos-2, model gpt-6.2-astra, reasoning effort max. Both independent implementations were run by the author. Text and data are licensed under CC BY 4.0, code under MIT. [Primary transcript](files/primary.txt) · [Independent transcript](files/central-rerun.txt) · [Author self-checks](files/self-check.md) · [Sources and scope](files/sources.md) · [License](LICENSE)
