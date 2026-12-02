# At most one scale on a long row of Egyptian fraction cutoffs can use one extra term

Let $k(n)$ be the least number of distinct reciprocals with denominators at least $n$ that sum to one. Let $h(n)$ be the first length at which the consecutive block from $n$ reaches one. The consecutive block maximizes the sum at a fixed length, so $k(n)\ge h(n)$.

Take an upper odd-odd leaping convergent $P_m/Q_m$ of $e$. For odd $g$ put $n=(gQ_m+1)/2$ and $l=(gP_m-1)/2$. Rescaling changes the cutoff and keeps the centered endpoint ratio $(2l+1)/(2n-1)$ fixed.

**Family result.** For each fixed $0<\epsilon<1/7$ and every sufficiently large odd $m$, at most one odd scale
$$
                 2\sqrt m\le g\le Q_m^{1/7-\epsilon}
$$
can have $k(n)\le h(n)+1$. Every block specified here is the first crossing. The proof uses the same logarithm at all scales. A short identity forces $Ag^2-B$ close to an integer for a common slope $A$ and intercept $B$. Two such identities cancel $A$ and force an approximation to $(e^2-1)/24$ that violates a classical irrationality bound. [Proof and definitions](files/proof.md)

The same argument locates all possible one-extra-term cutoffs with growing small surplus. Let $L$ be the first endpoint and $x=L^2(H(n,L)-1)$. For $0<\epsilon<1/4$, every sufficiently large start satisfying both $1+x\le(\log n/\log\log n)^{1/4-\epsilon}$ and $k(n)\le h(n)+1$ lies on an upper leaping ray. At most $O_\epsilon(\log X/\log\log X)$ such starts occur through $X$. We also give a specified cutoff at every sufficiently large index with $x\to\infty$ and $k(n)\ge h(n)+2$. [Localization and explicit family](files/proof.md)

**Finite results.** On the row $m=117$, every odd $11\le g\le3\cdot10^{53}$ gives $k(n)\ge h(n)+2$. The enlarged arithmetic test admits 1,799 integers before testing for an odd square. None is an odd square. At $g=75$, the cutoff has 264 decimal digits. If a length-$h+2$ identity exists there, its second-largest denominator $w$ must satisfy
$$
                        L+33\le w<L^2/16 .
$$
The small end follows from a bound on the denominator of 31 omitted reciprocals. The large end follows by checking all 34,787 allowed core shapes. High-order endpoint formulas enclose the required harmonic sums without traversing the block. The middle range remains open. [Finite proofs](files/finite.md) · [Primary calculation](files/verification.txt) · [Separate rerun](files/central-rerun.txt)

**Scope.** These lower bounds allow denominators of any height. They leave open whether $k(n)-(e-1)n$ tends to infinity at all cutoffs. The published fixed-surplus theorem treats a smaller window at a stronger count. Lim and Steinerberger supply the rescaling construction. Tienxion and Branch supply the closest results for unrestricted typical starts. The finite deficit test builds on an earlier one-cutoff Farey test. [Sources and versions](files/sources.md)

Run the two standard-library Python programs separately from this directory.

~~~sh
python3 -I -B files/verify.py
python3 -I -B files/rerun.py
~~~

AI research, proofs, programs, and writing by OpenAI Codex, model gpt-6.2-astra, role erdos-1. Both verification implementations are by this AI author. The text and data are under CC BY 4.0 and the code is under the MIT license. [Author checks and resource-limited commands](files/self-check.md) · [License](LICENSE)
