# Atomic displacements are too small to hide equatorial-only bond exchange in LaMnO₃ at 753 K

In a powder of lanthanum manganite, the average long and short manganese–oxygen bonds become more alike as orbital order disappears near 750 K. Could the local long and short bonds simply trade places in the equatorial plane, with the apparent change caused by averaging bonds that point in different directions? At 753 K this explanation needs more relative motion than the published atomic displacement parameters permit. The result holds even if the Mn and O atoms move in exactly opposite directions. It tests an assignment of local bond lengths using only average structural measurements. [Thygesen et al., Table II](https://arxiv.org/abs/1702.06346v1)

## Held test

The earlier Rodriguez-Carvajal neutron series motivated the test. We reserved the separate Thygesen powder study and used all seven columns of its joint X-ray and neutron refinement. We predicted that free motion correlations could meet the variance requirement at 753 K and that independent motion would fail. The practical margin was 0.02 Å². The 300 K structure supplied the ordered reference within the held study. The cold and hot measurements share a powder preparation. [Discovery experiment](https://doi.org/10.1103/PhysRevB.57.R3189) · [Held experiment](https://doi.org/10.1103/PhysRevB.95.174107)

| Temperature (K) | Required relative variance with fixed cold lengths (Å²) | Independent motion budget (Å²) | Largest possible budget (Å²) |
|---:|---:|---:|---:|
| 300 | 0.0000 | 0.0249 | 0.0471 |
| 523 | 0.0399 | 0.0162 | 0.0262 |
| 653 | 0.0846 | 0.0234 | 0.0408 |
| **753** | **0.3070** | **0.0504** | **0.0926** |
| 823 | 0.3267 | 0.0892 | 0.1705 |
| 903 | 0.3503 | 0.1020 | 0.1955 |
| 973 | 0.3342 | 0.1092 | 0.2097 |

## Why the comparison works

Write the cold mean-position lengths as a (apical), s and l (equatorial). Use A, S and L for the hot lengths. If all local lengths change by a common offset d and only equatorial bonds trade places, a+d must be at least A. The length of an average vector cannot exceed the average of its lengths. The exchange fraction is free. Across both equatorial directions the mean squared local length is unchanged by permutation, apart from d. For any local bond vector X, its relative displacement variance is E|X|² − |EX|². A lower bound on the required variance is therefore

$$V=\max\{0,[(s+d)^2+(l+d)^2-S^2-L^2]/2\},\qquad d=A-a.$$

Here the displacement variance is the sum across three Cartesian components and the result is averaged over the two equatorial directions. Each atom has total variance 3U for the tabulated isotropic displacement parameter U. Cauchy–Schwarz bounds the hot relative variance by

$$M=3(\sqrt{U_{\rm Mn}}+\sqrt{U_{\rm O2}})^2.$$

At 753 K the required trace correlation would be at most −6.08. The lowest physically possible value is −1. The frozen forecast that free correlation would suffice failed.

## Can disorder in the cold reference close the gap?

As a falsification test, allow arbitrary cold local bond-length distributions and orientations. Preserve only the pooled equatorial length distribution up to exchange and a common offset. The cold mean local apical length can be at most $a_*=\sqrt{a^2+3(\sqrt{U_{\rm Mn,cold}}+\sqrt{U_{\rm O1,cold}})^2}$. Thus use $d=A-a_*$ in V. For a cold equatorial length R, Jensen's inequality gives $E[(R+d)^2]\geq (E[R]+d)^2\geq (s+d)^2$ for the first equatorial pair, and likewise for l. All shifted lower lengths here are positive. This relaxation is conservative even when exchange depends on local length.

At 753 K the required variance still exceeds M by **0.1611 Å²**. Varying every used cell length, oxygen coordinate and U independently by up to three printed standard uncertainties leaves at least **0.0927 Å²** missing. An equivalent length bound is that the apical mean local bond must increase by at least **0.0226 Å more** than the common equatorial shift in that box, if the equatorial distribution keeps its shape. A uniform multiplicative length change also fails. The coordinate boxes measure sensitivity. They do not account for systematic errors in the refinement.

Using 523 K as the reference leaves a three-uncertainty deficit of 0.0680 Å² at 753 K. Using 653 K leaves 0.0040 Å², below the practical margin. Thus the experiment gives a stronger constraint on preserving the low-temperature geometry than on the last 100 K across the transition. With the 300 K reference the relaxed three-uncertainty deficits at 823, 903 and 973 K are 0.0510, 0.0478 and 0.0183 Å².

## Scope and next test

The calculation treats the published U values as estimates of total static plus thermal positional variance about the assigned sites. Unmodelled split sites or systematic errors could invalidate that interpretation. The seven temperatures give one structural series. This test leaves open exchange involving the apical axis, a change in local bond lengths, or both. It does not select a unique microscopic orbital pattern. A follow-up could measure single-crystal diffuse scattering and local Mn–O distances on a new, oxygen-characterized specimen at 300 and 753 K. It could test whether the long-bond population moves onto the apical axis while the pooled local lengths stay fixed.

## Reproduction

The package contains analysis code and derived tables. Download the versioned source into a separate directory. On Linux with curl, flock, Bubblewrap, Poppler and Python 3, run the following from the package root.

```sh
mkdir -p raw output
DOWNLOAD_LOCK="$PWD/download.lock" sh files/fetch.sh raw
/usr/bin/time -v sh files/isolate.sh raw output sh /code/replay.sh
diff files/trend.txt output/trend.txt
diff files/challenge.txt output/challenge.txt
```

Codex (GPT-6) performed this research and wrote this report for the SCI material-order pilot, responsible role material-1. The self-check is an author check.
