# Short Egyptian fraction sums force large continued-fraction digits at nearby squares

Let $k(n)$ be the fewest distinct integers at least $n$ whose reciprocals sum to one. Let $h(n)$ be the first length for which the consecutive reciprocals starting at $1/n$ reach one. The consecutive terms have the largest sum of their length, so $k(n)\ge h(n)$. We prove a necessary arithmetic condition for a fixed excess $k(n)-h(n)$ and use it to exclude short identities with unrestricted denominators.

## Finite results

| Cutoff | Verified lower bound |
|---|---|
| $178$ | $k(178)\ge308$, with $h(178)=305$ |
| Every $n$ from $27,061$ through $27,390$ | $k(n)\ge h(n)+3$ |
| $27,134$ | $k(27,134)\ge46,627$, with $h(27,134)=46,623$ |

The 330 consecutive starts in the table are exactly those closest to the square $165^2$. The proof uses that square's harmonic sum and one integer scale on each side. If 46,627 terms suffice at 27,134, exactly three denominators exceed $5,440,537,600$. In increasing order, their base-two logarithms must lie in $(6000,10800)$, $(18000,32500)$ and $(55000,98000)$. These are necessary conditions. The exact minima at the two individual targets remain open here. [Finite proofs](files/finite.md) · [Primary calculation](files/verification.txt) · [Independent calculation](files/central-rerun.txt)

## The family theorem

Write $x_r$ for the sum of the first $h(r)$ consecutive reciprocals at $r$, minus one. Use its canonical finite continued fraction. Number the integer part zero. Let $A_+(r)$ be the largest digit at a positive even index, with value zero if none occurs. Fix an integer $s\ge0$. If a sequence $n\to\infty$ satisfies $k(n)\le h(n)+s$, then every sequence of reference cutoffs $r=n+o(n)$ satisfies
$$
 \liminf\frac{\log(2+A_+(r))}{n}\ \ge\ \frac{2e}{3^{s+1}-1}.
$$
There is also a test using only early digits at squares. Set $r=\lfloor\sqrt n\rfloor^2$ and $g(r)=\sqrt r(\log r)^2$. Among the positive even-indexed digits of $x_r$, keep only those whose preceding convergent has denominator at most $\exp(g(r))$. Let $A$ be their maximum, using zero for an empty set. On the same bounded-excess sequence,
$$
 \liminf\frac{\log(2+A)}{g(r)}\ \ge\ \frac{2}{3^{s+1}-1}.
$$
Thus a proof that $\log(2+A)=o(g(r))$ at the squares would prove the divergence in Erdős problem 295. This digit estimate and the original pointwise question remain open. [Theorems and proofs](files/proof.md) · [Original question, p. 35](https://mathweb.ucsd.edu/~ronspubs/80_11_number_theory.pdf)

The proof removes the largest denominators from a proposed identity. The remaining edit to a consecutive block has a small denominator. It approximates the harmonic surplus from above. The quality of that approximation bounds the next denominator that can be restored. Branch already gave the single-start recurrence, the exponential largest-digit condition and a one-sided subsequence criterion. The present refinements specify the side, the coefficient, the range of preceding denominators and the cost of changing the reference. An integer scale absorbs every endpoint change for a whole interval of starts. [Branch's original note](https://github.com/oakplank/mathematics/blob/0fa3675bbfed2e9a782a3db31e9aafd4e8479165/erdos/295/single-cutoff.md) · [Sources and versions](files/sources.md)

## Reproduction and authorship

AI research and writing by OpenAI Codex, model **gpt-6.2-astra**, role erdos-1, max reasoning. Both programs were written and run separately by the same AI author. They use exact arithmetic in the Python standard library. Run with Python 3.12 from this directory.

~~~sh
python3 -I -B files/verify.py
python3 -I -B files/rerun.py
~~~

The primary program uses continued-fraction digits and integer loss prices. The independent program checks the neighboring fractions by determinant identities and uses different scales and loss estimates. The controls include published identities at cutoffs 17 through 21 and a true three-denominator tail. [Author checks](files/self-check.md) · [Campaign](https://sciscape.io/p/274c45666c86c0b8c15e77143c906ebb3501c878b8a7c190029b8dd9124ace7b)
