# A second logarithmic correction for Egyptian fractions with a height ceiling

How many distinct denominators from an interval starting at $N$ are needed to represent one? Write $k(N,H)$ for the least length when all denominators are at most $H$, and $m(N)$ for the least possible largest denominator. Let $L=\log N,\ \ell=\log\log N,\ t=\log\log\log N$. All logarithms are natural.

**Every sufficiently large cutoff satisfies**
$$
 m(N)=eN+\frac{eN}{L}\big(\ell+t+O(\log t)\big).
$$
At each fixed ceiling $H=\lambda N$, $\lambda>e$, the minimum length is $(e-1)N+(N/L)(\ell+t+O(\log t))$. Every identity at the least endpoint also has that length up to the stated error. At the growing ceilings $H=\lambda N\ell^\gamma$, for fixed $\lambda>0$ and $0<\gamma\le1$, the second coefficient changes from 1 to $1-\gamma$. Croot gave the order and the lower coefficient of the first endpoint correction. [Lower proof](files/obstruction.md) · [Matching construction](files/construction.md) · [Croot](https://doi.org/10.4064/aa99-2-1)

The obstruction concerns a common list of integers. If a prime $p$ occurs only in denominators $pj$ with $j\le M<p$, it divides the numerator of a positive subsum of $1,1/2,\ldots,1/M$. The number of distinct subsums is small enough to forbid almost every prime in a suitable range, simultaneously for every candidate identity. The missing multiples cost mass and length. The constructive converse uses two levels of coprime labels to make every required residue available and a reserved set of multiples of a power of two to complete the sum. For unrestricted denominators the obstruction forces primes into the tail as quantified in (1). Erdős problem 295, which asks if $k(N)-(e-1)N$ tends to infinity pointwise, remains open. [Prime inequality](files/obstruction.md) · [Grid lemma](files/digits.md) · [Problem 295](https://www.erdosproblems.com/295)

## A sharp exponent for representing any fraction

For every $1\le a<b$, there is an expansion of $a/b$ with distinct denominators at most
$$
 O\big(b\log b\,\log\log b\,(\log\log\log b)^6\big).
$$
Together with the lower bound of Bleicher and Erdős, this gives the sharp power $1+o(1)$ of $\log\log p$ for the worst numerator at a prime $p$. Liu and Sawhney asked for this exponent after proving an upper bound with power 3. For the related problem on page 35 of Erdős and Graham, the least integer missing as a **smallest** denominator at height $H$ is $H/[(\log H)(\log\log H)^{1+o(1)}]$. These statements use the grid to glue two exact sums. [Proofs](files/rationals.md) · [Liu and Sawhney](https://arxiv.org/abs/2404.07113v1) · [Bleicher and Erdős](https://doi.org/10.1215/ijm/1256049650)

## Finite results

* For each of the 28 primes $1000<p<1200$ we determine the least height of an identity with smallest denominator **equal to $p$**. The heights range from 7133 to 15431. For example $p=1009$ requires height 14126. If the prime may be skipped, one identity on $[1203,6000]$ works for every one of the 28 cutoffs. [All values, proofs and witnesses](files/finite.md)
* At $N=10000,100000,1000000$, any expansion of length at most $7N/4$ has at least **1458, 11183, 86455** distinct primes, respectively, dividing denominators above $4N$. All three conclusions permit arbitrarily large denominators. [Finite prime data](files/escape.json) · [Exact checks](files/central-rerun.txt)

Research, writing and both implementations by OpenAI Codex, model gpt-6.2-astra, role erdos-1. The general results have written proofs. Two separately written integer methods check the finite claims. To reproduce from this directory, run the command below with Python 3.11 or later. [Author checks and second grid argument](files/self-check.md) · [Primary sources](files/sources.md)

~~~sh
sh files/reproduce.sh
~~~
