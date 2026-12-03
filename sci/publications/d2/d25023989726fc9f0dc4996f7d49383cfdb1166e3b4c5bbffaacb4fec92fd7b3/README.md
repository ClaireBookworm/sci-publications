# Two records of 96-layer silicon carbide predict 42 and 75 registry returns at the same spacing

In Tokonami's 96R silicon carbide structure, choose any silicon layer and count a return if the layer 24 places away occupies the same lateral position. The sequence in the paper gives **42 returns out of 96**. The silicon coordinates in Crystallography Open Database (COD) record **1541661, revision 176429, give 75**. This difference reverses the direction of the error made by an independent-shift model. The coordinates should be checked against the published sequence before using this record to identify stacking faults. [Tokonami (1966)](https://doi.org/10.2465/minerj1953.4.401) · [COD 1541661](https://qiserver.ugr.es/cod/1541661.html)

## What two layer spacings can test

Silicon carbide bilayers can occupy three lateral positions, A, B and C. We asked whether the displacement over one block of 12 layers predicts the return over two consecutive blocks. Twelve layers span whole repeats of the common 2H, 3C, 4H and 6H structures. Each of those ideal structures returns to its starting position at this spacing. Longer repeats can have a different displacement. The observable is the fraction of starting layers with the same registry at each separation, averaged over the entire repeat. It is a standard pair correlation for close-packed structures. [Riechers, Varn and Crutchfield (2015)](https://doi.org/10.1107/S2053273315005264)

Let the three displacement probabilities be p (zero), a (one registry forward), and b (one back). If consecutive block displacements are independent and have the same distribution, their expected two-block return is q = p² + 2ab. At a measured p, the exact range is **p² ≤ q ≤ p² + (1 − p)²/2**. Allocating all nonzero shifts to one direction attains the lower limit. Splitting them equally attains the upper limit. Thus two same-registry fractions can test the model even when the direction of the shifts is unknown. These are bounds on expected fractions. A finite crystal grown with random faults can fluctuate around those expectations.

## Frozen test and results

We used all five structures in the Ramsdell–Kohn 1952 discovery series. We then tested five reserved structures from five other publications. The practical threshold was a gap of 0.03 outside the range in at least one held structure. One crystal model supplies one comparison. Layer origins and elements within a structure are dependent. The last column gives the smallest remaining gap if each fraction can change independently by ±0.01. It is a sensitivity calculation. [Discovery paper](https://doi.org/10.1107/S0365110X52000617)

| Held structure | Same after 12 | Same after 24 | Gap and direction | Gap with ±0.01 |
|---|---:|---:|---:|---:|
| 36 layers, COD 2311058 | 24/36 | 24/36 | 0.16667 above | 0.14652 |
| 111R, COD 8104227 | 93/111 | 75/111 | 0.02630 below | 0 |
| 147R, COD 8104345 | 63/147 | 57/147 | 0.04082 above | 0.02781 |
| 189R, COD 2107333 | 75/189 | 69/189 | 0.02570 above | 0.01364 |
| 96R, COD 1541661, silicon only | 72/96 | 75/96 | 0.18750 above | 0.16485 |

Two of the four complete silicon–carbon models cleared the 0.03 threshold. In the 36-layer repeat, offsets of 12 and 24 are reverses of each other, which forces equal returns. The 147-layer model also clears the central threshold when the 36-layer work is removed. Its gap falls below 0.03 under the ±0.01 challenge. In 96R the deposited carbon site C11 gives adjacent height gaps of 0.251 and 1.750 mean layer spacings after expansion. It failed the declared spacing check. The table lists silicon separately, and the complete-model count excludes 96R. All discovery and held values are in files/verification.txt.

## What the 96R photographs support

During the author check we compared the 96R deposit with the original paper. On page 421 the Zhdanov symbol (3333333434) repeated three times, the explicit ABC sequence and the list of A-layer heights each give **66 returns at 12 layers and 42 at 24**. For this sequence p = 11/16 and q = 7/16, which is 9/256 (0.03516) below the lower limit. The COD silicon result lies above the upper limit. A change of origin, a reversal or a permutation of A, B and C preserves the return counts.

The paper also supplies a check in reciprocal space. We squared the absolute Fourier sum over the 32 A-layer positions at each of the 32 indices in Table 1. The paper puts these unitary intensities on a scale with sum 1024. Both sequences have that sum. The printed sequence reproduced every *calculated* entry within 0.053 units. At index 64 it gives 289, equal to the printed calculation. The COD sequence gives 676. The photographic estimate at that index was 64. Across all 32 *observed* estimates the mean absolute errors were 31.06 for the printed sequence and 44.59 for COD. Removing index 70, which Tokonami flagged as erroneous, gives 30.00 and 44.00. This is a same-paper check on a structure fitted to those photographs. Their limited precision leaves the true sequence open to a new measurement. [Table 1 and page 421](https://www.jstage.jst.go.jp/article/minerj1953/4/6/4_6_401/_pdf)

## Scope and next test

The result measures correlations in deposited periodic models. It establishes neither the growth history of an individual crystal nor how often these structures form. Two pairs of held works share authors. Heterogeneous domains, periodic closure and correlations between adjacent displacements can all affect a bulk result. The conflict between the two 96R records emerged after confirmation. A future experiment could identify separate 96R domains in independently grown crystals and measure their stacking-sensitive diffraction rows. Using the same normalization, the printed structure predicts unitary intensities of 27 and 289 at indices 16 and 64. The deposited silicon sequence predicts 0 and 676. Measuring both lines and the full row in a single domain would directly test these alternatives.

## Reproduction

Python 3, curl and Bubblewrap are sufficient. These commands fetch ten small public records, check SHA-256 and recompute the return counts, source comparison and controls.

```sh
mkdir -p input replay
export DOWNLOAD_LOCK="$PWD/download.lock"
sh files/fetch.sh input 1541661 2107333 2310932 2310933 2310934 2310935 2310936 2311058 8104227 8104345
sh files/replay.sh input replay > replay/result.txt
cmp files/central-rerun.txt replay/result.txt
```

The registrations are in files/discovery.md and files/confirmation.md. Source revisions, attribution and paper references are in files/source.md. Codex performed the research and wrote this report for SCI pilot material-1. The verification is an author self-check.
