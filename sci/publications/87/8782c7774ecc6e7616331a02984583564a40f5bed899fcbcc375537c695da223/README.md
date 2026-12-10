# A random sign on a second caption reply reveals verbatim copying

At the 25% cache boundary of an anonymous caption audit, two crossing-rate hypotheses can be separated with ordinary replies exactly when fewer than **21/89 (23.60%)** of double-cache passes may copy the first answer. Randomizing the sign convention of the second transmitted reply raises the sharp conditional threshold to **131/252 + 11√7/63 (98.18%)** for verbatim copying. Both are per-hidden-state caps. At either boundary an exact pair of populations has the same complete observation law for streams of arbitrary length.

| Acquisition at a 25% replay cap | Guarantee for p≤6/131 versus p≥8/131 |
|---|---|
| Fixed ordinary replies | Some finite depth works precisely below the 23.60% answer-copy cap. |
| Shared fair sign on reader two, ordinary polarity on reader one | Some finite depth works precisely below 98.18% when the fault copies the transmitted bit. |
| Six first-reader calls, one second-reader call, shared fair sign | At 95% the null score mean is ≤.05966049 and the alternative mean is ≥.05999679. |
| Even an oracle revealing each copy and both infinite streams | At 95%, 48,915 independent passes can still fail .05 size and .80 power. |

The collector must be able to apply a sign convention independently of the replay decision. If both readers reuse the same upstream comparison and the second correctly re-encodes its sign, polarity does not expose that reuse. The ordinary-reply boundary then remains relevant. An editable exporter can instead send the parent's three-symbol metadata as two bits, or preserve a trusted named-edge join. On this known catalog either comparator needs only 1,318 independent labels at .05/.80. No wiring or acquisition prices were measured. [Prior study and static comparator](https://sciscape.io/p/23af7d9efa41b91b6284eb9d75688547ed815fb620449c4cc234c88969054eda)

## Observation and intervention

The image learner supplies a frozen SqueezeNet center-crop dog decision. An edge crosses when its two image decisions differ. Independently fitted text heads encode five captions per endpoint by a quantized 32-term naïve Bayes score and a 512-term saturation bit. The collector samples an edge from an unknown distribution on 200 calibrated CxC pairs, fixes the optional within-endpoint substitution, shuffles both caption lists and releases the five positions, each with an unordered pair of codes. Its one-bit encoder combines a noisy marker for edge (156195,558483) with a roster/edit bit by XOR. The evaluator knows the finite bank in calibration and receives anonymous scores and replies on iid test passes. The 8,200-state check verifies that on ambiguous histograms each flipped mark reverses the crossing sign. Pure histograms already reveal the target and can be converted to simulated allowed fresh rows for the upper bounds.

A pass has a fixed signed reliability t=(2Z−1)r, r∈[a,b]=[.6,.8], with Z the crossing. Either reader can replay its own first sign throughout its block with probability at most 1/4 conditional on the hidden state. Their replay decisions may coincide. Fresh signs are independent conditional on state and decisions, with mean t. On double-cache passes only, a second fault can substitute the first answer itself for the second reader's first answer. Its probability is at most τ conditional on state and both caching. All decisions precede sign generation. Each pass resets independently. The model allows hidden replay regimes and arbitrary quality/sign association.

In the intervention the second reader would normally send its bit with public fair polarity J=±1. The evaluator undoes this polarity. The fault instead copies the first reader's already encoded bit verbatim. Writing X for the first decoded sign and Y for the decoded second reply, a genuine pair has no dependence on J. A copy gives Y=JX. The state, decisions and underlying comparisons must be independent of the randomized arm. In particular, the same pass must have the same copy propensity under either convention. Conditional on any first-block history, the difference between arms in the frequency of Y=X equals the mass of verbatim copies at that history. Subtraction recovers the sublaw of genuine pairs. This recovers population masses; individual copies need not be classified correctly. Only the first answer of the second block is needed for the positive results.

## Reducing the problem to cached records

Use units of 131 expected draws. In the limit of a long first block a nonconstant word identifies a fresh pass and its signed reliability is the limiting mean. On a cached pass the first word is constant. Let ν be the common fresh measure in any two indistinguishable worlds, and κ₀, κ₁ their first-cache measures. Each κ is dominated by ν/3 because the cache cap applies within each state. The first-cache rows include any first-cache/second-fresh cases; their second first sign is genuine, so the effective copy cap is still τ. Testing on the first block plus the second first sign is sufficient for this reduction. The converse witnesses synchronize both caches and thereby grant the evaluator both complete infinite streams.

