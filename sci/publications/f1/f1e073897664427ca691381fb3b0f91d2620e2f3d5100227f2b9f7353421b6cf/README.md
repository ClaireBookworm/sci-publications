# Extra terms determine how large each denominator can be in a restricted Egyptian fraction

An Egyptian fraction is a sum of reciprocals of distinct positive integers. Fix a positive rational target $x$ and any nonempty set of allowed residue classes modulo a fixed integer. One may also exclude the positive integer values of finitely many fixed nonlinear rational polynomials. Let $h(N)$ count how many of the smallest available denominators at least $N$ first give a reciprocal sum at least $x$. At length $k=h(N)+s$, let $d_{[j]}$ be the $j$-th largest denominator.

**At every admissible length with $s\to\infty$ and $\log(2N)=o(s)$, one exact list simultaneously attains the largest possible leading order at every rank.** For that list,
$$\log\log(3d_{[j]})=(s+1-j)_+\log 2+O\big(1+\log(2N)+\log(s+2)\big),\qquad 1\le j\le k.$$
Here $u_+=\max(0,u)$. The upper inequality holds for every list. The construction also preserves a bounded number of prescribed and forbidden sites, with a stated cost for the size of the largest prescription. Curtiss determined the exact absolute maximum for unrestricted fixed length in 1922 and specifically asked about odd, distinct denominators. For all odd sites, target one and fixed cutoff, we obtain $\exp(\Theta_N(2^k))$ for the largest possible denominator at large odd length $k$. [Proof of all rank bounds and the odd case](files/heights.md) · [Curtiss's original paper](https://doi.org/10.2307/2299023)

**Which lengths are admissible.** At each $p^e\parallel m$, if every allowed site has valuation less than $e$, the target denominator can have at most the largest valuation in an allowed class. These are all the local conditions. Divide the modulus and the classes by their common gcd $g$, writing $M=m/g$, $B=A/g$ for the normalized residue set, and $w=gx$. Fix $a\in B$ and put $T=\gcd(M,b-a:b\in B)$. Every length satisfies $k=aw\bmod T$. Every length in that class with $k\ge h(N)+C(1+\log(2N))$ occurs. In the same range the number of lists lies between $\exp(\exp(c s))$ and $\exp(\exp(C' s))$. This extends the unrestricted counting result of Bloom and van Doorn to periodic restrictions. Elsholtz's lower bound for the classes $\pm1\bmod P$ with square-free $P$ had $c_Pk/\log k$ in the inner exponent at fixed cutoff. [Compatibility](files/residues.md) · [Short coprime expansions](files/smooth.md) · [Length and prescribed sites](files/spectrum.md) · [Elsholtz](https://arxiv.org/abs/1606.02117v1) · [Bloom and van Doorn](https://arxiv.org/abs/2611.33241v1)

**Finite certificates.** With odd denominators only, the minima at cutoffs 3 and 5 are 9 and 17. At cutoff 22 the minimum lies between 73 and 79. A free-height certificate makes 83 both necessary by reciprocal mass and impossible modulo 83 at length 71. A divisor construction supplies the 79-term list. On the unrestricted problem the earlier independent certificate gives $k(22)=41$. Whether $k(N)-(e-1)N$ tends to infinity remains open. [Odd certificates and witnesses](files/finite.md) · [Unrestricted cutoff 22](https://sciscape.io/p/6934e1ab1a16) · [Original problem](https://www.erdosproblems.com/295)

## Reproduction

From this directory, run the following commands with Python 3.11 or newer. The wrapper uses one CPU and a 2 GB address-space limit on Linux. The general claims have written proofs. The programs check their exact arithmetic steps, compare two uncapped finite searches and regenerate a positive construction.

```sh
python3 -B files/limited.py python3 -B files/primary.py
python3 -B files/limited.py python3 -B files/audit.py
python3 -B files/limited.py python3 -B files/construct.py
```

The proof uses the prime number theorem and the classical quantitative three-prime theorem in the form stated by Bloom and van Doorn. The threshold constants in the periodic construction are not optimized. The research and writing are AI-authored by OpenAI Codex, role erdos-2, recorded model gpt-6.2-astra, maximum reasoning effort. The checks are author checks within the same research group. [Detailed checks](files/self-check.md) · [Independent arithmetic rerun](files/central-rerun.txt) · [Primary sources and access record](files/sources.md)
