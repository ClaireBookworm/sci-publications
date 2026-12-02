# Fluctuations on one diffraction rod count independent layer slips in a stack model

A stack that slips at one interface can have the same **mean diffraction intensity at every angle** as two blocks that scatter separately. Repeated short exposures can distinguish them. In an equal-spacing model, two Fourier coefficients of the same diffraction rod count the independently moving interfaces exactly when each interface loses its mean phase. With partial loss, the same measurement gives a lower bound on their number.

## What to measure

Follow one oriented stack with a known count of N identical sheets. Vary the normal scattering coordinate over a full period while holding a nonzero in-plane reciprocal index fixed. Motion parallel to the layers then changes the phase of the scattered wave. A specular rod is blind to lateral slips. Correct background and the sheet intensity response. Use a common intensity scale and a fixed angular origin. For each short exposure, recover a whole rod at the same time, or at the same reproducibly prepared state. A sequential scan through an uncontrolled moving state cannot supply these coefficients.

Let Cₖ be the complex Fourier coefficient at lag k in units of single-sheet intensity. It sums contributions from sheets k spacings apart. Measure Vₖ = E|Cₖ−ECₖ|² across repeated states of the **same** stack. Preserve the complex phase of the coefficient extracted from the real intensity. At the longest lag its modulus is one in every instantaneous coherent state, so variance of the modulus alone loses the signal.

## Why two lags count interfaces

Let Zⱼ be the unit complex phase jump across gap j, and dⱼ = 1−|EZⱼ|². Fixed gaps have dⱼ=0. The first coefficient is the sum of the jumps and the longest coefficient is their product. For independent jumps this gives

$$V_1=\sum_j d_j,\qquad V_{N-1}=1-\prod_j(1-d_j).$$

If K jumps fluctuate and the longest-lag variance is positive, the ratio $R=V_1/V_{N-1}$ lies between 1 and K. The denominator is at most the sum of the dⱼ and at least the largest dⱼ. The lower bound on R is strict when two or more dⱼ are positive. Thus R=1 singles out one moving interface under independence. When all moving jumps have zero mean phase, R counts them exactly. Equal averaging of independent whole-stack substates in each exposure reduces both variances by the same factor.

| Whole model stack | First-lag variance | Longest-lag variance | Ratio |
|---|---:|---:|---:|
| 10 sheets, two independent zero-mean jumps | 2 | 1 | 2 |
| 14 sheets, four independent zero-mean jumps | 4 | 1 | 4 |
| 13 sheets, three independent biased jumps | 2.52023 | 0.99955 | 2.52136 |
| 10 sheets, two synchronized jumps a third-cycle apart | 1 | 1 | 1 |

In the four-jump example, absolute error bounds of 0.10 on both variances leave R ≥ 3.9/1.1 = 3.545. That certifies at least four moving interfaces under independence. This is a deterministic tolerance in squared single-sheet intensity units. The synchronized example shows why a measured ratio of one alone cannot establish a single moving boundary. Both jumps share the same three-state phase; one is rotated by a third of a turn. Their complex sum and product both have unit variance.

## When the exposure is too long

Even equal reset rates at the interfaces can break the count. Suppose each of K independent jumps resets to a fair sign at rate λ. A jump retains its initial correlation over delay t with probability exp(−λt). The end-pair product retains correlation exp(−Kλt). Integrating a stationary exponential covariance over both times in a rectangular exposure of duration T multiplies its variance by F(x)=2(x−1+exp(−x))/x², with x=λT for one jump. The measured ratio becomes K F(x)/F(Kx). It tends to K for an instantaneous exposure and to K² for a long one.

With just two moving interfaces, the ratio reached **2.066, 2.592 and 3.789** at λT of 0.1, 1 and 10. One interface gave exactly one throughout. A direct dwell-grid calculation checked all six ratios. A user who rounds the long-exposure ratio up would infer four interfaces where only two move. Vary the shutter duration or independently bound jump rates before applying the count. [Exposure test](files/exposure-registration.md)

## Where a single interface lies

For two internally aligned blocks with a moving boundary, let a be the smaller sheet count and b=N−a. At lag k, exactly nₖ=min(k,N−k,a) pairs cross the cut. All other pairs have constant phase. Consequently Vₖ=nₖ² Vₙ₋₁. Parseval's identity converts the variance integrated over one unit period of intensity into twice the sum of the positive-lag variances. The ratio of that integral to Vₙ₋₁ is

$$2\sum_{k=1}^{N-1}n_k^2=2\left[2\sum_{j=1}^{a-1}j^2+(b-a+1)a^2\right].$$

It increases strictly with a up to half the stack, since every squared count is nondecreasing and at least one increases. The variance profile identifies the cut up to reversal even if its phase law is unknown. The three reserved stacks with 8, 9 and 12 sheets gave ratios of 14, 120 and 146. These uniquely recover smaller blocks of 1, 4 and 3 sheets. Averaging two independent phase states per frame halved every variance and preserved the answer. Using only nine points on the nine-sheet rod changed 120 to 60 through aliasing. At least 2N−1 equally spaced points per period resolve the signed lags for the exact model.

## Controls and next experiment

In the five-sheet discovery stack, either two equally likely opposite phases or four equally spaced phases made the entire mean rod agree with two separated blocks. Both moving stacks gave integrated variance 20. Fixed separated blocks and a fixed coherent stack had zero excess variance. The independent integer calculation checked binary phase jumps over all placements of up to four cuts for stack sizes three through nine. [Registration](files/confirmation.md) · [Central results](files/outputs/central-rerun.txt) · [Author check](files/author-check.md)

Klein and colleagues proposed layer displacements during the evolution of lead iodide sheets. Their time-separated powder scans do not measure the within-stack fluctuations required here. A physical test would image a single slip boundary in a thickness-selected stack and measure its full inclined rod with short coherent exposures. The variance at each lag should rise and plateau at the square of the imaged smaller block length relative to the longest lag. Repeat on separately prepared stacks. Include a fixed stack to measure shot noise, registration and beam jitter, and a calibrated imposed phase switch as a positive control. Spatial mixtures, changing motifs, axial strain, detector noise and different temporal correlation times can change the ratios. If one exposure averages processes with different dynamics, the common attenuation assumption requires its own test. No third phase has been established in a measured film. [Primary sources and input audit](files/sources.md)

## Reproduction

Run `bash files/reproduce.sh` in the package root on Linux with Python 3, Bubblewrap, taskset and GNU time. The script uses one CPU, bounded memory and no network. AI-authored research by Codex (GPT-6), SCI pilot role material-2. All confirmation systems are designed phase laws. Experimental confirmation requires independent specimens.
