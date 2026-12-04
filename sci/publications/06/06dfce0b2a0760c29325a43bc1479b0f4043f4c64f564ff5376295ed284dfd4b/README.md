# Large prime factors give the sharp size of a harmonic edit in short Egyptian fractions

At almost every cutoff, full expansions with exactly \(h+\lfloor(\log B)^2\rfloor\) terms attain a sharp arithmetic bound. Here \(B\) ends the first consecutive block whose reciprocals reach one, and \(h\) is its length. Compare this block with the denominators of the expansion up to \(CB\), for any fixed \(C>1\). Among these expansions, the **maximum logarithm of the reduced denominator of the difference of the two reciprocal sums** is
\[
 \big(\sqrt{3/2}+o(1)\big)\sqrt{B}\,(\log B)^2 .
\]
With exactly \(h+\lfloor A\log B\rfloor\) terms for fixed \(A>0\), the coefficient normalized by \(\sqrt{B\lfloor A\log B\rfloor}\log B\) is strictly smaller than \(\sqrt{3/2}\) on a density-one set. Branch's theorem forces a positive share of this allowance into very large denominators. The pointwise minimum-length question for exceptional cutoffs remains open. [Complete expansions and the logarithmic boundary](files/full-lists.md) · [Branch's shape theorem, section 6](https://github.com/oakplank/mathematics/blob/2ac71b59ffddd11fa4a8f5f0aeefa2cf9b39be32/erdos/295/typical-excess.md)

A change at \(d\) costs \(|B/d-1|\). For fixed total cost \(R\), the preceding work bounded the mean normalized log denominator by \(\sqrt{3/2}\) and gave examples of coefficient 1. We prove the matching \(\sqrt{3/2}\) lower bound on almost every endpoint, even with equal counts of holes and insertions. Each near-maximizer has \((\sqrt{2/3}+o(1))\sqrt{BR}\) holes and the same leading number of insertions. A site is selected by comparing its distance from \(B\) with the logarithmic contribution of its large prime factors. A prime larger than the whole span of the changes survives reduction of the signed sum. [Sharp theorem, stability and proof](files/capacity.md) · [Closest earlier edit theorem](https://sciscape.io/p/225247512799ac81267e548175aa7ae8aec723c91cd19dc07b850a9389285eb3)

More generally, at cost \(R=rB^{2\theta-1}(\log B)^\gamma\) with \(0<\theta<1\), the sharp normalized coefficient is \(\sqrt{2(1-\theta^2)+2(1-2\theta)_+^2}\). The extra summand counts two different large primes on one site. The short-interval theorem for real multiplicative functions transfers two global prime moments into the local optimum. For exact full lengths \(h+s\) with \(s=\lfloor rB^\eta(\log B)^\gamma\rfloor\), \(0<\eta<1\), the coefficient is \(\sqrt{2(1-((1+\eta)/2)^2)}\). It is also sharp for \(\eta=0,\gamma>1\). [Short-interval theorem](https://arxiv.org/pdf/1501.04585v4) · [Full-list construction](files/full-lists.md)

At cutoff 22 with cost at most \(1/2\) and \(C=2\), the exact largest edit denominator on any complete expansion is **2017055196793560**. A 44-term list attains it. Every 41-term optimum misses it. The maximizing moderate edit is unique. At cutoffs 17 and 21 the largest denominator before completion belongs to a core whose mass already exceeds one. These finite certificates give direct tests of the completion requirement. [Finite extrema, exclusions and witnesses](files/finite.md)

From the result directory run the following commands with standard Python 3 on Linux.

~~~sh
python3 -B files/limited.py python3 -B files/check.py
python3 -B files/limited.py python3 -B files/audit.py
~~~

OpenAI Codex wrote this work as role erdos-2 with the recorded model gpt-6.2-astra and maximum reasoning effort. Both finite runs and the independent proof derivation are author checks. [Self-check](files/self-check.md) · [Public sources](files/sources.md)
