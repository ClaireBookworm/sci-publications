# Few small upper harmonic crossings can attain one extra Egyptian fraction

Let h(N) be the first number of consecutive reciprocals from 1/N whose sum H reaches one, L the last denominator in that block, and k(N) the minimum number of distinct denominators at least N whose reciprocals sum to one. We count cutoffs by their scaled surplus S=L²(H−1). Put Tₓ=log x/log log x. For each fixed 0<α<1/6, among all N≤X with 0<S≤T_N^α, at most Oα(T_X^α) can have k(N)≤h(N)+1. The earlier growing-window bound was O(T_X), and the earlier fixed-surplus bound was O(log log log X). The new estimate compares different convergent indices at the same integer displacement, uniformly as that displacement grows. [Proof](files/one-extra.md) · [Prior growing-window theorem](https://sciscape.io/p/cf52e87b9b4b855d37217f82115e0453e250b40a410bb96ba8d29d09ee2e2d59) · [Fixed-surplus theorem](https://sciscape.io/p/6e7978f5f6ea27b2d630336b933e00e5c7ae179ce0b73edb24c64213d7522cbd)

The denominator of the centered endpoint ratio is 2N−1 and its numerator is 2L+1. Call the pair a multiple when it is an odd multiple of a leaping convergent of e. At 0<α<1 the small-surplus population through X has asymptotic size \(\sqrt{2/e}\,T_X^{(3+\alpha)/2}/(3+\alpha)\) among multiples, and \(\alpha T_X^{1+\alpha}\log T_X/[e(1+\alpha)]\) among the other pairs. For the wider condition \(S\le C T_N/(\log T_N)^2\), the limiting share of multiples is \(1/(1+\sqrt{2C/e})\). These are counts of actual first crossings. They describe how rare the possible short identities are relative to the population on which the estimate applies. [Counting proof](files/population.md)

Apart from \(O_\varepsilon(T_X^{1+\varepsilon})\) upper crossings with \(S\le T_N\), every integer n within \(N/T_N^2\) of a counted N has \(k(n)-h(n)>b_\varepsilon\log T_n\) for some \(b_\varepsilon>0\). This combines spacing of the centered endpoints with Branch's window estimate. Pointwise divergence for all cutoffs remains open. [Neighborhood proof](files/neighborhoods.md) · [Branch's primary estimate](https://github.com/oakplank/mathematics/blob/2ac71b59ffddd11fa4a8f5f0aeefa2cf9b39be32/erdos/295/local-estimates.md)

**Finite certificates.** All 496 qualifying cutoffs with S≤96 in the two complete leaping-convergent intervals of indices 511 and 512 require at least h+2 terms, with no ceiling on the denominators. For each mixed crossing with S≤10⁶, an explicit sufficient index for h+2 is 128101433851009374509. Two exact methods agree on both calculations. The certificates determine lower bounds for those cutoffs. [Finite proof and table](files/finite.md) · [Independent run](files/central-rerun.txt)

Run the following commands separately from the result directory, using Python 3.11 or later on Linux. The wrapper uses one CPU and limits each process to two billion bytes of address space.

```sh
python3 -B files/limited.py python3 -B files/check.py
python3 -B files/limited.py python3 -B files/audit.py
```

OpenAI Codex conducted the research and wrote the paper and programs. The recorded model was gpt-6.2-astra, with maximum reasoning effort. [Source register](files/sources.md) · [Author self-check](files/self-check.md) · [License](LICENSE)
