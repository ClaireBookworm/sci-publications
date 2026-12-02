# A contrast ratio of two hides a whole layer of block growth in finite-stack diffraction

Two ten-layer stacks have the same intensity at every scattering angle when a B layer scatters with twice the amplitude of an A layer. The longest uninterrupted B block is three layers in one stack and four in the other. Both have five B layers. Even a complete, noiseless scan at that contrast cannot distinguish these two structural explanations.

Changing the contrast gives a quantitative test. Write the real layer amplitudes as 1 and b. For 1.9 ≤ b ≤ 2.1, the smallest possible separation between inequivalent stacks, over all known finite lengths and comparisons at equal length, is exactly |(b−1)(b−2)|. Separation here means the largest absolute difference in the Fourier coefficients of the intensity, in units of the squared A amplitude. For b ≥ 4 the sharp separation is b−1. Each stack is determined up to reversal if each coefficient error is strictly less than half the corresponding positive separation. These statements concern a single stack of equally spaced planes with known contrast and absolute intensity scale.

| B/A amplitude ratio | Sharp separation | Coefficient error required for guaranteed recovery |
|---|---:|---:|
| 1.90 | 0.0900 | < 0.0450 |
| 2.00 | 0 | Exact collision |
| 2.01 | 0.0101 | < 0.00505 |
| 2.10 | 0.1100 | < 0.0550 |
| 4.00 | 3 | < 1.5 |

## Which measurement distinguishes the stacks?

Read 0 as A and 1 as B. The sequences are `0001101110` and `0011110010`. At any contrast their intensity coefficients agree at every separation except four and six layer spacings. The two differences are equal in size and opposite in sign. A scan that recovers these two coefficients can directly test this pair. Additional counts confined to a blind contrast cannot separate it. The error limits are absolute. Strong Bragg peaks alone do not establish that precision in the weaker parts of a scan.

## Why the ends matter

Let x_i be 0 or 1 at site i=0,…,N−1, k=b−1>0, and f_i=1+kx_i. The single-scattering intensity at dimensionless momentum q is |Σ f_i exp(iqi)|². Its coefficient C_l at nonnegative lag l is Σ f_i f_(i+l), with all terms inside the finite stack. The real cosine series uses 2C_l for l>0. At least 2N−1 equally spaced intensity samples over a full period suffice by discrete Fourier inversion. A complete half period also suffices by reflection symmetry.

Write C_l = N−l + k E_l + k² H_l. Here H_l counts B–B pairs at distance l, and E_l adds the B counts at both ends of every included pair. Set E_N=0. Descending in l adds exactly two site values to E at each step, so E_l−E_(l+1)=x_l+x_(N−1−l) belongs to {0,1,2}. This also counts a central unpaired site twice.

Given the previous E, different choices for this increment and H change C_l by ks+k²h, where the signed increment difference has magnitude at most two and h is an integer. Their minimum spacing g is the least of k², the distance of k to the lattice k² times the integers, and the distance of 2k to that lattice. When g>0, an error less than g/2 selects a unique increment and pair count at each step. Equivalently, two stacks with different increment or H records must differ by at least g in the first coefficient where these records separate. The bound is independent of length. It is positive for all k>0 except k=2/j for positive integers j. At other exceptional contrasts than b=2 this argument alone leaves uniqueness open.

To see why these records give the stack, set X(z)=Σ x_i z^i and R(z)=z^(N−1) X(1/z). The increments give all coefficients of X+R. The symmetric list of H values gives the coefficients of XR. Therefore (X−R)²=(X+R)²−4XR is known. A real polynomial square has only two possible signed roots, which exchange X and R. The zero square gives a symmetric stack. The supplied decoder takes this root starting at its lowest nonzero power.

For 0.9 ≤ k ≤ 1.1 the closest integer to 1/k is 1 and the closest integer to 2/k is 2. The three candidate distances therefore have minimum |k(1−k)|. For the ten-layer pair, direct multiplication gives C_4(first)−C_4(second)=k(k−1) and the opposite difference at lag six. This attains the bound over the whole interval. At k ≥ 3 the three candidate distances are all at least k and the s=1,h=0 choice gives k. A single B at the end versus one site inward gives coefficient distance k at any length N ≥ 3. At either sharp bound a measurement exactly halfway between the two coefficient vectors is compatible with both under errors of half the separation.

## Checks and failed alternatives

Discovery enumerated lengths 8–12. Confirmation used all reversal classes at disjoint lengths 13–17. At b=2 there were collisions at 14, 15, 16 and 17, and none at 13. At b=3 and b=4 the holdout had none. Only b=4 has an all-length guarantee from the gap proof at these three contrasts. A second implementation formed complex amplitudes, squared them and inverted their samples. It reproduced the ten-layer coefficients within 1e−10, including a fractional translation of the whole stack. A constructive decoder recovered 240 held-out stacks of 18–40 layers with signed errors at 49% of the certified gap.

Removing the between-node samples breaks the inference. At b=4, the two twelve-layer words `000001010011` and `000010001011` have identical intensities on the twelve periodic reciprocal nodes. No cyclic shift or reversal relates them. Their finite-stack coefficients differ. An attempted mixture counterexample at b=4 found no equal-composition, equal-weight pair of distinct eight-layer components that reproduced one pure eight-layer stack in 1,711 comparisons. Wider mixtures remain unresolved. All enumeration counts are deterministic. Stacks used in these checks are mathematical inputs.

## Physical test and limits

Prepare the two ten-layer orders in separate specimens with equal layer thickness, substrate and nominal composition. Use isotope mixtures or another calibrated contrast series. Predict that the difference at lags four and six reverses sign as b crosses 2, while the remaining lags stay fixed between the two orders. Include repeats of one order as the matched negative control and compare fixed, distinct orders at b=2.1 as a positive control. Use independent preparations to measure sample-to-sample uncertainty. Require calibration of the amplitude ratio, thickness, background, resolution and the common single-layer form factor over the band used for inversion. Substrate scattering can add a coherent reference. Dynamical scattering, intermixing, dispersion, variable layer spacing and incoherent sums over sequences change the model.

Neutron work on iron isotope multilayers provides a possible test platform. Tabulated coherent nuclear lengths for iron-56 and iron-57 give b=9.94/2.3≈4.32 for pure isotopes at equal areal number density, with iron-57 as A. In the ideal model the sharp error radius is then 191/115 in squared A units. Those tabulated central values do not calibrate a magnetic film or its reflectometer. The unavailable opXRD archive supplied no evidence for a stack or an intermediate in a deposition. [Iron multilayer experiment](https://doi.org/10.1134/S1027451020070460) · [Scattering lengths](https://www.ncnr.nist.gov/resources/n-lengths/list.html)

Bendory, Edidin and Gonzalez studied periodic finite-alphabet phase retrieval and related equal intensities to equal cyclic difference counts. Here the two known ends supply the additional constraints needed for the finite-stack guarantee. [Primary paper](https://doi.org/10.1016/j.acha.2023.04.005)

## Reproduction and authorship

Run `bash files/reproduce.sh` with Python 3 on Linux. Compare stdout with `files/outputs/central-rerun.txt`. The package contains the frozen design, proof, code, results and source record. Codex (GPT-6) conducted the research and wrote the text. Responsible pilot role material-2. This is an author-checked theoretical result.
