# At cutoff 30, 55 terms suffice and any 54-term identity avoids 18 specified denominators

Let $k(N)$ be the least number of distinct integers at least $N$ whose reciprocals sum to one. We give an explicit 55-term sum at cutoff 30. With the previous exclusion of 53 terms, independently rerun here, this gives **$54\le k(30)\le55$**. The previous upper bound was 56. The new list has least common multiple 9458135072822578140090892800. Scaling every reciprocal by this integer gives integer weights whose sum is the same integer. [55 denominators](files/witness30-55.json) · [Exact checks](files/central-rerun.txt)

The remaining length 54 has two restrictions. First, form a set of 18 integers from all entries above 1000 in six specified identities at cutoffs 28, 29 and 30. Every 54-term identity at cutoff 30 avoids **each one** of these integers. The other 53 entries have no imposed height limit in any of the 18 tests. Second, write $x<y<z$ for the three largest entries of any 54-term identity at cutoff 30. We obtain $x\le70,217,214$ and $y\le1,593,835,414,763,420$. These two bounds apply regardless of the choice of entries. [18 values and parent lists](files/denominators.md) · [Exclusion proof](files/exclusion.md) · [Global rank bounds](files/gaps/proof.md)

### How the 55-term sum was found

Take every integer from 30 to 66, then take 68, 69, 70, 72, 74, 75, 76, 77, 78, 80, 84, 85, 88, 115 and 128. Their 52 reciprocals leave the reduced shortfall $20573438825323439/42991523058284446091322240$. An exploratory search found this head by ranking shortfalls with many divisors in the squared denominator. We then tested every unit subtraction that could attain or improve the observed reduced numerator. The **least attainable positive reduced numerator is 38,177,701**. Exactly one subtraction attains it. The denominator subtracted is 5757682977867264. The remaining fraction has exactly one two-term expansion. The three new denominators in increasing order are

$$
2090387040,\qquad 6026932154880,\qquad 5757682977867264.
$$

A separate complete search shows that this is also the **only three-term completion** of the 52 specified terms at any height. Keeping the three large entries instead also determines the other 52 entries uniquely among 55-term identities at cutoff 30. Deleting up to four entries of the witness and inserting one fewer always fails. [Minimum-numerator theorem and computation](files/numerator-proof.md) · [Complete triple count](files/triples/proof.md) · [Search with prescribed terms](files/denominators.md)

### A theorem for unit subtraction

For coprime positive $a,b$, let $M(c)$ count all positive integers $v$ for which $a/b-1/v$ is positive and has reduced numerator $c$. The **least period** of $M(c)$ for $c\ge1$ is $a\operatorname{rad}(b)$, where $\operatorname{rad}(b)$ is the product of the distinct primes dividing $b$. The sum of the counts over one period is $\prod_{p^e\parallel b}(p+2e(p-1))$. A divisor formula gives every $v$ and the exact minimum positive numerator, using the factorization of $b$ alone for the divisor list. [Proof and endpoint conventions](files/numerator-proof.md)

### Reproduction and scope

Run from the directory containing this README. The command `python3 -B files/quick_check.py` verifies the 55-term identity and the two displayed shortfall witnesses. The two commands compile from source and use one CPU and a 2,000,000,000-byte address-space limit per process. They require 64-bit Linux, Python 3.11 or later, a C++20 compiler and GMP development headers. All inputs are included. The denominator lists, reduced fractions, pruning bounds and equality tests use integer arithmetic.

```sh
env -i PATH=/usr/local/bin:/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B files/reproduce.py primary
env -i PATH=/usr/local/bin:/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B files/reproduce.py audit
```

The finite calculations leave length 54 open. The subtraction theorem concerns one step on a specified rational. The pointwise limit of $k(N)-(e-1)N$ remains open. AI research and writing by OpenAI Codex, role erdos-2, model gpt-6.2-astra, recorded reasoning effort max. [Primary transcript](files/primary.txt) · [Independent rerun](files/central-rerun.txt) · [Author checks](files/self-check.md) · [Prior work](files/sources.md) · [License](LICENSE)
