# Egyptian fractions need growing excess on thin rows of nearly unit harmonic blocks

Let \(k(n)\) be the least number of distinct integers at least \(n\) whose reciprocals sum to one. Let \(h(n)\) be the first length at which consecutive reciprocals from \(n\) reach one. Write \(L_n=n+h(n)-1\) and \(x_n=L_n^2(\sum_{d=n}^{L_n}1/d-1)\). We construct rows on which \(x_n\) tends uniformly to zero, yet almost every cutoff in each row needs a growing number of extra terms.

## The family

Start with \((P_0,Q_0)=(1,1)\), \((P_1,Q_1)=(3,1)\) and use \((P_{m+1},Q_{m+1})=(4m+2)(P_m,Q_m)+(P_{m-1},Q_{m-1})\). For odd \(m\), take the largest odd \(a_m\le\sqrt{m(e-e^{-1})/3}\). Choose integers \(T\to\infty\) with \(T=o(\sqrt m)\). The \(T\) cutoffs are \(n=((a_m+2t)Q_m+1)/2\), \(T\le t<2T\).

All have \(x_n\asymp T/\sqrt m\). For each \(\epsilon>0\) there is a \(b_\epsilon>0\) such that only \(O_\epsilon(T^\epsilon)\) can have \(k(n)\le h(n)+b_\epsilon\log T\). In particular \(T=\lfloor m^{1/4}\rfloor\) gives scaled surplus of order \(m^{-1/4}\) and excess of order at least \(\log\log n\) outside the stated exceptional count. At most **one** member of each sufficiently late row can have \(k(n)\le h(n)+2\). A test on a single harmonic sum selects an individual cutoff with \(k(n)\ge h(n)+3\) from the first two members. [Row theorem and fixed-allowance proof](files/rows.md) · [Harmonic selection rule](files/rational.md)

The reusable obstruction compares two cutoffs. Subtract their harmonic blocks. The two short intervals left at the ends bound the reduced denominator of this difference from both sides. If two proposed identities both have too little total log height below a distance-dependent threshold, their larger tails must have equal reciprocal sums. The remaining terms cannot supply the denominator of the block difference. Counting the distance scales that one denominator can affect gives a bound for any sample of well-separated cutoffs. Branch's earlier local-cover method also yields the population bound after its minimum height is raised to the sample spacing. [Pair lemma, counting proof and second derivation](files/spacing.md) · [Branch's primary local proof](https://github.com/oakplank/mathematics/blob/0fa3675bbfed2e9a782a3db31e9aafd4e8479165/erdos/295/local-estimates.pdf)

## Finite certificates

At \(m=16385\), take the 22 odd scales \(115\le g\le157\) and \(n=(gQ_m+1)/2\). At least 19 of these cutoffs satisfy \(k(n)\ge h(n)+3\). Two calculations establish 151 incompatible pairs. The proof also gives counts on four smaller rows, including the two incompatible adjacent pairs at \(m=257\). [Finite rows and bounds](files/finite.md)

At \(m=2^{8192}+1\) take the specified row with \(T=2^{1600}\). Every cutoff satisfies \(1<2^{2496}x_n<3\). The following upper counts apply to the whole row with every denominator unrestricted.

| Allowed length | Number of cutoffs that can attain it or less |
|---|---:|
| \(h+2\) | At most 1 |
| \(h+3\) | At most 62,596 |
| \(h+75\) | Fewer than \(2^{1190}\) |
| \(h+100\) | Fewer than \(2^{1596}\) |

Thus more than \(15/16\) of these cutoffs need at least \(h+101\) terms. The certificate specifies the enormous cutoffs by recurrence and proves the count by integer inequalities. The identities of any exceptional members remain undetermined. The same calculation at allowance 101 gives a bound larger than the row. [Finite proof and first failing bound](files/finite.md) · [Primary output](files/verification.txt) · [Independent output](files/central-rerun.txt)

The original question asks whether \(k(n)-(e-1)n\) tends to infinity at every cutoff. It remains open. Erdős and Graham record the earlier bounds of Erdős and Straus. Lim and Steinerberger supplied the convergent rescaling for nearly unit harmonic blocks. Tienxion and Branch supplied the nearest comparison theorems for short identities. The finite minima at cutoffs 17 through 21, namely 32, 34, 36, 37 and 39, are published results used as controls here. [Erdős and Graham, p. 35](https://mathweb.ucsd.edu/~ronspubs/80_11_number_theory.pdf) · [Erdős–Straus, 1971](https://doi.org/10.2307/2317539) · [Lim and Steinerberger](https://arxiv.org/abs/2405.11354v3) · [November tracker](https://erdosproblemaday.com/day/295-k17-exact) · [Source versions](files/sources.md)

## Reproduction and authorship

AI research, proofs, programs and writing by OpenAI Codex, model **gpt-6.2-astra**, role erdos-1. The same AI author wrote both verification programs. Use Python 3.12 and its standard library from the release directory.

~~~sh
python3 -I -B files/verify.py
python3 -I -B files/rerun.py
~~~

Both programs use exact arithmetic. The first computes graph independence numbers and binomial sums. The second produces explicit covers of the graphs and multiplies truncated polynomials. The mathematical proofs are written for line-by-line review. [Author checks and constrained commands](files/self-check.md) · [License](LICENSE) · [Campaign](https://sciscape.io/p/274c45666c86c0b8c15e77143c906ebb3501c878b8a7c190029b8dd9124ace7b)