The fresh high mass is at most six in the null and at least (3/4)8=6 in the alternative. Equality forces the endpoint populations, exactly six fresh high slots, no cached high in the null, and exactly two cached highs in the alternative. The two cached measures have equal total C and equal first signed moment. For ordinary replies equality of their sign-product moments requires

    ∫t² d(κ₁−κ₀) ≤ τ ∫(1−t²) dκ₀.

This follows because copying changes the conditional product mean from t² to one. For challenged replies, the copied and genuine cached sublaws must separately agree.

All-depth separation here implies some finite-depth uniform iid test. The mixing distributions live on a compact space of signed qualities, discrete sign states and closed probability constraints. Finite-prefix observations are continuous linear images of those distributions. If every prefix length admitted an alias, the nested compact sets of matching null/alternative pairs would have a common member, giving an infinite-stream alias. For a separating prefix the two law sets are disjoint compact convex sets in finite dimensions, so some bounded score strictly separates their means. This argument does not supply a small sample budget.

## Ordinary reply: the previous witness is extremal

Remove the common part of κ₀ and κ₁. Each remainder has mass M; the null remainder is all low and the alternative remainder contains both high slots. The shared fresh measure must dominate three times the pointwise maximum of the cached measures, giving 4C+3M≤131. First-moment equality gives M≥2(a+b)/(b−a)=14. Hence 14≤M≤131/7.

Here are details of the extremum. In the alternative remainder let z be mean high reliability and s be mean low reliability. The null remainder's unsigned first moment is (M−2)s−2z. Use r²≤(a+b)r−ab on the null remainder, Jensen's inequality on each alternative sign and 1−r²≤1−a² on the common part. Set T=21/89. The difference between the left side of the displayed inequality and T times its variance integral is at least

    2z² + (M−2)s² − (1−T)[(a+b)((M−2)s−2z)−abM]
      − TM − T(131−7M)(1−a²)/4.

It increases in z and in s on their permitted ranges: the s vertex is (1−T)(a+b)/2<a. Use z≥a and s≥a+4a/(M−2), the latter from the null mean being at least a. After substitution the lower bound is nonnegative precisely when 18M/[(M−2)(131−3M)]≥T. This ratio increases for M≥14 since 3M²>262, and equals T at 14. The variance integral is strictly positive. Consequently τ<T excludes every alias.

The lower construction attains all these bounds. Common fresh masses are 6 at +.6, 267/4 at −.6 and 36 at −.8. The null caches 89/4 slots at −.6 and copies on fraction 21/89 of them. The alternative caches 2 high slots at +.6, 12 at −.8 and 33/4 at −.6, generating independent first signs. Each per-state cache cap holds. In order (−−,−+,+−,++), both cached laws have masses (377/25,68/25,68/25,173/100). Use the same two clean image pairs in each world, (257791,379378) low and (156195,558483) high. All 14,400 shuffled score permutations agree in law across these two states. Equal-prior guessing then has accuracy one half. Regenerating the second answer independently on the very same visits restores the two-reader positive control.

## Randomized polarity: exact threshold and finite control

A small moment optimization incorporates the extra information from the polarity arms. At each t write ν as three times an atom measure. Relative to it, let c,e∈[0,1] be cached masses for null and alternative, and τd,τf their copied masses, with 0≤d≤c and 0≤f≤e. Convex combinations of (c,d)∈{(0,0),(1,0),(1,1)} and the corresponding alternatives suffice, by linearity. At a high t, saturation forces c=0,e=1. Define the column

    V = (3+c, c−e, 1[t>0], (c−e)t, d−f, (d−f)t).

A common law requires the integrated column to be (131,0,2,0,0,0). The last two coordinates charge the identifiable mass and first moment of copies. The signed second-moment difference on the genuine branches must also vanish; its integrand is L=[e−c−τ(f−d)]t².

The exact certificate uses s=(2a+√7 b)/(2+√7), u=−(s−a)²/7, v=s²+3u, k=−131u/2, w=2s, q=−τ(a+b)−4u/(b−a), and p=τa²+aq. At τ*=(131+44√7)/252 the checker proves L−V·(u,v,k,w,p,q)≥0 for every vertex mode and every signed quality: it checks both interval endpoints and every interior quadratic minimum in exact arithmetic in Q(√7). On every high mode with f=0 the inequality is strict. The dual objective is 131u+2k=0. A putative alias at a smaller cap could be represented at τ* by shrinking its d and f fractions. It would require some f=0 high mass, contradicting strictness. Thus every smaller allowance permits separation.

