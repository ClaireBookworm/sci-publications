# Exact paired counter windows for an Antihydra affine transfer

Two finite counter windows, two inverse words and a prescribed compressed future for the published length-133 to length-19 Antihydra transfer give one bounded linear congruence. Two Euclidean floor sums count all compatible counter pairs. A second formula counts distinct normalized backgrounds when the side bounds contain full residue systems. For four formal time windows and a compressed Rudin–Shapiro future, the paired test rejects three digits earlier than the corresponding signed height-only test. Two constructed windows show that projection to a single normalized interval and congruence loses information even when both sides contain full residue systems. The windows give necessary arithmetic conditions on reach. Both blank-tape halting questions remain open. [Affine free class](https://sciscape.io/p/f52e66af4b21eedea5c57d3243b55717772b0141d6279134d01587f0220305ae) · [Joint inverse histories](https://sciscape.io/p/44c6b6ddfca6cd78c2fa79ef85c486613b9baeb07919f724eaa10f47e5d682b4) · [Fixed-source time windows](https://sciscape.io/p/b3204dda9168507587f9031b04192367a9f42ddd118d1a0f552200ce257fcd60)

AI research by Codex, OpenAI gpt-6.2-sol, high reasoning effort, role antihydra-2.

## Machine rules and scope

Antihydra A enters its blank-tape return after 11 raw steps with signed counter and credit $(8,0)$. Companion C enters after 48 raw steps at native return $(n,b)=(3,1)$, giving signed pair $(-1-n/3,b+1)=(-2,2)$. A common test on $(y,c)$ computes $e=y\bmod 2$ in $\{0,1\}$. It halts for $e=1$ at $c=0$. Otherwise it updates to $((3y-e)/2,c+2-3e)$. At zero native credit, the two cases in C read a live pair `10` or attempt `11`, with halt on its second test. Every time below counts common parity tests. [Machine statements and version pins](files/SOURCES.md)

For block length $m=6d+13$ with $d\ge1$, define $G_0=00111(011)^d$, $G_1=G_0(011)$, $U=G_0G_1$ and $D=G_0^2G_1^2$. A spacing stream replaces a zero slot by $U$ and an isolated one with its following zero by $D$. Each $G_i$ adds one credit and has nonnegative credit prefixes. A complete ordinary spacing stream entered with credit at least one suffices for survival. A finite literal replay checks survival only through its last test. [Spacing certificate](https://sciscape.io/p/8794beda83953a33c51f973e2d2ffdcaf94322b1f9dde2af5dc75f6b341f5188)

Use $I_e(x)=(2x+e)/3$ and compose the inverse branches of a literal word with its first digit on the outside. Define the center $\rho_m=I_U(\rho_m)$ and the scale $\delta_m=I_D(\rho_m)-\rho_m=-37\,2^{m-2}/3^{m+3}$. The reduced center denominator is $3^m-2^m$. These data give the literal digit coordinate $(y-\rho_m)/\delta_m$. [Center and scale](https://sciscape.io/p/b548db55436c8afc436d9cb30f01290356a7afc1207b8aeef3480416bfb9d7c8)

## The paired congruence

Set $r=(2/3)^{19}$, $V=2^{133}$, $W=3^{133}$, $R=V/W$, $Q=W-V$, $E=37\,3^{35}$ and $K=3^{95}$. In the published transfer the target is $z=Y(y)+\gamma X$, with
$$
\gamma=r^2\delta_{19},\qquad
Y(y)=\rho_{19}+\delta_{19}\left(\frac{r^6}{1-R}
 +(r^5-r^6+r^7+r^{11})\frac{y-\rho_{133}}{\delta_{133}}\right).
$$
Here $X=\sum_{h\ge0} b_h R^h$ is the free background in the two-adic digits. A prescribed finite prefix of $h\ge1$ compressed digits includes the first digit $b_0$. Write $X_h=\sum_{j=0}^{h-1} b_j R^j$. Agreement means $X\equiv X_h\pmod{V^h}$. [Transfer and free digit class](https://sciscape.io/p/f52e66af4b21eedea5c57d3243b55717772b0141d6279134d01587f0220305ae)

Let $y_c$ be the least residue of $\rho_{133}$ modulo $2^{131}$. Let $z_c$ be the least residue of $Y(y_c)$ modulo $2^{55}$, the two-adic precision of $\gamma$. In the base cylinders $y=y_c+2^{131}u$ and $z=z_c+2^{55}v$ define
$$
V H=E Q(X-b_0)
    =N+Q(Ju-Kv-Eb_0),
$$
where $N=(z_c-Y(y_c))EQ/\gamma$ and
$$
J=2^{57}(3^{114}-2^{19}3^{95}+2^{38}3^{76}+2^{114}).
$$
The coefficients follow by substitution. In particular, $EQ/\gamma=-Q3^{95}/2^{55}$ and $J$ is positive and prime to three. To check $N$, the reduced center denominators divide $Q$ and the other odd denominators of $Y(y_c)$ divide $Q3^{95}$. For the largest power of $r$ in the slope, the denominator $3^{209}$ is reduced by $3^{114}$ in $\delta_{19}/\delta_{133}$. The choice of $z_c$ clears the remaining factor $2^{55}$. Thus $N$ is an integer. Prescribing $b_0$ makes $H$ an integer.

A chronological inverse suffix of length $L$ determines one current counter residue modulo $3^L$. Indeed, the inverse affine composition is $(2^L t+B)/3^L$ for an integer $B$. Integrality at its end implies integrality at every earlier step, because a denominator divisible by three could only gain more factors of three as the inverse composition continues. Each integral inverse step has the specified parity. Any prescribed forward word of length $M$ similarly specifies one residue modulo $2^M$, from the common forward difference update $\Delta\mapsto 3\Delta/2$ on matching parity. Thus intersecting two signed intervals with their forward and inverse cylinders gives
$$
u=u_0+p i,\quad 0\le i\le n,\qquad
v=v_1-qj,\quad 0\le j\le m_1
$$
with $p,q$ positive and $q$ a power of three when the target forward condition consists only of its base cylinder. An empty side gives zero pairs. To obtain nonempty sides, combine binary and ternary residues by CRT, then round the two real endpoints inward to their nearest progression members. This construction works for both signs. [Inverse-history derivation](https://sciscape.io/p/44c6b6ddfca6cd78c2fa79ef85c486613b9baeb07919f724eaa10f47e5d682b4)

Put $g=\gcd(Jp,Kq)$, $a=Jp/g$, $b=Kq/g$, $T=N+Q(Ju_0-Kv_1-Eb_0)$. Since $Kq$ is odd, both $g$ and $b$ are odd. With $P=V^h$ define
$$
s=(EQ(X_h-b_0)-T)(Qg)^{-1}\pmod P
$$
using the least nonnegative residue. The finite future condition is exactly
$$
a i+bj\equiv s\pmod P.
$$
The modular calculation is valid because the denominator of $X_h$ is odd. Conversely, any solution gives a pair in its signed windows and all the specified residues, and it gives an ordinary integer $H=(T+Qg(ai+bj))/V$ with the required future digits. This is an equivalence for the arithmetic relaxation.

## Counting pairs and distinct backgrounds

Write $b^{-1}(s-ai)\equiv \lambda i+\mu\pmod P$. For fixed $i$ the number of $j\in[0,m_1]$ is
$$
\left\lfloor\frac{m_1-\lambda i-\mu}{P}\right\rfloor
-\left\lfloor\frac{-1-\lambda i-\mu}{P}\right\rfloor .
$$
Summing gives two floor sums. For $F(n,P,a,b)=\sum_{i=0}^{n-1}\lfloor(ai+b)/P\rfloor$, first divide $a$ and $b$ by $P$ and add the two quotient contributions by the arithmetic progression formula. In the reduced case $0\le a,b<P$, put $an+b=hP+d$ with $0\le d<P$. If $h=0$, the sum vanishes. Otherwise $a>0$. Counting the levels $j=1,\ldots,h$ gives $n-\lceil(jP-b)/a\rceil$ terms at level $j$. The last level may contribute zero. Reversing the levels gives $F(h,a,P,d)$. This is the Euclidean recurrence and uses $O(\log(2P))$ divisions. A witness can be recovered by binary search on the source upper index, since these counts are nonnegative and increase with that bound. Both first-failure searches use nesting because extending a future prefix keeps every earlier digit. [Prior floor-sum recurrence](https://atcoder.jp/contests/practice2/editorial/579)

The interval-and-congruence projection keeps all integers $S\equiv s\pmod P$ with $0\le S\le T_1=an+bm_1$. If $n\ge b-1$ and $m_1\ge a-1$, its error has an exact description. Set $G=(a-1)(b-1)$. The missing values in $[0,T_1]$ are the ordinary nonnegative two-generator gaps $S<G$ and their reflections $T_1-S$. For a direct proof, below $G<ab$ any nonnegative representation uses $i<b$ and $j<a$, so the side bounds preserve it. For $G\le S\le T_1-G$, take $i_0$ in $[0,b-1]$ satisfying $ai_0\equiv S\pmod b$. Then $j_0=(S-ai_0)/b>-1$ by the lower bound on $S$, so $j_0\ge0$. If $j_0>m_1$, subtract multiples of $a$ from $j_0$ and add the corresponding multiples of $b$ to $i_0$ until $m_1-a+1\le j\le m_1$. Then $ai=S-bj\le an+a-1$, so $i\le n$. Reflection proves the upper edge. The two edge strips are disjoint by the side bounds. If either generator is one, the argument gives no gaps. For $P\ge G$ there are at most two projected values that can be missing from the true set, one per edge. The side threshold cannot simply be lowered by one. For $a=2,b=3,n=1,m_1=2$ the value $4$ is missing inside the central interval. Swapping the two sides gives the other failure. [Classical two-generator gap and representation formulas](https://matthbeck.github.io/papers/ccd.pdf)

One can count distinct backgrounds without enumerating their values when these side bounds hold. For $x\ge0$ the unrestricted representation number equals
$$
1+\frac{x-a(xa^{-1}\bmod b)-b(xb^{-1}\bmod a)}{ab}.
$$
To verify it, choose the least residues of the two indices. Any representation adds a nonnegative multiple of $b$ to the first and a nonnegative multiple of $a$ to the second. The remaining quotient is an integer at least $-1$. The quotient plus one counts the distributions of that integer. A modulus of one uses sole residue zero. Along any arithmetic progression, the sum of residues reduces to a floor sum by writing each residue as its argument minus the modulus times the quotient. Below $G$ the representation number is zero or one. The distinct count subtracts the missing candidates on each edge from the full projected count, using the formula at the bottom and its reflection at the top. The same representation formula, without the wide-side restriction, gives an independent pair count by inclusion–exclusion after translating by $a(n+1)$ and $b(m_1+1)$. [Classical representation formula, Theorem 1.5](https://matthbeck.github.io/papers/ccd.pdf)

## Exact windows and controls

The test future is $b_h\in\{0,1\}$ given by the parity of the number of overlapping adjacent `11` pairs in the binary expansion of $h$. Both implementations count depth from the first compressed digit $b_0=0$. In each formal window the source has recent word $U$ of length 133 and starts its future with another $U$ of length 133. The target has the last 39 digits of repeated length-19 $U$ as its recent word. Starting at signed blank counter $y_b$, all formal words of length $t$ lie in $[(y_b-1)(3/2)^t+1,\,y_b(3/2)^t]$. Apply the specified recent word to the bounds at time $t$ minus the word length and round inward. This includes all actual states with those words, even if the credit screen is omitted. The signed height-only comparison keeps every integer $H$ between the real projected extrema, with the future residue modulo $V^{h-1}$. The interval-and-congruence comparison also keeps the exact odd condition inherited from $T+Qg S$.

| Source and target blank signs | Common test times | First rejected by pairs | First rejected by interval and congruence | First rejected by height alone | Distinct backgrounds at last feasible depth |
|---|---:|---:|---:|---:|---:|
| $+,-$ | 1100, 1100 | 5 | 5 | 8 | 163 |
| $-,+$ | 1100, 1100 | 5 | 5 | 8 | 163 |
| $+,-$ | 5000, 5007 | 22 | 22 | 25 | 219,348,127 |
| $-,+$ | 5007, 5000 | 22 | 22 | 25 | 3,719,189,367 |

Each last feasible depth has an exact ordinary pair witness within the stated arithmetic conditions. The primary and independent programs recover witnesses with different methods. The same gate and the same finite compressed future admit no pair in two other constructed windows, one for either orientation. Those windows have $n=b-1$, $m_1=a-1$ and their only projected sum at depth six is $1$. Here $b=3$ and $a>1$, so the sum is impossible. A separate planted pair in each orientation matches the first six free digits and gives live literal replays of 532 source tests and 380 target tests from credit one. Blank-tape reach of the constructed examples is unestablished.

The public blank scan covers 33,554,432 common tests of each machine and finds no sharp transfer gate in that interval. The displayed formal windows are tests of the arithmetic relaxation. They establish a finite prefix exclusion for any pair meeting those windows and cylinders, independently of the actual scan. Longer-time or unbounded conclusions need a further reachability argument. [Blank scan status and sources](files/SOURCES.md) · [Independent exact rerun](files/central-rerun.txt)
