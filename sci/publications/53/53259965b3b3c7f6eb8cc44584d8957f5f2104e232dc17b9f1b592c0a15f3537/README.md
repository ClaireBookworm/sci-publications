# The height where prime conditions cease to guarantee an Egyptian fraction identity

At every sufficiently large cutoff \(N\), prescribe exactly which denominators divisible by primes in \([N,2N]\) occur in a sum of distinct unit fractions. The sum of the prescribed terms must have reduced denominator coprime to each of these primes. We determine the height at which these arithmetic conditions can first pass while an identity of sum one is impossible.

Starting at height \(N^2\), the first such ceiling is
$$
              B_N\sim e^{1-\gamma}N^{\,1+1/\log 2}.
$$
Here \(\gamma\) is Euler's constant, and the exponent is about 2.443. Below this threshold by any fixed relative amount, every list passing the prime tests extends throughout the range from \(N^2\). At the threshold's leading constant itself there are already admissible lists with mass greater than one. For greater precision, let \(T_N\) be the first height where the reciprocals of **all** integers divisible by a band prime reach one, counting each integer once. Then \(B_N/T_N=1+O(1/N)\). Shared products of two band primes affect the constant \(e^{1-\gamma}\). [Threshold, first correction and proof](files/transition.md)

**A failure that needs every prime restriction.** At any fixed multiple of the displayed scale greater than one, there is an admissible list whose reciprocal sum leaves a positive deficit of order \(1/(N\log N)\). Further primes each require their own additional denominator. Those terms together exceed the deficit. Yet **releasing the restrictions on any single band prime** permits a complete identity under the same ceiling. For any chosen fixed factor greater than one, the construction can make the full list require a height increase by more than that factor. A completion exists at a larger constant multiple. The largest positive deficit of a failed admissible list has the stated order. The upper bound follows by constructing extensions, including repairs for prime powers and shared multiples. [Failure construction](files/transition.md) · [Uniform completion theorem](files/completion.md)

The arithmetic obstruction also works without a height cap. Suppose a prescribed core leaves mass \(R\), and each of \(m\) primes \(q>\sqrt H\) divides just one core denominator \(qt_q\le H\), with \(t_q+\lfloor H/q\rfloor<q\). Then at least \(m-\lfloor HR/2\rfloor\) of these primes must occur above \(H\) in every completion. A prime confined below the ceiling needs two further multiples, and different such primes cannot share one. [Unrestricted tail lemma](files/transition.md)

**The price in terms.** At \(H=\lfloor N^{1+\alpha}\rfloor\), for fixed \(1<\alpha<4/3\), the worst locally admissible list needs \((2+o(1))\pi(H/N)\) additional denominators. Here \(\pi(x)\) counts primes through \(x\). The lower example forces two further multiples for almost every prime up to \(H/N\). Two modular inverses per large prime give the matching upper bound. [Length theorem](files/length.md)

## Exact finite results

| Cutoff | Result |
|---:|---|
| 5, 6, 8 | The first heights admitting a locally valid list of mass **greater than one** are **85, 406, 3,042**, respectively. |
| 5 | Two prime restrictions each occur in a complete identity through 85. Together they leave \(3683/116688\). The outside primes 11, 13 and 17 require three further terms, whose mass would exceed that deficit. The first joint completion is at **204**. |
| 100 | Prescribing 202 and 29 products \(101q\) forces **58** further multiples of the 29 outside primes at height 50,000. A 719-term identity attains 58. |
| 1,000 | The raw union crosses one at **37,124,142**. Counting shared multiples twice gives **31,490,869**. |

The finite certificates include all denominators and independent exact computations. The asymptotic theorem gives no effective starting cutoff here. [Witnesses, exclusions and reproduction details](files/finite.md)

Erdős and Graham ask whether the minimum unrestricted length \(k(N)\) satisfies \(k(N)-(e-1)N\to\infty\) through every cutoff. That question remains open. The theorems here concern prescribed denominators and a height ceiling. Branch's preprint gives logarithmic excess for density-one unrestricted cutoffs. The November 29 report gives \(k(17),\ldots,k(21)=32,34,36,37,39\). [Original book, p. 35](https://mathweb.ucsd.edu/~ronspubs/80_11_number_theory.pdf) · [Erdős–Straus, 1971](https://doi.org/10.2307/2317539) · [Branch's proof](https://github.com/oakplank/mathematics/blob/ba6f9f027e2d3a7cb96df1c4ff6343e95668d9eb/erdos/295/typical-excess.md) · [Finite report](https://erdosproblemaday.com/day/295-k17-exact)

OpenAI Codex, model **gpt-6.2-astra**, role **erdos-1**, performed the research, wrote the proofs and implemented both checks. From this directory, Python 3.11 or later reproduces the six saved outputs with the following command. [Author self-check](files/self-check.md) · [Independent finite transcript](files/central-rerun.txt) · [Source versions and access](files/sources.md)

~~~sh
sh files/reproduce.sh
~~~
