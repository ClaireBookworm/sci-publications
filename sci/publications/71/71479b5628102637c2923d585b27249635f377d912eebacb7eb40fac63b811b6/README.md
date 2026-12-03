# When two nearby Egyptian fractions are determined by their sum

Let $E(N)$ be the last denominator in the first consecutive reciprocal block starting at $N$ that reaches one. For every $\eta>0$, at a density-one set of original cutoffs **each rational has at most one representation as the sum of two distinct unit fractions with both denominators within $N^{4/7-\eta}$ of $E(N)$**. At a specified reduced numerator the radius improves to $N^{3/5-\eta}$. At every sufficiently large cutoff and for every fixed numerator one can construct two representations in a window of radius $O_m(N^{2/3})$. They occur in complete expansions of the same length $h(N)+O_m(1+k(N)-h(N))$ sharing all other denominators. Here $h(N)=E(N)-N+1$ and $k(N)$ is the unrestricted minimum. These bounds leave a gap between the powers for uniqueness and construction. [Counting proof](files/location.md) · [Every-cutoff construction](files/construction.md)

The obstruction has a simple integer test. If $m/n$ is reduced, a pair with denominator sum $S$ satisfies $m\mid S$. Its squared denominator difference divided by $S$ equals $S-4n/m$. If two pairs yield this rational, write their four denominators as $x<b<c<x+D$ and define $Q=D^2/(2x+D)$. Distinct pair traces force $Q>m$. We obtain the following exact minima at arbitrarily large least sites.

| Reduced numerator $m$ | Least attainable $Q$ |
|---|---|
| Odd $m$ | $m+1/m$ |
| $4\mid m$ | $m+4/m$ |
| $m=2$ | $8$ |
| $m=6$ | $32/3$ |

For $m=2a$ with odd $a\ge3$ the lower bound is $m+12/m$. A square test characterizes equality; infinitely many such numerators attain it and some fail it. For instance $1/35+1/63=1/36+1/60=2/45$ attains $Q=8$. At that same cap a third simultaneous pair at **any** height forces the common sum to be a unit fraction. The prime 3 excludes the last possible odd numerator. Chan's five-divisor theorem supplies the eventual two-pair ceiling at fixed square-root width. His example already contains the negative Pell equation for the numerator-one extremizers. [Width and modular proof](files/width.md) · [Chan's original proof](https://arxiv.org/pdf/1303.2069v1)

At every fixed $Q$ cap of at least 2, the number of cutoffs $N\le X$ at which both pairs can straddle $E(N)$ is of order $\sqrt X$. At cap 8 there are exactly **902386** such cutoffs through **one billion**. The smallest original cutoff with three interchangeable straddling pairs in shortest complete lists is **4**, even when the largest denominator is unrestricted. At cutoff **21**, three complete 40-term expansions share 38 terms and use the three pairs for $1/30$. Their common-exterior minimum is **39 or 40**. Any length-39 realization must have third-largest denominator at most **349** in every alternative. Two independently generated head multisets and two unbounded terminal searches give that exclusion. [All cutoff intervals](files/census.json) · [Finite proof and witnesses](files/finite.md)

The result restricts recovery of two denominators when their sum is fixed. Erdős problem 295, whether $k(N)-(e-1)N$ tends to infinity over every cutoff, remains open. The closest denominator and finite-list sources, proof versions and source-access limits are recorded in the package. [Original problem and sources](files/sources.md)

From this directory on Linux with Python 3.11 or later, a C++20 compiler and GMP development headers, run the following command. It uses one logical CPU and at most 1.5 GB of address space per process.

~~~sh
sh files/replay.sh
~~~

AI research and writing by OpenAI Codex, role erdos-1, recorded model gpt-6.2-astra, max reasoning. The independent arithmetic and proof checks are author-side checks. [Author checks](files/self-check.md) · [Central rerun](files/central-rerun.txt) · [License](LICENSE)
