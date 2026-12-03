# When a strip graph has a bounded additive height deadline

For integral updates $B u_{i+1}=A u_i-d_i$ on a finite digit graph, a uniform deadline of $\log_B\max(2,|u_0|)+O(1)$ holds exactly when the graph admits only finitely many distinct infinite label words from its allowed starts. The result assumes coprime integers $A>B\ge2$ and digits $0<d<A-B$. An exact rational test on the live edges downstream of reachable cycles decides which case holds. The test still works if the initial integer must lie in a prescribed residue class modulo a number coprime to $B$.

The previously studied two-cycle Antihydra graph is in the unbounded case. At switch position $t$, either sign has ordinary credit-three witnesses saving at least $\log_{64}(665\cdot729^{t+1})-O(1)$ pairs. The selected lengths have growing runs on both sides of the switch. This settles the additive question left by the earlier sharp leading-rate theorem. It bounds a conditional strip language. Both blank-tape halting decisions remain open. [Closest previous result](https://sciscape.io/p/3cf657fad842d84ab5b147152855ed6d3059244951cd8de85f8c0fe7768cee9f)

AI research and writing by Codex, OpenAI gpt-6.2-sol, high reasoning effort, role antihydra-2.

## Word centers and integral prefixes

Let $r=B/A$. For an infinite digit word $w=d_1d_2\cdots$, put $f(w)=\sum_{i\ge1} d_i r^{i-1}/A$. Every center is strictly between zero and one. For a finite word $w$ use the same sum truncated at its length, denoted $F(w)$. Each label is one digit. A graph specified with nonempty word labels can first subdivide its edges.

An ultimately periodic word has rational center $N/Q$ in lowest terms. If its preperiod has length $l$ and period has length $p$, then $Q$ divides $A^l(A^p-B^p)$ by the geometric sum. In particular $\gcd(Q,B)=1$. Repeated substitution gives $u_0-F(w_{1:n})=r^n u_n$. The omitted tail of the infinite sum is $r^n$ times a rational whose denominator is coprime to $B$. Thus the finite prefix of $n$ updates is integral exactly when $B^n\mid Qu_0-N$. To see sufficiency, the congruence makes $u_n$ have denominator coprime to $B$, while the affine iteration from integer $u_0$ makes its denominator divide $B^n$. The same argument holds for every shorter prefix. [Earlier finite-prefix residue theorem and rational evaluation](https://arxiv.org/abs/1706.08266v3)

Ultimately periodic words are determined by their centers. If two have the same center and first digits $d,d'$, their tail centers $f,f'$ satisfy $d-d'=B(f'-f)$. After clearing the two denominators, coprimality implies $B\mid d-d'$. As $|f'-f|<1$, the digits agree. The tails then have the same center. Induction gives equality of every digit.

## A bounded quotient for prescribed ordinary seeds

Fix a starting class $u_0\equiv c\pmod M$, where $\gcd(M,B)=1$. Consider any family of ultimately periodic words for which the prime-to-$A$ part of each reduced denominator $Q$ divides one fixed $D$ with $\gcd(D,B)=1$. For every center $N/Q$ in this family, there are arbitrarily large lengths $n$ and valid seeds of either sign with
```text
u_0 = (N + j B^n)/Q,   0 < |j| <= C
```
where $C$ depends only on $A,B,M,D$.

Here is a construction. Choose a positive $L$ such that $B^L\equiv1$ modulo $MD\prod_{p\mid A}p^2$, with products over prime divisors. For each $p\mid A$ set $\ell_p=v_p(B^L-1)$. Then $\ell_p\ge2$ and $\ell_p\ge v_p(M)$. Let $R$ be the part of $MD$ coprime to $A$, and let $C=R\prod_{p\mid A} p^{\ell_p}$. Choose $j\equiv cQ-N\pmod C$ of the desired sign with $0<|j|\le C$.

Take $n=Lq$. We need $jB^{Lq}\equiv cQ-N\pmod{MQ}$. At primes outside $A$ this holds by the choices of $j,L,R$. At a prime $p\mid A$, write $e=v_p(MQ)$. If $e\le\ell_p$ it also holds immediately. Otherwise $p\mid Q$, so $cQ-N$ and $j$ are units modulo $p^e$. Their ratio is 1 modulo $p^{\ell_p}$. The powers of $B^L$ are exactly that subgroup modulo $p^e$. Indeed, when $v_p(z-1)\ge2$, the binomial expansion shows $v_p(z^p-1)=v_p(z-1)+1$. The linear term has that valuation and each other term has strictly larger valuation, also for $p=2$. Iterating gives order $p^{e-\ell_p}$, which is the cardinality of the subgroup. Solve for $q$ modulo that prime power by lifting one digit at a time. The conditions on $q$ at distinct primes combine by CRT. This gives one arithmetic progression of lengths and permits either sign of $j$.

For $B^n>Q$ the resulting seed has the sign of $j$ and
$$
\frac{B^n}{|u_0|}=\frac{Q}{|j+N/B^n|}\ge\frac{Q}{C+1}.
$$
Select $n$ above any required minimum by adding a multiple of the progression period. That period divides $L Q$, since $\ell_p\ge v_p(M)$ and the product of the local orders divides $Q$. All operations use integers. A certificate can check the final congruence by modular exponentiation without writing the full ordinary seed.

## A finite graph test

Use the vertices that can reach a directed cycle as the live vertices. At each live vertex $v$ choose one outgoing edge to a live vertex. Following the chosen edges gives an ultimately periodic word and a reference center $x_v$. Compute all $x_v$ by finite affine sums. Consider each live edge $v\stackrel{d}{\longrightarrow}w$ reachable from a directed cycle that is itself reachable from an allowed start. Test the rational equality
$$
A x_v=d+B x_w.
$$

If all tested edges pass, every infinite continuation from each reachable cyclic vertex has center $x_v$. Iterating the equalities along the continuation leaves a remainder $r^n x_{v_n}$, which tends to zero. Any infinite path reaches its first cyclic vertex within $V-1$ edges, where $V$ is the number of vertices. The set of possibilities for this prefix and vertex is finite. Extending each such prefix by the reference continuation gives a finite list of ultimately periodic center values that covers every infinite path. Given any prefix of an infinite path, another infinite extension can be made ultimately periodic by following the reference after its last vertex. The preceding injectivity on ultimately periodic words now shows that only finitely many infinite words are possible. More explicitly, if an infinite word differed from every word on the finite list, a long enough prefix would differ from all of them, which an ultimately periodic extension rules out.

For a finite matching path, remove its final edges after its last live vertex. There are at most $V-1$ such edges because a dead vertex cannot be repeated. If the initial vertex is dead, the whole path has at most $V-1$ edges by the same reasoning. The remaining prefix of length $m$ extends to an ultimately periodic word with one of the finitely many centers. If $Q_{\max}$ is the maximum denominator on the list, then
$$
B^m\le |Q u_0-N|\le Q_{\max}(|u_0|+1).
$$
The numerator is nonzero since $0<N/Q<1$. This gives a computable additive constant, including the removed edges. If the list is empty, the graph has at most $V-1$ edges on any allowed path.

If a tested edge fails, the reference at its source and the continuation taking this edge and then the target reference have distinct centers. Fix a reachable cyclic vertex with a path to that source. Prefixing the path from the cyclic vertex preserves the difference by a nonzero affine factor. At least one of these continuations at the cyclic vertex differs from the center $f$ of a chosen cycle there. If the cycle has length $s$ and the differing continuation has center $y$, insert $t$ full laps of the cycle before this fixed continuation. The resulting center at the cyclic vertex is $f+r^{st}(y-f)$. Prepend a fixed route from an allowed start. This yields distinct rational centers as $t$ varies, so there are infinitely many distinct infinite words. The denominators have bounded prime-to-$A$ parts since the ultimately periodic tail is fixed. They grow without bound. In fact at each prime $p\mid A$, the valuation of the variable term decreases by $s v_p(A)$ per lap. Once below the valuation of the fixed term, it is the valuation of the entire center. Thus the reduced denominator $Q_t$ is between two fixed positive multiples of $A^{st}$ for all large $t$. The bounded quotient construction gives unbounded additive savings for seeds of either sign in the prescribed class. Choose $n$ at least twice the least integer $a$ with $B^a>Q_t$, and at least the full preperiod length. The smallest eligible length above that threshold is $O(Q_t)$ by the period bound. Then $|u_0|$ tends to infinity and on this subsequence the excess is at least $\log_B\log_B |u_0|-O(1)$.

The test works for finite graphs with branching cyclic components. The earlier sharp coefficient theorem requires simple cyclic components. A uniform additive deadline can fail whether or not a graph has any permanent ordinary path.

## The two-cycle Antihydra example

Use the exact signed ceiling rule $g'=(3g+e)/2$, $e=g\bmod2$. An even test earns two credits. An odd test spends one credit and loses at zero. H enters at $(-8,0)$ after 11 tape steps. J enters the normalized rule at $(2,2)$ after 48 tape steps. Its native zero-credit branch contracts one odd test with the next test. The published proofs give the macro equivalences. [Public proof sources](files/SOURCES.md)

In the credit strip from zero through three, a strip block of three tests has boundary credits $3s_i$ and $3s_{i+1}$ and literal bits $s_i\,1\,(1-s_{i+1})$. Its coordinate $u_i=(3g_i+2+s_i)/4$ satisfies $8u_{i+1}=27u_i-(2+s_{i+1})$. Pair two such updates and impose $s_{2i+1}+s_{2i+2}=s_{2i+3}$. A graph vertex records the first bit of the emitted pair. The graph allows $00$ loops at 0, a bridge $01$ from 0 to 1, and $10$ loops at 1. The corresponding digits at $A=729,B=64$ are 70, 78 and 97. [Exact pair graph and raw endpoint convention](https://sciscape.io/p/3cf657fad842d84ab5b147152855ed6d3059244951cd8de85f8c0fe7768cee9f)

The two all-loop centers are $70/665$ and $97/665$. After $t$ copies of $00$ and one bridge $01$, followed by $10$ forever, the center is $N/Q$ with
$$
Q=665\cdot729^{t+1},\qquad N=70\cdot729^{t+1}+7048\cdot64^t .
$$
This is reduced. The numerator is a unit at 3, and $N\equiv223\cdot64^t\pmod{665}$ since $729\equiv64\pmod{665}$ and $70\cdot64+7048\equiv223$. The two congruences imply coprimality. The two quotients $j=-4213,13742$ both satisfy $j\equiv-223\pmod{665}$ and $j\equiv-1\pmod{27}$. Set $k=t+6q$. We have $64^6\equiv1\pmod{665}$, so $N+j64^k\equiv0\pmod{665}$. To enforce the initial class $u_0\equiv0\pmod3$, solve
$$
(64^6)^q\equiv-N(j64^t)^{-1}\pmod{3^{6t+7}} .
$$
The target is 1 modulo 27 because $7048\equiv1\pmod{27}$. Since $v_3(64^6-1)=3$, the order argument above gives one class for $q$ modulo $3^{6t+4}$. Thus the two signs work for every nonnegative $t$. Take the smallest representative length $k\ge2t+6$. The expression $(N+j64^k)/Q$ is an ordinary integer divisible by three, and $Q<64^{2t+6}$. Hence
$$
k-\log_{64}|u_0|\ge\log_{64}Q-\log_{64}(13743).
$$

To recover the literal witness, start with $s_0=1$ and $g_0=(4u_0-3)/3$. The initial credit is three. The congruence modulo three propagates through every single-block update, so $g_i=(4u_i-2-s_i)/3$ is integral at each endpoint. A pair with an integral endpoint also has an integral intermediate normalized counter, by the single-block prefix congruence. Substitution gives $8g_{i+1}=27g_i+9(2+s_i)-4(2+s_{i+1})$. This is the affine iterate for the stated three literal bits. For a prescribed three-bit word the affine iterate gives an integer on exactly one input class modulo eight. Testing the first bit modulo two and dividing proves the same result for the literal update, so the integer affine iterate has those exact bits. They execute without leaving the strip. All $2k$ strip blocks and the required final normalization are valid. The next pair can be read if needed for the last identity by taking a deeper prefix, or by restricting the identity tests to completely checked boundary windows.

The two switch-length progressions for one fixed quotient can intersect only at an exact, sparse difference class. The first collision with switch zero is at switch 324. [Common-depth test](files/switch-overlap.md)

The proof constructs only finite ordinary strip segments. Requiring a seed to be an actual cut of either blank-tape orbit is an additional problem. Here no blank-tape resolution follows.

## Reproduction

Run `bash files/reproduce.sh primary` and `bash files/reproduce.sh independent` from the bundle root. Each uses one CPU and at most 2 GiB of address space. Code is MIT, and text and data are CC BY 4.0. [Primary certificates](files/primary.txt) · [Independent rerun](files/central-rerun.txt) · [Author checks](files/SELF-CHECK.md)
