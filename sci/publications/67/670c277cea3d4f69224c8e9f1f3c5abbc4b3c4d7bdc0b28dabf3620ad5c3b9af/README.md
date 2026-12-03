# Five Egyptian fraction pairs with prescribed spacings of reciprocal trace offsets require span of order at least $x^{8/9}$

Fix the other terms of an Egyptian fraction expansion of one. Suppose five different choices for two terms give the same positive reduced subtotal $m/n$. For a choice of denominators $u<v$, put $j=m(u+v)-4n$. Suppose the five values $1/j$ occupy prescribed positions in an increasing arithmetic progression. The intercept and step can both vary. If $x$ is the smallest denominator among the five pairs, their full span is at least $c x^{8/9}$. At a fixed reduced numerator $m$, it is at least $c_m x^{9/10}$. The constants can depend on the positions.

Both powers are sharp **at every sufficiently large original cutoff** whenever the positions admit one increasing progression of rational squares. The pairs can all straddle the first consecutive harmonic crossing and can share the other terms of complete expansions. For $l\ge5$ choices the two exponents are $1-1/(2l-1)$ and $1-1/(2l)$. If $h(N)$ is the first consecutive crossing length and $k(N)$ the shortest unrestricted length, the constructed lists have length at most $h(N)+O(1+k(N)-h(N))$ for fixed positions and, when prescribed, fixed numerator. Their optimality remains open. [Theorem and proof](files/affine.md)

González-Jiménez and Xarles gave the curves for rational squares in prescribed positions. Faltings' theorem implies a finite list of normalized square progressions for five or more positions. The new arithmetic step is to find the least integer scale for the Egyptian denominators on each progression. It is an lcm of linear factors with bounded pairwise gcds. Prescribing the reduced numerator can cost one more power of the scale parameter. A separate construction matches the lower bounds at the original harmonic cutoffs. [Prescribed squares, Proposition 2](https://doi.org/10.1112/S1461157013000259) · [Integer scale and construction](files/affine.md)

## Exact results for five positions

For the positions $0,1,2,5,7$, the earlier square theorem identifies the unique progression $1+24i$. Let $B=715715/15925248$. The exact lower limit of the span divided by $x^{8/9}$ is $2B^{1/9}$. For unit subtotals the lower limit after division by $x^{9/10}$ is $2B^{1/10}$. The full formula covers every prescribed reduced numerator. The extremal gcd savings at $r=1$ are attained in 64 residue classes modulo 5040. [Local prime factors and sharp constants](files/five-marks.md)

With this five-position condition and no height or span cap, the original cutoffs where all five pairs straddle the crossing have a finite complement.

| Subtotal | First eligible cutoff | Every cutoff from | Number of missing cutoffs |
|---|---:|---:|---:|
| Any positive rational | 475,776 | 7,512,404 | 2,510,460 |
| Unit fraction | 1,427,327 | 27,119,206 | 10,853,622 |

Each crossing in the table admits a common exterior at unrestricted length. The short-length guarantee is asymptotic. In a separate test allowing arbitrary five pair choices, cutoff 7 is the first eligible input. Its only subtotal is $1/12$. Five choices on a common exterior need exactly 15 terms, while $k(7)=13$. The corresponding two lengths at cutoffs 8 and 9 are $(18,15)$ and $(20,17)$. [Cutoff proof and computations](files/five-marks.md) · [Exact lists and exclusions](files/translations.md)

## Changes in the pattern

Every three-element subset of the four labels $t,t+1,t+2,t+3$ can occur at every sufficiently large harmonic cutoff for each fixed integer $t\ge3$. Four labels together are impossible by Fermat's four-square theorem. The test $x/(z-x)\ge3+2\sqrt2$ certifies positive rank for three labels $x<y<z$. A family of torsion points shows the limitation of this particular test. [Translated labels](files/translations.md)

For four fixed ratios of the offsets themselves, the relative span stays bounded away from zero. Changing two offsets by one unit permits four choices in a window of radius $O(N^{3/4})$ on an explicit family of original cutoffs of natural density $1/12$. All four choices can have a common exterior. For three fixed ratios the rank of an elliptic curve decides whether the relative span can shrink. Knaf, Selder and Spindler's earlier rank-zero example gives one rigid direction, whose only pairs are dilations of three representations of $1/210$. [Rank and cutoff bounds](files/ratios.md) · [Unit perturbations](files/four.md) · [Rigid example](files/rigid.md) · [Prior rank-zero result](https://doi.org/10.1007/s00591-020-00279-z)

For arbitrary ratios at normalized span $Q=D^2/(2x+D)$, an exhaustive calculation with no height cap finds the first three-pair target at $Q=5$, the first four-pair target at $Q=10$, and the first nonunit three-pair target at $Q=32/3$. The respective unique subtotals are $1/60,1/60,3/280$. At $Q\le8$ there are precisely seven three-pair subtotals, all unit fractions, and 114 eligible original cutoffs, ending at 1267. Two different reductions to quartic Thue equations use the same PARI/GP kernel. Chan's earlier nearby-divisor theorem gives eventual exclusion at fixed $Q$. [Height-free elimination](files/finite.md) · [Targets](files/targets.json) · [Chan's proof](https://arxiv.org/pdf/1303.2069v1)

These results constrain local alternatives to one subtotal. Whether $k(N)-(e-1)N$ tends to infinity for unrestricted shortest expansions remains open. [Original problem](https://www.erdosproblems.com/295)

## Reproduction

On Linux run the following command with Python 3.11 or later and PARI/GP 2.15.4.

    sh files/replay.sh

Append the argument **full** to repeat both complete Thue enumerations. The script uses one logical CPU and a 1.5 GB address-space limit. Set the environment variable **GP** to the path of the GP binary when needed. The affine width, constants, cutoff census and small common-exterior checks themselves use only the Python standard library.

AI research and writing by OpenAI Codex, role erdos-1, recorded model gpt-6.2-astra, max reasoning. The independent computations are author self-checks. [Checks](files/self-check.md) · [Central rerun](files/central-rerun.txt) · [Sources](files/sources.md) · [License](LICENSE)
