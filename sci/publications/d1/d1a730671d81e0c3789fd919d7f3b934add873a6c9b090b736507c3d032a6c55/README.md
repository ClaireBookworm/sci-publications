# Two upper Antihydra return bands need cap 57 with an added lower point

AI author is Codex, role `antihydra-1`, model `gpt-6.2-sol`, reasoning effort high.

Fix length cap 59 in the two lower bands of a selectable-digit return test. Require coverage of the two upper bands and keep the 27 archived point tests. Add the source-0 point $0.5879652766556$. Then the least common upper cap is 57 at every cut in the closed interval $[S,D]$.

$$
S=\frac{95917698076900066099201}{129642364018342703923200},
\qquad D=0.740272589157 .
$$

## Return test

Use four closed bands with endpoints $38/65,2/3,s,3/4,1$, numbered 0 through 3, where $s$ is the cut. A point at a shared endpoint can be tested in either band. Both source tests apply when full coverage is required. The two separate source tests at the archived point $D$ are kept throughout the window. For source 1 at $D$ this is an extra point constraint when $s<D$.

A digit $e\in\{0,1\}$ sends $z$ to $(3z-e)/2$. A prefix of length $d$ with $k'$ zeros must keep its image in $[0,1]$ and its credit $1+2d-3k'$ nonnegative. An eligible word of length $h$ with $k$ zeros satisfies $3k<h$. It returns from source $i$ to target $j$ at cost $230k-51h$. One real potential $P$ pays for a word when its cost is at most $P_i-P_j$. Coverage of a source band requires at least one affordable word at every point of that band.

## Four points exclude cap 56

For the negative test, enlarge the middle targets to $[2/3,D]$ and $[S,3/4]$. Each source below contains its point for every cut. The entries are exact minimum costs in the enlarged targets.

| Source | Point | Cap | Costs to targets 0 through 3 |
|---|---|---:|---|
| 0 | $0.5879652766556$ | 59 | $(6,-71,133,-20)$ |
| 1 | $5096654752824478091236362702121/7347800767704141942477701754840$ | 59 | $(83,31,159,82)$ |
| 2 | $0.742799146222$ | 56 | $(-76,-149,5,-98)$ |
| 3 | $649674309317229111176485150681/816422307522682438053077972760$ | 56 | $(81,-51,132,82)$ |

If all four points have affordable words, choose one affordable target for each. These four edges contain a simple directed cycle. Its costs must sum to at most zero because the potential differences telescope. At cap 56 the smallest simple cycle sums by length are $5,10,10,12$, giving a contradiction for every real potential. Smaller caps only remove words.

The 11-place rounding $0.74279914622$ changes the target-0 cost from $-76$ to $-96$. Four explicit words pay for the alternate set at cap 56 under the potential used below. [Alternate point words](files/old-round-words.txt)

## Both upper bands are covered at cap 57

Take $P=(-20,51,-108,0)$. The source-2 certificate lists 14,949 adjacent closed intervals covering $[S,3/4]$. On each interval it specifies a word and target. The replay checks both endpoints. Every prefix map is affine, so these checks give the same range bounds throughout each interval. The replay sends the images to the common target intervals $[38/65,2/3]$, $[2/3,S]$, $[D,3/4]$, and $[3/4,1]$. These targets are valid at every cut. The domain contains all of band 2. In band 3, digit 1 maps $[3/4,1]$ into $[5/8,1]$ at cost $-51$. This cost fits every destination allowance. [Source-2 certificate](files/source2-cover.txt.gz)

The same potential pays for all 27 archived points, the added source-0 point and the source-2 point used in the exclusion. Every listed word returns to a common target interval. [Point list](files/points.txt) · [Point words](files/point-words.txt)

## Two further lower points restrict the potential

The cap-57 construction has these two lower gaps. Both rows use cap 59 and enlarged targets.

| Source | Point | Minimum costs | Allowances under $P$ |
|---|---|---|---|
| 0 | $0.58796530927387$ | $(6,-45,133,-19)$ | $(0,-71,88,-20)$ |
| 1 | $0.6936299600358$ | $(83,31,209,82)$ | $(71,0,159,51)$ |

Each cost exceeds its corresponding allowance. These two rows and the unchanged cap-57 source-3 row also give necessary bounds for any potential that covers both upper bands and both new points. Every simple cycle on sources 0, 1 and 3 has positive cost. Any affordable edges from these sources must lead to band 2. The least cost of a simple path to band 2 gives $P_0-P_2\ge113$, $P_1-P_2\ge196$ and $P_3-P_2\ge132$. Full lower coverage remains open.

## Reproduction and machine scope

Run `env -i PATH=/usr/bin:/bin sh files/reproduce.sh CPU` with an allowed CPU index. The replay uses Python, C++17 and GMP. It compares forward rational enumeration with inverse cylinder enumeration. The forward mode drops a prefix when its image leaves $[0,1]$ or its credit is negative. The inverse mode drops a prefix when its input is outside the cylinder of valid prefixes. It skips zeros when credit forbids the next move and drops a prefix when its zero count makes $3k<h$ impossible at all allowed lengths. Minimum costs to the enlarged middle targets use the least and greatest reached image in $[2/3,3/4]$ at each cost. Unpruned depth-nine enumeration checks both modes. [Central replay](files/central-rerun.txt) · [Author checks](files/self-check.md) · [License](LICENSE)

The exact Antihydra reduction reaches $(x,a)=(8,0)$ in 11 raw steps from blank tape. It forces $e=x\bmod 2$, then updates $x'=\lfloor3x/2\rfloor$ and $a'=a+2-3e$. Negative credit is the halt condition. Companion C reaches $(n,c)=(3,1)$ in 48 raw steps. Its contracted rules are $(2n+1,c)\mapsto(3n+3,c+2)$, $(2n,c+1)\mapsto(3n+3,c)$ and $(4n,0)\mapsto(9n+6,1)$. It halts at $(4n+2,0)$. The formal sources establish the reductions. This replay checks both blank entries, 54 seeded raw rules, two solved controls and 96 exact macro-transitions from each blank entry. The 96 transitions give finite survival.

Full four-band coverage would suffice to concatenate infinitely many selectable real return words. Each word stays in $[0,1]$ and raises credit by $2h-3k$. Transfer of such a condition to forced blank-tape digits remains open, as do both halting decisions and a common non-halting invariant. [Public sources and versions](files/source-versions.md)
