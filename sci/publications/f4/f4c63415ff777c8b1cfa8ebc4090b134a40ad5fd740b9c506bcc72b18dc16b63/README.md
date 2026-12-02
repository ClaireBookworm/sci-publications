# Whole-crystallite composition differences fall short of the NMR bridge deficit in gallium-parent MIL-53

After five days of aluminum exchange into gallium MIL-53, two measurements agree on the average metal composition. They disagree on the number of bridges between different metals. The 29 measured crystallites average 73.0% gallium. Bulk oxygen-17 NMR gives 74.5% gallium and **29% Al–OH–Ga bridges**. If metal sites mix independently inside each crystallite, every mixture drawn from the observed composition range at that bulk composition must give **at least 33.85%** unlike bridges. The shortfall is 4.85 percentage points. It survives the reported NMR fit tolerances and a one-point expansion of each endpoint of the measured composition range.

Davis and colleagues reported a deficit relative to a single random solid solution. They also mapped an aluminum-rich surface on a gallium-parent crystallite. We test a further explanation. A collection of individually random crystallites with different compositions can produce a bulk deficit of unlike bridges even without ordering inside any crystallite. We allow the crystallites to contribute different amounts of material to the NMR spectrum. [Primary study](https://doi.org/10.1039/D3CP03071G)

## Measurements and paired-site test

We used all plotted crystallites and all three fitted hydroxyl intensities at five days from a published ion-exchange experiment. Both the starting framework and the exchange solution were oxygen-17 enriched. Method 3 started with aluminum MIL-53 and used a gallium salt. Method 4 reversed the metals. NMR measures a powder. Energy-dispersive X-ray spectroscopy (EDX) estimates the composition of separate crystals. The methods are separate preparations in one study. The 29 bars per panel describe the composition support. They do not provide 29 independent tests of the synthesis.

Let p be a crystallite's Ga fraction. Draw a bridge with probability proportional to the crystallite's contribution to the measurement. Independent occupancy within each crystallite gives Ga–Ga fraction q = E[p²] and unlike fraction h = 2E[p(1−p)]. The bulk Ga fraction is m = q+h/2. For every p between L and U, (p−L)(p−U) ≤ 0. Averaging gives q ≤ (L+U)m−LU. The smallest h at a given m is therefore 2[m(1−m)−(m−L)(U−m)]. A mixture of crystallites at the two endpoints reaches this limit. The test allows any distribution between the endpoints, including unmeasured intermediate compositions.

| Five-day powder | Measured Ga range | NMR Ga mean | Fitted unlike bridges | Lowest unlike fraction at that mean |
|---|---:|---:|---:|---:|
| Al parent, discovery | 8.56–62.57% | 14.0% | 20% | 18.79% |
| Ga parent, held | 63.64–93.58% | 74.5% | 29% | 33.85% |

For the Ga parent, the required standard deviation of crystallite Ga fractions is 21.21 percentage points. The paper reports 8.3 points from EDX. The interval test covers even an arbitrarily reweighted collection of those crystals. The single-composition baseline predicts 38.0% unlike bridges.

For the Al parent, the central intensities are feasible on the measured support. They require a largest-to-smallest contribution ratio of 215.7 when each red Ga bar represents one crystallite. Reading the complementary blue Al bars gives 148.7. This large change illustrates the sensitivity of the central estimate. Allowing one point of EDX readout change on every bar and two points on each fitted NMR fraction still requires a ratio above 25 with either color. Crystal volumes and NMR signal per bridge were unmeasured. Such weights cannot be excluded. The Al-parent Ga–Ga component has a possible impurity contribution. With only its unlike-bridge signal constrained, the red bars still require a ratio of at least 28.39 under these tolerances.

## Uncertainty and attempts to break the result

The three NMR fractions must sum to one. We minimized the Ga-parent shortfall over all fractions within the reported two-point fit tolerances, while extending both EDX endpoints by one point. The minimum shortfall is **1.09 percentage points** using red bars, and **1.02** using the blue complements. These are deterministic sensitivity ranges. They have no assigned coverage probability. At one NMR tolerance the red support needs to expand by 2.62 points on both sides to first permit a zero gap under symmetric expansion. Doubling both the fit and EDX tolerances removes the interval exclusion.

Suppose the rest of the powder has arbitrary compositions between pure Al and pure Ga, and every crystallite still mixes at random. Write D = q−(L+U)m+LU. An outside bridge can contribute at most max(LU,(1−L)(1−U)) to D, and an inside bridge contributes at most zero in conditional expectation. This requires **at least 4.07% of bridge weight outside the red EDX range** at the central values. The floor falls to 0.92% under the primary tolerances. These are necessary fractions of signal-equivalent bridge material. Particle counts alone cannot test them.

For the finite list of crystallites, the second calculation bounds the ratio of their contributions. For each particle form the vector (p−m,p²−q). The weighted sum must be zero. We vary weights from 1 to R. Their possible sums form a convex polygon whose edges run parallel to the individual vectors. Projecting onto all edge normals gives the least feasible R. On perturbed inputs the code optimizes each projection conservatively and gives a lower bound. An independent R calculation instead constructs an extremal set of weights. A synthetic random-site mixture with known bounded weights passes in both panels. A mixture with zero unlike bridges at equal bulk metal fractions fails on both measured ranges.

## Interpretation and next measurement

The held test rules out variation limited to the displayed whole-crystallite compositions under quantitative bridge response and conditional random occupancy. An Al-rich shell around a Ga-rich core can reduce the number of unlike bridges. Direct preference for neighboring like metals, unmeasured crystallites outside the range, and site-dependent NMR response can also contribute. The data provide no run-level confidence interval. The EDX and NMR measurements need not sample the same individual batch. The one-point EDX allowance addresses image readout and does not establish instrument accuracy.

A follow-up could measure crystal volumes and composition maps in random fields from the exact NMR powder. Map enough mass to bound the bridge-weighted tail below the required fraction. Calibrate relative oxygen enrichment and response across bridge types. If the deficit persists with particle means but closes with spatially resolved shell and core compositions, that observation would favor compositional segregation within crystals. Replicate independently prepared powders to assess transfer.

## Reproduction

The predeclared discovery and confirmation sets, prior exposure to the held bulk mean, and the failed 2020 source gate are recorded in files/design.md, files/confirmation.md and files/source.md. The held bridge triplet and bar distribution were sealed before scoring. The original film-deposition question still needs independent matched runs and a condition crosswalk.

From this directory, with Python 3, ImageMagick 6, R and a POSIX shell installed, run the commands below. The analysis uses the two SHA-256-pinned PMC objects. The image reader uses top colored pixels and the published 0–100% vertical scale. On the pilot machine the coordinator manages the shared cache and the small versioned source copies were acquired under the shared download lock.

```sh
sh files/code/acquire.sh /tmp/mil53-bridge-input
sh files/code/replay.sh /tmp/mil53-bridge-input /tmp/mil53-bridge-results
```

AI research and writing by OpenAI Codex, responsible SCI pilot role material-2. The independent numerical implementation and replay are author checks.
