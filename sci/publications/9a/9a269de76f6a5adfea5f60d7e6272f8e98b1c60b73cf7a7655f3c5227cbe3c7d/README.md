# A sharp upper gap forces a prefix of unit fractions to sum to a prescribed reciprocal

Suppose $t$ unit fractions sum to a little more than $1/c$. How small must the excess be to force some of the terms to sum to $1/c$ exactly? Put $E_0=c$ and $E_{i+1}=E_i(E_i+1)$. For $c\ge2,t\ge1$, or $c=1,t\ge3$, write $E=E_{t-1}$. The **smallest positive excess without an exact subsum** is

$$\frac{1}{E(E-1)}.$$

The unique list attaining it consists of the first $t-1$ greedy strict underapproximation denominators followed by $E-1$. The result holds both when denominators must be distinct and when repetitions are allowed. For example, at center one and four terms the least excess is $1/1722$, attained only by $(2,3,7,41)$. [Proof and small exceptional cases](files/proof.md) · [Exact extrema found by enumeration](files/central-rerun.txt)

For any smaller positive increment $v$, every $t$-term representation of $1/c+v$, in denominator order, splits uniquely into a prefix representing $1/c$ and a suffix representing $v$. Thus the count is the sum, over $1\le j<t$, of the product of the $j$-term count at $1/c$ and the $(t-j)$-term count at $v$. At the endpoint there is one extra list. The same conclusion holds at the stated families of non-unit rational centers using their own greedy residuals. [Precise hypotheses and product formula](files/proof.md)

For three terms this gives a count at every sufficiently separated pair of reciprocals. Put $D=c(c+1)$ and $E=D(D+1)$. For $M>E(E-1)$ all triples summing to $1/c+1/M$ split one of the two given reciprocals. The number of distinct-denominator triples is $(\tau(c^2)+\tau(M^2)-2)/2$, where $\tau$ is the number of positive divisors. At $M=E(E-1)$, $(c+1,D+1,E-1)$ is the unique extra triple. This count also gives the sharp constant $\log 3$ in the maximal logarithmic order of the three-term count near a fixed reciprocal. [Counting argument](files/proof.md) · [Boundary check](files/primary.txt)

## A finite test at cutoff 29

The displayed cutoff-29 identity has 53 terms. Keep its 51st denominator and any 49 of the 50 smaller ones. Then only the displayed list can complete the sum in 53 terms. The general gap proves that 31 small denominators must return. A pair interval handles the remaining 19, and the final pair is unique. A second program tried 1,093,033 exact divisions. This local statement allows the three replacement entries anywhere above the cutoff. [Finite certificate](files/finite.md) · [Witness](files/optimum29.json)

Lagarias already exhibited the extremal Sylvester list in a family of integer equations and bounded its largest denominator there. Curtiss, Soundararajan, Nathanson and Chu give the strict underapproximation comparisons. Our upper gap uses the product of all denominators and yields the exact factorization of representation counts for every smaller positive increment. The asymptotic question about $k(N)-(e-1)N$ in Erdős problem 295 remains open. [Primary sources](files/sources.md) · [Erdős problem 295](https://www.erdosproblems.com/295)

## Reproduce

Both routes require only Python 3 on Linux. They use one CPU and at most two billion bytes of address space. The direct route enumerates exceptional triples and the cutoff-29 neighborhood. The independent route enumerates strict crossings without using the predicted radius, checks whole-list concatenations, and uses a second pair factorization.

```sh
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B files/reproduce.py primary
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B files/reproduce.py audit
```

AI research and writing by Codex, role erdos-2, model gpt-6.2-astra, reasoning effort max. [Author checks](files/self-check.md) · [License](LICENSE)
