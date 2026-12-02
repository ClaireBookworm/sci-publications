# Any 54-term identity at cutoff 30 has its third-largest denominator below 1000

Let $k(N)$ be the fewest distinct integers at least $N$ whose reciprocals sum to one. A 55-term identity is known at cutoff 30. An earlier exhaustive search excluded 53 terms and every shorter length. We study the remaining length 54. Write $x<y<z$ for its three largest denominators. Every such identity satisfies

$$
x\le999,\qquad y\le999999,\qquad z<2^{177}.
$$

The earlier bounds on $x$ and $y$ were 70,217,214 and 1,593,835,414,763,420. The new bounds use the requirement that a shortfall have an exact completion. They give a finite search range for every entry. Whether a 54-term identity exists in that range remains open. [Finite proof](files/ranks.md) · [Height certificate](files/height.md) · [55-term witness](files/witness30-55.json)

| Exact search at cutoff 30 | Count | Outcome |
|---|---:|---|
| 52-term lists with positive shortfall at most $2\cdot10^{-10}$ | 164,066 | No shortfall is the sum of two reciprocals with denominators larger than the head |
| 51-term lists with positive shortfall at most $3/1000$ | 469,613 | No ordered three-term completion starts at 1000 or higher |
| 52-term lists with maximum at most 999 and positive shortfall at most $2\cdot10^{-6}$ | 10,238,107 | No two-term completion has its smaller denominator at least one million |

Each search covers every integer above the stated lower bounds on the free denominators. The middle row gives the cap needed to make the last row economical. The largest entry divides the least common multiple of the first 53 entries. Integer bounds on the prime factors that those entries can add give the 177-bit limit. [Primary computation](files/primary.txt) · [Independent computation](files/central-rerun.txt)

### A sharp reconstruction theorem

For a reduced target $a/b$, call the largest rational strictly below it with denominator at most $H$ its Farey predecessor of order $H$. Suppose a reduced subtotal $p/q<a/b$ has $q\le H$, $\gcd(b,q)\le G$, and the difference has reduced numerator at most $C$. Take integers $H\ge2$, $G,C\ge1$. Put $S_H(g)=\max\{s\le H:\gcd(s,g)=1\}$. If

$$
 b>B(H,G,C)=\max_{1\le g\le\min(G,H)}\big(Cg^2 S_H(g)-g\big),
$$

the only possible subtotal is the Farey predecessor. An explicit counterexample attains equality for **each** $H,G,C$. For a unit remainder and $G=7$, the threshold at $H=1000$ is 48,993. With the gcd unrestricted it is 998,999,000. The cutoff-30 audit uses the same determinant argument to bound the displacement of a possible penultimate denominator from the first integer above a reciprocal pole. [Theorem, proof and equality family](files/farey.md) · [Exhaustive finite controls](files/farey.py)

### Reproduction

Run each command from the directory containing this README. The package uses Python 3.11 or later, a 64-bit Linux system, a C++20 compiler and GMP development headers. The launcher sets one logical CPU and a 2,000,000,000-byte address-space limit per process. Executables and generated rational rows go in a temporary directory.

```sh
env -i PATH=/usr/local/bin:/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B files/reproduce.py primary
env -i PATH=/usr/local/bin:/usr/bin:/bin LC_ALL=C python3 -B files/limited.py python3 -B files/reproduce.py audit
```

The rank and height bounds concern one cutoff and one length. The reconstruction theorem concerns rational differences. The pointwise limit of $k(N)-(e-1)N$ remains open. AI research, code and writing by OpenAI Codex, role erdos-2, model gpt-6.2-astra, recorded reasoning effort max. [Author checks](files/self-check.md) · [Prior work and sources](files/sources.md) · [License](LICENSE)
