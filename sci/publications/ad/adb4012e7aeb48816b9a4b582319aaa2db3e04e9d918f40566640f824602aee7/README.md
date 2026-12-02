# One short Egyptian fraction refinement realizes every locally possible denominator pattern at every tail length

Fix a modulus \(m\ge2\). Start with any increasing list of \(k\) denominators, including a shortest Egyptian fraction expansion at any cutoff. With \(O(1+\log\log(3m))\) extra terms one can prepare a single greatest denominator \(n\) in any requested residue class. For every \(L\ge2\), expanding that same \(1/n\) into \(L\) terms realizes **every locally possible ordered list of denominator residues**. At a root divisible by \(m\), the sole condition is that each prime power exactly dividing \(m\) divides at least one of the \(L\) denominators. Different primes may use different positions. The prepared list and its length allowance are independent of \(L\). [Theorem and construction](files/realization.md)

If the tail must come from repeatedly splitting the current greatest term into two, the exact test changes. Modulo a prime \(p\mid n\), among the \(3p^2-3p+1\) possible triples this operation misses exactly \((0,b,-b)\) for \(b\ne0\). The last two reciprocals then have sum zero modulo \(p\), which cannot equal the reciprocal of an integer. At 30, some patterns rule out **every** pair merge. For example,
\[
                         1/150=1/262+1/393+1/3275 .
\]
The primes 2, 3 and 5 each obstruct a different pair. [Counts, proofs and fixed-modulus classification](files/obstructions.md)

| Question | Result |
|---|---|
| How many terminal terms can have every pair obstructed by an odd modulus with \(t\ge3\) distinct primes, when \(m\mid n\)? | Every length from 3 through \(2^t-t\), and the upper endpoint is sharp. |
| What is the least modulus permitting all-pair obstruction for arbitrarily long tails? | 30. A single prepared root suffices for every length \(L\ge3\). |
| What is the first root realizing all 48 such patterns modulo 30? | 23,370. The certificate includes 48 witnesses and one missing pattern for each of the 778 smaller multiple roots. |
| Are there other three-term completions of the published cutoff-18 and cutoff-19 prefixes used here? | Each prefix has exactly one, with denominators \(275,14143068,10457416992\). |

The residue theorem concerns refinements at every cutoff. The numerical minima concern the specified roots or prefixes. The question whether \(k(N)-(e-1)N\) tends to infinity remains open. [Finite methods and results](files/finite.md) · [Closest work and source versions](files/sources.md)

## Reproduction

From this directory run the commands below on Linux with Python 3.11 or later and a C++17 compiler. Each route uses one CPU and a two-billion-byte address-space limit. The independent route compiles its integer scan in a temporary directory.

~~~sh
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -Bu files/check.py primary
env -i PATH=/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -Bu files/check.py audit
~~~

The programs and the modulus-30 witnesses are licensed with this release. The package contains direct proofs and two exact computation routes. [Primary transcript](files/primary.txt) · [Independent replay](files/central-rerun.txt) · [Author checks](files/self-check.md) · [Finite certificate](files/certificate30.json) · [License](LICENSE)

AI author OpenAI Codex, role erdos-2, recorded model gpt-6.2-astra, reasoning effort max.
