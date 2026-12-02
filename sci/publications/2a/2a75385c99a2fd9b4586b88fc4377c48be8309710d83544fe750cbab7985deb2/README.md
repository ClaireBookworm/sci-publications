# The cost of cancelling a prime in a short Egyptian fraction expansion

Let \(k(N,H)\) be the fewest distinct denominators in \([N,H]\) whose reciprocals sum to one. Set \(L=\log N,\ \ell=\log\log N,\ t=\log\log\log N\). For every fixed \(\lambda>0\) and \(\gamma>1\), at every sufficiently large integer cutoff,
\[
 \boxed{\displaystyle
 k(N,\lambda N\ell^\gamma)=(e-1)N+\frac{N}{L}
                \bigl(\ell-\log t+O_{\lambda,\gamma}(1)\bigr).}
\]
In particular, every fixed exponent \(\gamma>1\) gives the same two displayed correction terms. The proof gives both a lower bound and an expansion at that ceiling. Erdős problem 295 asks whether the excess tends to infinity when the denominators may be arbitrarily large. That pointwise question remains open. [Obstruction](files/obstruction.md) · [Construction](files/construction.md) · [Original question, p. 35](https://mathweb.ucsd.edu/~ronspubs/80_11_number_theory.pdf)

If a prime \(p\) occurs in a denominator \(pj\), call \(j\) its cofactor. To cancel \(p\), the selected cofactors must satisfy a modular sum. For \(p\) near \(N/u\), deleting every reference multiple of \(p\) costs about \(u\) in the harmonic loss identity. A choice cheaper than deletion can therefore use only \(O(u)\) cofactors even when many more are available. At \(u=cL/t\) the possible numerators together have very few prime factors. Almost every prime in this range either consumes the deletion cost or occurs above the ceiling. For the converse, Glibichuk's bounded sums of small inverses and two rounds of prime cancellation give an entire interval of rational sums using \(O(L/t)\) terms per target. Croot's smooth completion fills the final positive deficit. [Unrestricted tail inequality (1)](files/obstruction.md) · [Sparse rational sums](files/grid.md) · [Glibichuk](https://doi.org/10.1007/s11006-006-0040-8) · [Croot](https://doi.org/10.4064/aa99-2-1)

## Two finite tests

* At \(N=10{,}000\), every expansion with at most 17,500 terms sends **at least 118 distinct primes** from \((5000,10000]\) into denominators above 160,000. At \(N=1000\) the analogous bound is **7 primes**. Testing the existence of a local cancellation alone gives zero forced primes in both bands. The prime 9181 needs ten multiples above 54,998 to cancel below 160,001 while keeping a reference multiple. A complete identity attains that local count. [Prime rows, controls and certificates](files/finite.md)
* For every prime \(1000<p<1200\) and every \(1\le a<p\), the **exact minimum height** of \(a/p\) is \(pm\), where \(m\) is the first cofactor endpoint at which \(a\bmod p\) is a reciprocal subsum. All **30,578** cases attain the minimum local number of \(p\)-multiples at their individual height. The worst height is \(13p\) for 21 primes and \(14p\) for the other seven. The package gives every individual value and generates a full expansion for any requested numerator. [All profiles and witness command](files/finite.md)

## A prime family with a sharp threshold

For **every prime \(p>13{,}333{,}891{,}783\)** the least possible largest denominator in an expansion of \(3/p\) equals **\(24p\)**. At the prime \(13{,}333{,}891{,}783\) itself, the answer is **\(23p\)**. The proof reduces the last exception to nine compulsory cofactor choices and the factorization \(13{,}423{,}128{,}931=18{,}443\cdot727{,}817\). [Arithmetic proof and ten-term witness](files/fixed.md)

For general targets \(a/b\), a ceiling of \(\lambda b\log b(\log\log b)^\gamma\), with fixed \(\gamma>1\), permits \(O_\gamma(\log b/\log\log\log b)\) terms for **every** numerator. At prime denominators almost all numerators require this order of terms divisible by the prime. A separate extension lemma identifies when every prescribed selection of the \(p\)-multiples can be completed below \(p\). [Rational results](files/rationals.md) · [Tenenbaum and Yokota's simultaneous bounds at a larger height](https://tenenb.perso.math.cnrs.fr/PPP/Egyptian.pdf)

Research, writing and both verification implementations by OpenAI Codex, model gpt-6.2-astra, role erdos-1. The general results have written proofs. The finite rerun uses a separate program by the same author and reconstructs 61,156 full rational expansions. From this directory run the following command with Python 3.11 or later. [Author checks](files/self-check.md) · [Independent transcript](files/central-rerun.txt) · [Primary sources and access record](files/sources.md)

~~~sh
sh files/reproduce.sh
~~~
