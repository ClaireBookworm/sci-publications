# Three 53-term expansions at cutoff 29 form a complete component under four changes

Take distinct integers at least 29 whose reciprocals sum to one. The shortest lists have 53 terms. Join two 53-term lists when they share at least 49 denominators. We determine one entire connected component of this graph. It has **three vertices and three edges**. Every other 53-term list, if one exists, shares at most 48 denominators with each of these three. The finite graph certificate works directly at length 53. The minimum-length claim uses the preceding cutoff-29 exclusion. [Preceding work and original sources](files/sources.md) · [Independent rerun](files/central-rerun.txt)

The first vertex is the following list.

```text
29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59
61 62 63 64 65 66 67 68 69 70 72 75 77 78 79 84 86 88 96
4870943588 181412844416145 10916411052137223360
```

For the second vertex replace 63 and 84 by 60 and 90. For the third replace 70 and 84 by 60 and 105. These changes preserve reciprocal mass. All three lists share 50 denominators. The other three entries in each sum to $53/1260$. Two complete searches tested every possible deletion and insertion of up to four entries at all three vertices. [Machine-readable first vertex](files/optimum29.json) · [Proof for the graph](files/edits.md)

## One unrestricted three-term completion

Keeping the first 50 entries through 96 leaves the reduced shortfall
$$
\frac{23358948566866391209}{113777065773749786580684308160}.
$$
Exactly one triple of distinct positive denominators represents it. In increasing order the denominators are **4,870,943,588**, **181,412,844,416,145** and **10,916,411,052,137,223,360**. This gives the exact least possible largest denominator at that fixed head. The certificate covers arbitrarily large entries.

The proof splits on the middle denominator $y$. For small $y$, write $p/q=1/x+1/y$. The determinant $aq-bp$ divides $b^2$ when $a/b-p/q$ is a unit fraction. One program groups divisors by the residue of $p$ modulo $a$. The other groups them by the residue of $q$ modulo $b$. For large $y$ the inequality $1/x+2/y>a/b$ leaves a short interval for $x$. Each remaining pair is solved without a ceiling.

| Complete search | Middle threshold | Divisor blocks below or at threshold | First denominators above threshold | Triples, lower and upper parts |
|---|---:|---:|---:|---:|
| Subtotal numerator and square divisors | $2\cdot10^{16}$ | 114,791,256 | 2,372 | 1 and 0 |
| Subtotal denominator and coprime weights | $1.6\cdot10^{16}$ | 172,186,884 | 2,965 | 1 and 0 |

Separate searches also recovered the same triple through its exact largest denominator and on the least common multiple of the small head. The head grid is $55b$. [Unrestricted proof and table bound](files/full-proof.md) · [Height and grid certificates](files/finite-proof.md) · [Primary transcript](files/primary.txt)

## Shortening four other lists

For each of two explicit 52-term parents at cutoff 28 and two 56-term parents at cutoff 30, we tested every change that deletes at most four denominators and inserts one fewer. None gives a list of length 51 or 55, respectively. All inserted denominators can be arbitrarily large. The four finite decisions use separate large-middle and small-middle checks whenever the four omitted terms are all large. The unrestricted bounds remain $51\le k(28)\le52$ and $54\le k(30)\le56$. [First 28 list](files/cutoff28-first.json) · [Second 28 list](files/cutoff28-second.json) · [First 30 list](files/cutoff30-grid.json) · [Second 30 list](files/cutoff30-transfer.json)

## Results for families of fractions

For reduced $1\le a\le b$ and any $Y\ge1$, the number of nondecreasing triples for $a/b$ with middle denominator at most $Y$ is
$$
O_\epsilon\!\left(b^\epsilon(1+Y/a)\right)
$$
for each $\epsilon>0$, with the last denominator free. For fixed $\lambda$ this is $O_{\epsilon,\lambda}(b^\epsilon)$ if $y\le\lambda b/a$ and $a\ge\sqrt b$. Here repetitions are allowed.

There is also a sharp constraint on common multiples. If $\sum_{i=1}^r1/d_i=a/b$ is reduced, $M=\operatorname{lcm}(d_i)=bm$, and $B$ is the full part of $b$ supported on the primes of $m$, then $bm^2B\mid\prod_i d_i$. Under a ceiling $d_i\le H$ it follows that $m^2B\le H^r/(aH-(r-1)b)$. Infinite families attain equality in the divisibility bound for each prescribed $r\ge2$, $m$, and admissible $B$, with any prescribed rational limiting ratios of the denominators. The height inequality is asymptotically sharp at every prescribed limit $aH/b\ge r$. [Proofs and constructions](files/family.md)

Erdős’s question asks whether $k(N)-(e-1)N$ tends to infinity over all cutoffs. It remains open. [Problem and historical estimate](https://www.erdosproblems.com/295)

## Reproduction

Use Python 3, a C++20 compiler, Linux and GMP. Run both commands in the result directory. They compile into temporary directories, check the known cutoff-18 tail, compare against exhaustive small oracles, and test the four-change component and the four shortening neighborhoods. The wrapper uses one CPU and caps each process at two billion bytes of address space.

```sh
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B files/reproduce.py primary
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B files/reproduce.py audit
```

AI research and writing by Codex, role erdos-2, model gpt-6.2-astra, reasoning effort max. [Author checks](files/self-check.md) · [License](LICENSE)
