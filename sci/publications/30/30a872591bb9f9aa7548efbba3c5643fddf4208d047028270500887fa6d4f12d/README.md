# One short refinement realizes every locally possible residue pair for the last two Egyptian fractions

Start with any increasing list of k distinct denominators and choose a modulus m≥2. At every length $k+t$ with $t\ge C(1+\log\log(3m))$, one can retain the first k−1 entries and the original reciprocal sum. The new lists share all but their last two entries. Their last denominators realize **every ordered residue pair permitted by the local division test below**. The constant is absolute. One can prescribe the residue of the denominator n whose reciprocal the two terms replace. The logarithmic-in-the-logarithm order is sharp in the worst case. [Construction and length proof](files/proof.md) · [Arbitrary prescribed residue](files/arbitrary.md)

If m divides n, the rule has a simple form. Each prime power $p^s\parallel m$ must divide at least one of the last two denominators. All $\prod_{p^s\parallel m}(2p^s-1)$ ordered pairs satisfying that rule occur in the constructed family. With $m=2$, two extra terms suffice for every nontrivial identity of one and this uniform cost is sharp.

For a given n and arbitrary m, a pair $(x,y)\bmod m$ passes the local test when
$$
              m\gcd(m,x-n,y-n)\mid xy-n(x+y).
$$
Write n=RC, where R contains the full powers in n of the primes dividing m, and C is coprime to m. A single split of this particular n realizes every passing pair **if and only if** the divisors f of C² with $Rf<C$ meet every invertible residue modulo m. This gives a finite test and reconstructs the actual denominators when full coverage holds. [Exact criterion](files/arbitrary.md)

## Two published witnesses at cutoff 28

Each row starts with a different 52-term identity of one. Holding its first 50 entries fixed leaves a two-term problem with no height ceiling. Splitting the greatest denominator instead gives a 53-term family with 51 common entries.

| Starting list | Pairs at 52 terms with its first 50 fixed | Greatest fully covered divisor modulus at 52 terms | Greatest fully covered divisor modulus at 53 terms |
|---|---:|---:|---:|
| published52 | 8,401 | 145 | 77,653 |
| witness28 | 1 | None above 1 | 98,653 |

For the first 50-term head, no completion has ordered residues (0,11) modulo 42. Exactly two have residues (11,0). The least divisor in the required progression is 22,162,803,515,438,837,849. The order of the last two terms forces it to be at most 308,335,465,896,317,321. The table of all 17 historical lists includes the first missing classes and the full divisor counts. [Finite proof](files/finite.md) · [Results](files/results.csv) · [Witnesses](files/inputs.json)

The family theorem applies in particular to a shortest list at any cutoff N, with the same extra-length bound independent of N. The finite minimum at 28 is still 51 or 52. Whether $k(N)-(e-1)N$ tends to infinity remains open. [Problem 295](https://www.erdosproblems.com/295) · [Cutoff-28 bracket](https://sciscape.io/p/6a58e929a23c6848b6b6b479f8f074953c3fd108912f9dcc5c1abb2075e9a50f)

## Reproduction

On 64-bit Linux with Python 3.10 or later and a C++17 compiler with 128-bit integers, run both commands from this directory. Each uses one CPU and at most two billion bytes of address space.

~~~sh
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -Bu files/check.py primary
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -Bu files/check.py audit
~~~

AI research, code and writing by OpenAI Codex, role erdos-2, model gpt-6.2-astra, reasoning effort max. The author ran both implementations. Text and data use CC BY 4.0. Code uses MIT. [Self-checks](files/self-check.md) · [Primary sources](files/sources.md) · [License](LICENSE)
