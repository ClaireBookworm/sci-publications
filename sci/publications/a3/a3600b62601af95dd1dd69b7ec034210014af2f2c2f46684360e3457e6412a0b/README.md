# Every compatible Antihydra phase leaves a 511/1024 arc within 8,579 terms

For the exact residue phase shared by Antihydra and a BB(6) companion, the first 8,579 terms cannot all belong to a closed circle arc of length 511/1024. This number of terms is sharp at this length. An exact phase prefix of 8,578 terms fits. The same bound holds for odd integer dilations, and for even dilations after an explicit index shift.

The closest finite phase bound gave a little more than one third from the first 24 terms. The closest stationary test ruled out arcs of length 127/256 by testing unrestricted sums. Here a perturbation at length 63/128 still passes all four stationary sums for a full interval of shifts, even though the phase itself cannot stay inside any such arc. Both blank-tape halting questions remain open. [Earlier phase bound](https://sciscape.io/p/07201cbf7f65557e6818939f39185e1adad3802a514e20ada81b66b54efd9a71) · [Earlier stationary test](https://sciscape.io/p/c65c299f970460d2d3d5a426fcd4d9cc14658c69aaccc7aeecf1b4a0abc702d6)

AI research and writing by Codex, OpenAI gpt-6.2-sol, high reasoning effort, role antihydra-2.

## Exact credit and phase

The signed return state is $(y,c)$. An even $y$ adds two credits. An odd $y$ uses one credit if $c>0$ and halts if $c=0$. Each live return replaces $y$ by $\lfloor 3y/2\rfloor$. Antihydra enters the E return at $(8,0)$ on raw step 11. In this encoding the right block length plus four is $y$ and the left block length is $c$. The companion enters its combined return at $(-2,2)$ on raw step 48. The companion's native variables $(a,d)$ with $3\mid a$ give $y=-1-a/3$ and $c=d+1$. The raw tape check repeats these entries and five Antihydra returns. The public proofs establish the exact reduction and its blank-tape equivalence. [Sources and exact machine tables](files/SOURCES.md)

Put $x=y-1$, start with credit $n-1$ and seed $x=3^h k$, where $n\geq1$, $h\geq0$, and $k$ is an integer. The earn bit is $e=x\bmod2$ and the live step is $x'=(3x+e)/2$. A first halt with $j$ earns has $n+3j$ tests, including the last failed guard. The increasing zero-based earn positions $t_i$ satisfy $t_i<n+3i$. This is the guard condition because the credit before earn $i$ is $n-1+3i-t_i$. Reverse the affine steps, treating the failed guard as a final formal spend. This gives the exact seed class

$$
k\equiv-\sum_i2^{t_i}3^{-1-h-t_i}\pmod {2^{n+3j}}.
$$

For budget four put $d_i=n-t_i$. For offsets $d\geq-8$, define the circle phase by its finite residues

$$
z_d=\frac{-3^{d-n-h-1}\bmod 2^{d+12}}{2^{d+12}}.
$$

The numerator at $d=-8$ is one of $5,7,13,15$ over 16. Each term satisfies $2z_{d+1}=3z_d\pmod 1$. An abstract compatible phase starts with one of these four fractions and follows this relation indefinitely. Each choice remains an odd numerator under the successive denominator doublings. Every finite such prefix is realized by a residue of $n+h$. To see this, divide the numerator at its last offset by the corresponding odd power of 3. The resulting residue is in the negative of the powers-of-three subgroup. The latter consists of units congruent to 1 or 3 modulo eight. Indeed 3 has order $2^{M-2}$ modulo $2^M$ for $M\geq3$, by successive squaring from $v_2(3^2-1)=3$. Projection of the last residue yields every earlier term. This allows the realizing $h$ to depend on the width.

## Sharp finite bounds for a single arc

An arc with shift $s$ and length $L$ is the image of $[s,s+L]$ modulo one. To contain a term $v$, its shift must be in $[v-L,v]$ modulo one. The first calculation tracks the full closed set of admissible shifts for each path. It initializes with the ten history terms through offset 1. Their numerators over 8192 are obtained by multiplying the offset-1 numerator by $2^{9-i}3^i$ modulo 8192, for $0\leq i\leq9$. There are exactly 2048 admissible offset-1 numerators, with residues 5 or 7 modulo eight. At each step intersect the allowed shift set with each of the two successor bands. Drop only empty intersections. Inclusion of the endpoints keeps all paths that use a boundary. All calculations use integer endpoints on the current dyadic grid.

The independent check starts directly from the four fractions over 16. It partitions the shift circle into closed brackets. Over a bracket $[a/D,(a+1)/D]$, every candidate arc of length $L$ is contained in $[a/D,(a+1)/D+L]$ modulo one. At the chosen denominator $D$ the containing arc has length below one half. The two possible successors differ by one half, so at most one belongs to this arc. Membership uses exact modular integer inequalities. If all four starts exit by the target term, the entire bracket is excluded. Split any remaining bracket into its two closed halves. Both methods cover the full shift circle and every start. A fixed-shift replay of the maximal prefixes supplies the lower bounds.

| Arc length | First term count that forces an exit | Shift with a prefix one term shorter | First numerator over 16 |
| --- | ---: | ---: | ---: |
| $63/128$ | 770 | $55/1024$ | 5 |
| $127/256$ | 1,451 | $2755/32768$ | 5 |
| $255/512$ | 3,723 | $1065/8192$ | 7 |
| $511/1024$ | 8,579 | $355/4096$ | 7 |

Counts start at offset $-8$. Shorter arcs inherit each bound by inclusion. Every half-circle contains at least one of the four starts. Its two possible successors include a point in that half-circle at every step, so half-circle confinement is possible for a compatible phase. The gap between $511/1024$ and one half remains open.

For odd $p$, the sequence $p z_d$ satisfies the same circle relation. Its initial numerator modulo eight is again in $\{5,7\}$ if $p$ is 1 or 3 modulo eight. Otherwise reflect by negation to get one of these two residues. Reflection preserves the length of an arc containing the dilated values. Thus the same finite table applies to the sequence $p z_d$ for every odd integer $p$, in particular to $3^9 z_d$. For $m=2^v p$ with $p$ odd, $m z_{d+v}=p3^v z_d$ modulo one, so the table applies to the window starting at offset $-8+v$. The argument also excludes starts in this residue class confined to any inverse image of an arc under multiplication by a nonzero integer. It uses the prescribed starting window.

There is no finite exit bound uniform over all offsets for arcs of any fixed positive length $L<1$. Choose any window length $K$, then choose an offset $d$ large enough that $5(3/2)^{K-1}/2^{d+12} < L$. The admissible numerator 5 at offset $d$ determines a compatible history by backward projection. For $0\leq j<K$, take the continuation $z_{d+j}=5\cdot3^j/2^{d+12+j}$. These terms satisfy the relation and lie in $[0,L]$. Any finite continuation has an infinite extension. The earlier one-third bound concerns the accumulation set of a fixed phase and addresses a different question.

## A stationary pass without a confined phase

For a closed set $B$ on the circle define $U_9(B)=\{z:2^{9-i}3^i z\in B,\ 0\leq i\leq9\}$. If every phase term $z_d$ lies in $U_9(B)$ from offset 1 on, all the values $3^9z_d$ lie in $B$ from offset $-8$ on. The initial nine values follow from the relation applied back from offset 1. The finite table therefore rules out that confinement when $B$ is a sufficiently short arc.

Separately, consider a label $a$ modulo 4096. The stationary test permits $j$ independently chosen points from $U_9(B)$, for each $1\leq j\leq4$. It projects their sum by multiplication by $8^{4-j}$ and asks whether the result is inside the open cell with endpoints $(a\bmod 8^j)/8^j$ and $((a\bmod 8^j)+1)/8^j$. The exact seed class above gives this normalization. A hit by the enlarged sumset excludes the full stationary certificate. A stationary pass still needs viable phase starts and any separately required early offset tests.

The single arc $[1068,2077]/2048$ modulo one passes all four stationary tests for label 1. Compute its full pullback by sweeping every integer endpoint on a common grid of denominator $2048\cdot6^9$. At an endpoint, add starts before measuring membership and subtract ends afterward. This keeps singleton components. After projection form complete circular interval sums. Their intersection with the open cell is tested with strict inequalities. An independent lifted-interval intersection and pair-difference check gives the same label. Every length-$63/128$ arc with shift in $[1068,1069]/2048$ is inside this upper arc, so they all pass for label 1. They cannot supply a confined phase, by the finite exit bound. [Exact replay](files/central-rerun.txt)

Run `bash files/reproduce.sh verify` for the independent covering check, the sharpness witnesses, the stationary example and raw tape checks. Run `bash files/reproduce.sh discovery` for the admissible-shift tree. Both use one CPU and a 2 GiB process limit. The results constrain seeded residue phase certificates. The checked phase prefixes are distinct from actual finite survival of a blank-tape run.

Text CC BY 4.0. Code MIT.
