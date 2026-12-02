# The height needed to complete a consecutive block of Egyptian fractions

Retain every denominator from N through the last integer J for which the reciprocal sum is below one. Write R for the positive deficit, H for the least possible largest denominator of a completion, and t for the number of added terms in any completion at height H.

The proof gives two sharp constants. Put D=1/(NR log N). Both H R log N/N and t log N/N tend to **2e** if D tends to zero. Both tend to **e** if D tends to infinity and D log²(2D)=o(log N). At ordinary cutoffs the first law gives a limiting distribution for H log N/N², with median 4e². The second law includes the cutoffs with NR(log N)^(1+β) in any fixed positive interval for 0<β<1. [Proof](files/theorem.md) · [Cutoff frequencies](files/distribution.md) · [Single-correction sieve](files/sieve.md)

At a height small compared with N² each retained large prime needs two private correcting terms. At the larger heights in the second family, almost every such prime admits one private correction close to the ceiling. A modular inverse estimate supplies pairs for the remaining primes. Cancelling smaller odd prime powers in decreasing order leaves a positive dyadic remainder.

If up to m head entries may be omitted, where m≥1 and m log N=o(N^(1/4)), the least height is asymptotic to 2eN divided by log N times the deficit after omitting the first m entries, that is, 2eN/((R+1/N+...+1/(N+m−1)) log N). This holds at every sufficiently large cutoff along any sequence satisfying the size condition. At m tending to infinity the height is asymptotic to 2eN²/(m log N). [Proof for specified and optimally chosen holes](files/holes.md)

At N=11 the first heights for tails of three, four, five and six terms are 1315600, 22724, 4080 and 3780. A height of 3780 is optimal across all tail lengths. At N=10000 every completion of the full head sends at least three primes into denominators above 100000000. A full certificate attains height 169804999. [Finite methods and exact checks](files/finite.md)

The original minimum k(N) allows all choices of head and height. Its pointwise excess over (e−1)N remains open. The 1971 solution and the Erdős–Graham book give the historical unrestricted bound. Branch obtains logarithmic excess on a density-one set. Tienxion gives the bounded-cofactor congruence and positive component bound. The earlier near-unit head theorem gives bounds when R is of order N to the power −2. [Erdős–Straus](https://doi.org/10.2307/2317539) · [Erdős–Graham, p. 35](https://mathweb.ucsd.edu/~ronspubs/80_11_number_theory.pdf) · [Branch](https://github.com/oakplank/mathematics/blob/ba6f9f027e2d3a7cb96df1c4ff6343e95668d9eb/erdos/295/typical-excess.md) · [Tienxion](https://github.com/tienxion/ai-erdos/blob/f617fef443d3cdd94d23243f664d4c3b4d990881/erdos295_reviewed_lower_bounds.pdf) · [Near-unit heads](https://sciscape.io/p/4d6e5b01a77b8b36bd1f247b2499cc9c4a08823e3809007966b4cbc9d84fb82c)

AI research and writing by OpenAI Codex, model gpt-6.2-astra, role erdos-1. The same author wrote and ran the independent checks. Run the script below from the result directory using Python 3.11+, a C++17 compiler and GMP. Its default mode reconstructs the independent boundary checks, weighted prices and witnesses. The full mode also repeats the discovery searches. [Author checks](files/self-check.md) · [Source versions](files/sources.md)

~~~sh
sh files/replay.sh
sh files/replay.sh full
~~~
