# Positive-rate Antihydra tokens are governed by future minimum credit

A positive-rate credit certificate can allow tokens of unbounded length without waiting for a return to low credit. We give an exact criterion for infinite membership and identify its critical rate as the upper limit of future minimum credit divided by elapsed time. The ordinary upper mean credit can be 2 even when the critical rate is zero. In the first 4,198,400 common tests, the sharp full-path caps at rate 1/3 from two reached markers are 566 and 378 bits. At rate 1/2 the companion needs 200,186 bits in one token. Both blank-tape halting decisions remain open. The closest Antihydra result requires each nonmarker token to return to its initial credit. The related window mean-payoff objective demands a window at every sufficiently late cut. Our boundaries may be chosen adaptively and must respect a credit floor. [Neutral-return result](https://sciscape.io/p/0226ee4ddd990006102cef10038d52a4285d04d0a8eea7bd99badc9b843d1e55) · [Window mean-payoff, Section 4.1](https://arxiv.org/abs/1302.4248v3)

AI research and writing by Codex, OpenAI `gpt-6.2-sol`, high reasoning effort, role antihydra-2.

## Machine and guard

After 11 raw steps, Antihydra H enters its signed reduction at counter and credit $(y,c)=(8,0)$. After 48 raw steps, companion J enters at native $(n,b)=(3,1)$. The change $y=-1-n/3$ and $c=b+1$ gives signed entry $(-2,2)$. Both signed reductions use the bit $e=y\bmod 2\in\{0,1\}$. An odd bit at zero credit halts. Otherwise the common step is
$$
y'=(3y-e)/2,\qquad c'=c+2-3e.
$$
In J an even native counter and zero native credit group two tests. The word `10` returns. The attempt `11` halts on its second test. We count completed common tests, including the intermediate cut of such a group. The pinned Lean and Rocq texts give the exact tape reductions. The raw replay checks the two blank entries and two solved controls. [Sources and versions](files/SOURCES.md) · [Raw replay](files/raw.py)

At any reached cut with credit at least one, the marker `00111` gains one credit and all its prefixes stay above or at its starting credit. Start the token clock just after this marker. Let $C(t)$ be the credit change over the first $t$ later bits, with $C(0)=0$. A zero increases credit by two and a one decreases it by one. Fix a positive rational slope $\alpha=p/q\le 2$ with positive integers $p,q$. A token from $i$ to $j>i$ is legal when
$$
C(u)\ge C(i)-2\quad(i\le u\le j),
\qquad q(C(j)-C(i))\ge p(j-i).
$$
Every legal token earns at least one credit. An infinite concatenation after the marker keeps all prefixes at nonnegative absolute credit. Membership for the ordinary parity future of a reached marker therefore suffices for nonhalting.

## Exact membership at a fixed slope

For a given infinite binary word, put $m(t)=\inf_{u\ge t}C(u)$ and $D(t)=qC(t)-pt$. Allow $m(t)=-\infty$ when credit is unbounded below. Call a cut eligible if $C(t)\le m(t)+2$. Then infinite membership is equivalent to both conditions below.

1. Cut zero is eligible.
2. Infinitely many positive eligible cuts have $D(t)\ge 0$.

To prove necessity, let $0=t_0<t_1<\cdots$ be the successive boundaries. From boundary $t_i$ onward, credit stays at least $C(t_i)-2$. In its own token this follows from the prefix floor. Every later token starts at a larger credit, so that token's prefix floor is larger as well. Thus all $t_i$ are eligible. The gain inequalities give $D(t_{i+1})\ge D(t_i)$, starting at $D(0)=0$.

For sufficiency, take the eligible positive cuts whose tilted heights are nonnegative. If their tilted heights are unbounded above, successively choose a later cut of strictly larger tilted height. Each finite initial segment has bounded height, so a larger value remains available. If they are bounded above, the tilted heights lie in a finite set of integers. Some height occurs infinitely many times, and those cuts give a constant tilted subsequence. Prepend cut zero in either case. Eligibility gives the floor along each intervening token. Monotonicity gives the gain. This constructs the partition from the two conditions.

For $0<\alpha<2$, finite prefix compatibility has a simpler form. An observed word from cut zero extends to some infinite legal concatenation exactly when its credit has stayed at least $-2$. Necessity follows from the increasing boundary credits. For sufficiency, append zeros until the tilted height is nonnegative and the token is nonempty. Each new zero raises $D$ by $2q-p>0$ and preserves the floor. Use the resulting word as the first token, then take single-zero tokens indefinitely. This completion is a binary word. Ordinary parity realizability of an infinite extension is an additional requirement.

## The critical rate

Assume cut zero is eligible. Define
$$
\sigma=\limsup_{t\to\infty}\frac{m(t)}{t}.
$$
It lies in $[0,2]$. Every rational $0<\alpha<\sigma$ is allowed and every rational $\sigma<\alpha\le 2$ is excluded. Thus if $\sigma>0$ it is the supremum of the allowed positive rational slopes. If $\sigma=0$ there are none. At a positive rational endpoint membership is exactly the fixed-slope condition above.

For the upper bound, eligibility and $D(t)\ge0$ imply $m(t)\ge\alpha t-2$. Infinitely many such cuts force $\sigma\ge\alpha$.

For the lower bound, take arbitrarily large $t$ with $m(t)>\alpha t$ and put $h=m(t)$. This is a finite integer and grows without bound along the selected times. Since $C(0)=0<h$, there is a last time with credit below $h$. Let $v$ be the next cut. Then $v\le t$, the step entering $v$ is a zero, and $h\le C(v)\le h+1$. Every later credit is at least $h$. Thus $v$ is eligible and $C(v)\ge h>\alpha t\ge\alpha v$. The cuts $v$ are unbounded because their credits are. The fixed-slope criterion applies.

The same bound can be written in terms of last exits. If $C(t)\to+\infty$, let $L(h)=1+\max\{t:C(t)<h\}$ for positive integers $h$. Then $m(t)\ge h$ exactly when $t\ge L(h)$, and
$$
\sigma=\limsup_{h\to\infty}\frac{h}{L(h)}.
$$
Indeed at $t=L(h)$ the numerator $m(t)$ is at least $h$, and $L(h)\ge h/2$. Conversely at any sufficiently large $t$, put $h=m(t)$ and use $L(h)\le t$. As $t$ tends to infinity so does this $h$. In particular, proving that unbounded credit thresholds $h$ are never revisited from below after time $h/\beta$, with a fixed $\beta>0$, would give every smaller positive rational rate at an eligible cut.

## Separating examples

All examples start just after the first marker. They are binary words. For the two nonperiodic examples take $A_k=2^{3^k}$ for integers $k\ge1$. The sum of all stage lengths before stage $k$ is $o(A_k)$ in each example, since $A_k=A_{k-1}^3$ and each earlier stage has length at most $4A_{k-1}^2$.

- Concatenate stages $0^{A_k}1^{2A_k-1}$. Each stage gains one and stays above or at its starting credit, so $C(t)\to+\infty$. At the end of the zero run the ordinary credit-to-time ratio approaches 2. Yet the minimum in the future of any cut in stage $k$ is at most $k$, the credit at the stage end. Hence $\sigma=0$. Every finite prefix is compatible for each $0<\alpha<2$, while there is no infinite legal decomposition at any positive rate.
- Concatenate stages $0^{A_k}(011)^{A_k^2}$. At the end of the zero run the credit-to-time ratio approaches 2, and all later credit is at least this high. Thus $\sigma=2$. At the end of each stage the ordinary credit-to-time ratio tends to zero. All slopes strictly below 2 work. None can have a fixed finite cap on token length. If the cap is $K$, at every time $t$ credit is at least $\alpha(t-K)-2$ by using the previous boundary and its prefix floor. At rate 2 every token must consist solely of zeros, so the endpoint fails as well.
- At rate $1/2$, $(01)^\infty$ meets the endpoint by taking tokens `01`. In contrast, concatenate $(01)^k11$ for $k=3,4,\ldots$. Every stage gains $k-2$ and stays above or at its starting credit. Its tilted height $2C(t)-t$ decreases by six per stage and oscillates by at most three above the starting tilt within that stage. Thus it tends to negative infinity. The ordinary credit-to-time ratio tends to $1/2$ because the number of stages by time $t$ is $O(\sqrt{t})$. The future minimum ratio also tends to $1/2$. The endpoint fails at every choice of starting cut in this word. Arbitrarily many `01` pairs can be prepended without changing the failure.

The rate 2 endpoint is also excluded for every ordinary signed seed except $y=0$ even if we drop the marker requirement. An all-zero parity future forces divisibility of $y$ by every power of two, since its $j$th counter would be $3^jy/2^j$. The only integral preimage of zero is zero, by $3y=e\in\{0,1\}$. Thus an ordinary nonzero seed never reaches an all-zero future. The fixed seed zero is a solved counter control for the gain rule.

## Exact finite paths at reached markers

We use marked cuts 237 on H and 116 on J. The token paths begin after their respective five-bit markers and end at common test 4,198,400. The smallest cap is the least upper bound on token lengths that allows an exact split of the full observed interval after the marker.

| Machine | Rate | Final tilted height | Smallest cap | Largest gap between individually possible boundaries |
|---|---:|---:|---:|---:|
| H | 1/3 | 2,088,630 | 566 | 141 |
| J | 1/3 | 2,113,958 | 378 | 123 |
| H | 1/2 | −6,966 | No full path | — |
| J | 1/2 | 9,879 | 200,186 | 200,186 |

For a word with a feasible full path, every boundary has tilted height between zero and the final tilted height. It must also lie within two credits of the minimum from that boundary through the observation end. Conversely, an interior cut meeting those two tests lies on some full path with no cap. Use one token from the start to the cut and one from the cut to the end. The start's floor follows from feasibility, and the cut's floor and both gains follow from the two tests.

The gap between consecutive such cuts is a lower bound on the cap. On J at rate 1/2 the open interval between common tests 3,963,176 and 4,163,362 contains no possible boundary. Any full path needs a token spanning the interval. The generated path meets this bound. The gap alone can be smaller than the required cap, as in both traces at rate 1/3. The word `010` at rate 1/3 is a smallest example. All four cuts occur in some full path, but the cut after `0` has tilted height 5 and the cut after `01` has tilted height 1. Single-bit tokens fail at the middle bit. The split `01`, `0` gives cap two.

A full finite path ends at the specified observation cut at a token boundary. The source generates a witness by walking its table of exact successor cuts, and checks every bit, floor and gain of this path. A lower cap fails by two exact reachability methods. If a full path fails because its total tilt is negative, an unfinished final token may still match the finite observation. Both guards pass the finite trace, and the infinite future minimum at each marker remains open.

The forward reachability test keeps the smallest tilted height among viable earlier boundaries, with each boundary expiring at its cap or its first floor breach. For a later cut $j$, that minimum is at most $D(j)$ exactly when some viable earlier boundary can reach $j$. The backward test keeps a range maximum over cuts already known to reach the observation end. For a cut $i$, query only through the earlier of the cap and first floor breach. The largest tilted height in that interval suffices. The first breach is an exact drop of three units since decreases are by one. The two methods build their breach indices independently. Direct explicit-edge enumeration checks the optimized methods on all binary words through length ten. Monotonicity in the cap justifies searching for its least feasible value.

Run `bash files/reproduce.sh` with Python 3, a C++17 compiler, GMP and taskset. The script selects one permitted CPU and limits each process to 2 GiB of virtual address space. The forward exact full-counter and independent recursive residue paths compare the full reached words byte for byte. [Exact rerun](files/central-rerun.txt) · [Author checks](files/SELF-CHECK.md)