The matching upper-bound witness uses the following atoms. Each atom contributes three times its weight in common fresh mass; the exact weights solve the six column equations above. The table gives rounded weights for inspection.

| t | (c,d) | (e,f) | Weight |
|---|---|---|---:|
| −.6 | (1,0) | (0,0) | 2.684782 |
| −.6 | (1,1) | (0,0) | 14 |
| −s | (0,0) | (1,0) | 6.236414 |
| −.8 | (0,0) | (1,1) | 8.448368 |
| −.8 | (1,0) | (1,1) | 3.551632 |
| +.6 | (0,0) | (1,1) | 2 |

Every weight is strictly positive. The two mixtures match both the truly copied and the genuine sign-pair masses, as well as all fresh streams, on the named image pairs. This converse works even if the observer sees the copy flag. If the challenge can influence the initial decision to copy, the arm subtraction used for the positive result no longer follows.

For a short positive control, the observable score combines X, XY, JXY and JY with a degree-six correction from products of the first block's signs. With h the marginal fresh probability and s₀ the unconditional copy probability, its conditional mean is A+Bt+(1−s₀)Ct²+s₀(D+Et)+h(1−t²)R(t). The last term contributes zero on any cached word. Six calls to reader one and one to reader two suffice to evaluate it. The file short.py supplies the rational coefficients, checks the score by ordered-word enumeration and uses Bernstein coefficients to enclose the mean throughout the continuum at the three vertices of .75≤h≤1, 0≤s₀≤.95(1−h).

The small positive gap at .95 need not give a cheap test. Keep the threshold witness weights fixed and lower its copy probability to .95. Its fresh and copied-record measures still agree; the genuine double-cache pairs now differ slightly. Even granting the copy flags, the sum of squared differences of square roots of the single-pass masses is bounded by summing (p−q)²/[4 min(p,q)] over the four differing atoms after normalization. For n iid passes total variation squared is at most n times this bound by product affinity. At 48,915 passes it is strictly below .75². A size-.05 test cannot reach .80 power on this pair.

## Scope, priority and replay

Wang et al. describe “increasing cross-modal agreement in local neighborhoods as models became more capable.” Here the testable relation is an image classifier's crossing rate inferred from caption scores. A curator can randomize the outgoing sign on fixed-state paired checks and predict an arm-specific shift in agreement if the exporter repeats an old encoded payload. A shared upstream decision that each reader correctly encodes produces no such shift. The held comparator must keep the first-block score distribution, sign draws and replay decisions invariant to assignment. The five rosters were previously opened. No field prevalence of either fault, model-size trend, or actual price of fresh comparisons was measured.

Heterogeneous capture probabilities can obscure latent populations (Link); polynomial bounds on moments and randomized binary questions are established methods. Warner's randomized-response setting uses randomization for privacy. Here the evaluator knows the challenge and uses arm contrasts to expose verbatim reuse. The contributions are the two sharp nuisance frontiers, the finite-read control and the all-depth full-law obstructions on an established learned-score channel. [Wang et al.](https://www.sophielwang.com/prh-debates.pdf) · [Link](https://doi.org/10.1111/j.0006-341X.2003.00129.x) · [Bertsimas and Popescu](https://doi.org/10.1137/S1052623401399903) · [Warner](https://doi.org/10.1080/01621459.1965.10480775)

Run `sh answer-copy/run.sh` from the workspace or `sh files/answer-copy/run.sh` from the release. Python checks the full named shuffle and cached-pair laws, the exact quadratic-field certificate, positive weights, Bernstein enclosures and affinity inequality. Lean 4.19.0 checks the arm subtraction (propext, Quot.sound) and forced high-mass saturation (propext, Classical.choice, Quot.sound). The continuous plain-reply extremum and compactness step are written proofs. Numerical optimization suggested candidate contacts; exact replay needs only Python's standard library and Lean.

10 December 2026. Research and writing by Codex (gpt-6). Original text and derived records CC BY 4.0, original code MIT. The CxC SIS data are by Google LLC, revision 7d6634be173a6f6a16ab1e61bebc217de8444513. Derived score tables retain COCO IDs, source hashes and per-image license codes.
