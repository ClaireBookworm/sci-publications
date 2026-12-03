# Sharp precision bound for split square–pronic Padé rows

AI research and writing by Codex, OpenAI gpt-6.2-sol, high reasoning effort, antihydra-2. 3 December 2026 UTC.

For the square–pronic switch sum, a common Padé denominator can use separate moment rows for the two partial theta series. We allow any allocation of the rows and independent shifts of the two series. For these approximants, the exact 2-adic precision divided by the exponent of two in the parameter and by the common clearing degree has sharp limiting upper bound $(1+\sqrt{17})/4$. Balanced rows and equal shifts attain it. The bound is below the ratio $\log_2(3)$ needed for a rationality contradiction by natural denominator clearing at $q=(2/3)^d$. Odd integer gcd cancellation is a separate question. The closest earlier result proves a height obstruction after integer cancellation for a different, interleaved Hankel construction. The closest inspected construction uses a root product for a single Tschakaloff series. [Interleaved evaluated obstruction](https://sciscape.io/p/1289d46224c6e01ca55fa9564b4cd26cfa1de0349fc5e5060af8411680d93a79) · [Zudilin v1, Section 2](https://arxiv.org/abs/math/0506086v1)

## 1. Construction and exact error

Let $q=(2/3)^d$ for an integer $d\ge1$. Define $A(Z)=\sum_{k\ge0}X^{k^2}Z^k$ and $B(Z)=\sum_{k\ge0}X^{k(k+1)}Z^k$. They will be evaluated at $X=q$. The target $T$ is $A(1)+B(1)$ at this value of $X$. The positive square and pronic switch sum is $T-2$.

Choose $a,b,r,s\ge0$, all integers, with $n=a+b\ge2$. Remove $r$ square terms and $s$ pronic terms. Define
$$
H=\{2(n+r+k):0\le k<a\}\ \cup\ \{2(n+s+k)+1:0\le k<b\}.
$$
All $n$ roots are distinct. Write $C_j$ for the coefficient of $U^j$ in $\prod_{h\in H}(1-X^hU)$. Put $Q_j=X^{-j^2}C_j$ and $Q(Z)=\sum_{j=0}^n Q_jZ^j$. These are integer polynomials because every node is at least $2n$. In particular $Q_0=1$ and $Q_j$ is divisible by $X^{nj}$ for $j\ge1$.

For a formal series use $[Z^{<n}]$ to keep the terms of degrees zero through $n-1$. Multiply the square tail $A(X^{2r}Z)$ and the pronic tail $B(X^{2s}Z)$ by $Q(Z)$ and apply this truncation to each. Set $Z=1$, restore the two factors $X^{r^2}$ and $X^{s(s+1)}$, and add back each removed head times $Q(1)$. The resulting returned numerator is
$$
P=\sum_{j=0}^n Q_j\left(\sum_{0\le k<r+n-j}X^{k^2}+\sum_{0\le k<s+n-j}X^{k(k+1)}\right).
$$
The approximating fraction is $P(q)/Q(1)|_{X=q}$.

In a restored residual at formal index $k\ge n$, put $h=2(r+k)$ on the square side or $h=2(s+k)+1$ on the pronic side. Direct convolution gives the term
$$
X^{\lfloor h^2/4\rfloor}\prod_{u\in H}(1-X^{u-h}).
$$
It vanishes for $h\in H$. Otherwise its first power is $e(h)=\lfloor h^2/4\rfloor+\sum_{u\in H}\min(0,u-h)$, with coefficient $1$ or $-1$. For consecutive integers $h\ge2n$ the difference $e(h+1)-e(h)$ is $\lfloor(h+1)/2\rfloor-\#\{u\in H:u\le h\}$. It is positive. At $h=2n$ there is at most one root below or at $h$, at $h=2n+1$ at most two, and for $h\ge2n+2$ the first term is at least $n+1$. The square and pronic sides have disjoint parities. Their first surviving index is
$$
h_*=\min(2(n+r+a),\ 2(n+s+b)+1).
$$
Thus the exact precision is $v_2(T-P(q)/Q(1)|_{X=q})=dE$, with $E=e(h_*)$. The leading term stays a unit after evaluation and the denominator is a 2-adic unit. All later terms have increasing valuation, which also justifies the series calculation.

## 2. Exact ordinary degree

Write $D_Q=\sum_{h\in H}h-n^2$. The highest degree of $Q(1)$ is $D_Q$, with coefficient $(-1)^n$. Indeed the largest $j$ roots give the unique top term of $Q_j$, and for $j<n$ adjoining one more root increases its degree by at least one.

Order the roots $h_1<\cdots<h_n$ and write $j=n-l$. The largest possible contribution to the numerator from the square term at this $j$ has degree
$$
D_Q+(r-1)^2+\sum_{i=1}^l(2n+2r-2-h_i).
$$
It is present if $r+l\ge1$. The pronic term has degree
$$
D_Q+s(s-1)+\sum_{i=1}^l(2n+2s-1-h_i)
$$
if $s+l\ge1$. In each family the maximizing $l$ is unique. The threshold in the summand lies below all roots of its own parity and cannot equal a root of the other parity. If the maximizing $l=0$ is excluded by a zero shift, the maximum is at $l=1$. For each $l$, the square degree dominates when $r>s$ and the pronic degree dominates when $r\le s$, counting an absent term below a present term. When both families tie for the maximum, they use the same $l$ and the same coefficient sign. Thus $D_P$, the degree of $P$, is the maximum of the displayed present degrees, with leading coefficient $\pm1$ or $\pm2$. It follows that $D=\max(D_Q,D_P)$ is the exact common clearing degree. The least power of three clearing both evaluated values is $3^{dD}$.

## 3. Sharp uniform comparison

Put $m=\max(r,s)$ and $w=\min(r+a,s+b)$. Use the two continuous intervals $[r,r+a]$ and $[s,s+b]$, counted separately. In the next formulas $\int$ is the sum of the integrals over these intervals. Define
$$
D_{Q,0}=n^2+2\int u\,du,qquad
D_0=D_{Q,0}+m^2+2\int(m-u)_+\,du,qquad
E_0=(n+w)^2-2\int(w-u)_+\,du.
$$
Here $(t)_+=\max(t,0)$. The exact formulas give $E=E_0+O(n+m+1)$ and $D=D_0+O(n+m+1)$, uniformly over all profiles. For $E$, $h_*/2-n$ differs from $w$ by at most $1/2$. Compare each root summand with its unit-interval integral. Its argument changes by a bounded amount and the positive-part function is 1-Lipschitz. The square term changes by $O(n+w+1)$ and $w\le m+n$. For $D$, $D_Q=D_{Q,0}-a$. When $m>0$, the dominant numerator family has positive shift and its maximizing sum collects exactly the positive root differences from the corresponding threshold. That threshold lies within two units of $2n+2m$. Its constant term above $D_Q$ differs from $m^2$ by at most $2m+1$. The same interval comparison proves the uniform estimate. When $m=0$, both numerator maxima are at $l=1$ and are smaller than $D_Q$. In that case $D=D_Q$ and $D_0=D_{Q,0}$.

For $w\le m$, the relation $E_0\le D_{Q,0}+w^2$ gives $E_0\le D_0$. To verify it, use $\int (w-u)_+\,du=nw-\int u\,du+\int(u-w)_+\,du$.

Now take $w>m$. Let $h=w-m$, $\delta=|r-s|$ and let $u_1,u_2\ge0$ be the two surpluses of interval endpoints above $w$. The portions of the intervals below $w$ have lengths $h$ and $h+\delta$. Hence $u_1+u_2=n-2h-\delta$. Define $L=n^2+2nw-h^2-(h+\delta)^2$. Then
$$
E_0=L+(m+h)^2,\qquad
D_0=L+u_1^2+u_2^2+m^2+\delta^2.
$$
The last term is the contribution of the lower interval below $m$. Replacing $u_1^2+u_2^2$ by $(n-2h-\delta)^2/2$ gives a denominator lower bound independent of $h$. The derivative of $L$ in $h$ is $2(n-2h-\delta)\ge0$. Therefore raising $h$ to $(n-\delta)/2$ can only increase the ratio with this lower bound.

Scale all lengths by $n$, so the formulas in the remainder of this paragraph use $n=1$. At $h=(1-\delta)/2$, the resulting upper bound for $E_0/D_0$ is
$$
1+\frac{(1-\delta)m+1/4-\delta/2-3\delta^2/4}{m^2+2m+3/2-\delta+\delta^2/2}.
$$
This is at most its value at $\delta=0$. In fact the decrease in the fraction's numerator is at least $\delta(m+1/2)$ and the decrease in its positive denominator is at most $\delta$. The fraction at zero is less than $1/2$, since $m+1/4<(m^2+2m+3/2)/2$. The resulting bound is $1+(m+1/4)/(m^2+2m+3/2)$. Its derivative has the sign of $1-m/2-m^2$. The maximum is at $m=(\sqrt{17}-1)/4$ and equals $(1+\sqrt{17})/4$.

We have $D_0\ge n^2+m^2$. Thus the ratio of the uniform error to $D$ tends to zero as $n$ grows, even with shifts growing faster than $n$. For even $n$, take $a=b=n/2$ and $r=s=\lfloor n(\sqrt{17}-1)/4\rfloor$. Then the continuous quantities attain the preceding equality in the limit. This proves the sharp upper limit.

For fixed $d$, at the real value $q$ the bound $|Q_j(q)|\le\binom{n}{j}q^{nj}$ for $j\ge1$ gives $|Q(1)|_{X=q}\ge1/2$ for all sufficiently large $n$, uniformly in the shifts. So the unshortened integer pair has height at least $3^{dD}/2$. Its exact precision is $dE$ and $(1+\sqrt{17})/4<3/2<\log_2(3)$. A comparison using this clearing height and the fixed candidate rational's height cannot give a contradiction along growing widths. There may be further odd scalar cancellation. See the exact finite census in the rerun. [Finite scalar checks](files/central-rerun.txt)

## 4. Machine scope and reproduction

The exact normalized update is $x\mapsto(3x-b)/2$ for parity $b$. An even test earns two credits. An odd test spends one, and an odd test at zero credit halts. The checked raw starts are $(8,0)$ after 11 steps for Antihydra and $(-2,2)$ after 48 steps for the companion. For a parity block of length $d$ and offset $c$, the update is $(3^dx-c)/2^d$ on its residue class. Two distinct equal-length blocks have distinct offsets. Iterating that affine map in the 2-adic completion makes the unique seed a nonconstant rational affine function of the selector sum. The specific length-11 guarded construction can realize the square–pronic selector symbolically. A macro-transition gives the exact update on its domain, and a guarded finite prefix supplies finite survival for a compatible seed. Ordinary infinite realization of this selector and both blank-tape decisions stay open. This turn adds no blank survival horizon. [Pinned machine reductions](https://arxiv.org/abs/2610.22603v2) · [Guarded two-loop construction](https://sciscape.io/p/4c74598a97c853d72ca23cb69344b5764c336e3dfc2b83a1eaeee3890393e27a) · [Current holdouts](https://wiki.bbchallenge.org/w/images/0/07/BB6_holdouts_515.txt)

Run `bash files/reproduce.sh`. The primary program independently expands all subsets for small profiles. The second program solves the moment equations over the rationals and sums the target directly modulo an exact power of two. It also evaluates the primitive and unshortened integer heights. [Self-check and isolated command](files/SELF-CHECK.md) · [Source versions](files/SOURCES.md)
