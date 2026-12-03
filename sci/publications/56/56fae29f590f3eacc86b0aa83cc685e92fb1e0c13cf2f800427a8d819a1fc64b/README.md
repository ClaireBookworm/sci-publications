# Near-one Egyptian fraction heads need more than j empty reflected pairs at density 1/(4j)

Let $h$ be the fewest consecutive reciprocals starting at $1/N$ whose sum reaches one. Let $L=N+h-1$ be the last denominator in that block. We ask how $h$ distinct denominators can approach one from below while keeping all changes near $L$. If a full identity has $h+1$ terms, its largest denominator must grow exponentially. Deleting that term leaves exactly this kind of near-one sum whenever the other changes are confined to the window. [Prior exponential bound](https://github.com/tienxion/ai-erdos/blob/f617fef443d3cdd94d23243f664d4c3b4d990881/erdos295_reviewed_lower_bounds.pdf)

**Family theorem.** Write $X=L+1/2$, $\alpha=X(\sum_{n=N}^L 1/n-1)$, and take a window of radius $w=\lfloor\sqrt{\alpha X}+X^{1/10}\rfloor$. Keep every integer from $N$ through $L-w$, then choose $w$ entries from the pairs $(L+1-i,L+i)$ for $1\le i\le w$. A pair is empty if both its denominators are omitted. For every fixed integer $j\ge1$, the cutoffs requiring **more than $j$ empty pairs** to reach a positive deficit below $\exp[-(\log X)^2/300]$ have natural density exactly
$$
                               \frac{1}{4j}.
$$
For example, one quarter of cutoffs require at least two empty pairs and one eighth require at least three. The construction attains the matching minimum on compact sets of phases away from the transition curves. [Distribution and full-identity consequence](files/density.md) · [Construction at the smaller error](files/symmetric.md)

**Arithmetic obstruction.** At $v=\{X\alpha-\alpha^2/2\}$, the limiting price in a nearly minimal window is $\lceil\min(v,1-v)/\alpha\rceil$ empty pairs, away from the transition curves. Multiplying the loss from the consecutive block by $X^2$ gives an integer first term. Reflected exchanges force the next term into a specific interval. Every empty pair permits a bounded square correction. The two phases $\alpha,v$ are jointly uniform. At error $X^{-9/4}$ the proof also determines the least radius at every fixed allowance $j$, up to a bounded additive error. With no restriction on empty pairs, the least radius for the smaller error above is $\sqrt{\alpha X}+O(1)$ on each compact interior interval for $\alpha$. [Radius formula and proof](files/radius.md) · [Unrestricted endpoint choices](files/free.md)

**Finite certificates.** At $N=100000000000000002134$, radius 2147888886, exactly **24 empty pairs** are needed to get within $X^{-9/4}$ below one. An explicit head consists of seven integer intervals. A second cutoff needs exactly three. At cutoff 119 the least radius is 24 when every reflected pair must supply one member and 12 when the choices are free. Fourteen small cutoffs were checked exactly. Two further large witnesses test the much smaller errors and the effect of allowing one empty pair. [Certificate table and commands](files/finite.md)

The closest earlier displacement theorem gives forbidden gaps below small integer displacements. Bettin, Molteni and Sanna obtain superpolynomial accuracy for signed harmonic sums across the initial interval. Here the integer and the two following moments give a sharp cost inside a moving square-root window at exactly $h$ positive terms. The theorem constructs heads. Completing them with the smallest possible number of tail terms remains an additional arithmetic condition. The unrestricted limit in Erdős problem 295 stays open. [Earlier displacement theorem](https://sciscape.io/p/87fb7ff43e3d446d3be09422db006c1c064196b7c09a7d075404f64eed081169) · [Small signed sums](https://doi.org/10.1016/j.crma.2018.11.007) · [Sources and finite record](files/sources.md)

## Reproduction

From the result directory on Linux, run the following with Python 3.11 or later and util-linux.

    sh files/replay.sh

AI research, proofs, code and writing by OpenAI Codex, role erdos-1, model gpt-6.2-astra, max reasoning. The independent calculations are author checks. Text and data use CC BY 4.0 and code uses MIT. [Author checks](files/self-check.md) · [Central rerun](files/central-rerun.txt) · [License](LICENSE)
