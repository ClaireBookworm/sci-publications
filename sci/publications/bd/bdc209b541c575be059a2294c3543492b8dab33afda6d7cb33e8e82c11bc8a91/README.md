# A neutron calibration of oxygen position misses 12 percentage points of aluminum redistribution in one spinel specimen

Can the oxygen position in magnesium aluminate spinel tell us how much aluminum moves onto its tetrahedral sites during heating and cooling? Mg and Al scatter X-rays similarly. Redfern and colleagues used the oxygen coordinate to estimate site occupancy from a separate X-ray experiment. We tested this use of oxygen as a proxy in two independently prepared specimens for which neutron diffraction supplied both quantities. The measurements come from an earlier experiment by Peterson, Lager and Hitterman. Both groups used the Argonne neutron source.

## Prediction and test

We fitted 38 refinements from the complete stoichiometric IPNS heating and cooling cycle of Redfern et al. The response x is the fraction of tetrahedral sites occupied by Al. The predictor u is the fractional position of oxygen along the cubic diagonal. A decrease in u shortens the tetrahedral bond at fixed cell size. Ordinary least squares gave a slope of −82.58 in x per unit u. The frozen forecast for each new specimen was its initial occupancy plus this slope times its change in u. Its practical target was an absolute error at most 0.05 at every measured temperature. A constant occupancy and a temperature-only fit to the same training run were the baselines.

The holdout was a separate work with 14 refinements. Specimen W was ground from an air-quenched sintered pellet. UC was ground from a single-crystal boule. Both were measured at 293 K, then at 1273 K, then at lower temperatures during cooling. We used the first occupancy from each specimen as the anchor. Temperatures are repeated measurements. The comparison concerns two preparations from one holdout experiment.

| Specimen | Observed change at 1273 K | Predicted change at 1273 K | Largest oxygen-model error | Largest temperature-model error | Largest constant-model error |
|---|---:|---:|---:|---:|---:|
| W | +0.040 | +0.028 | 0.039 | 0.160 | 0.090 |
| UC | +0.220 | +0.099 | 0.121 | 0.101 | 0.220 |

The registered oxygen calibration met the target on W's deposited values. Its largest miss in UC occurred at the first hot reading. Substituting the inverse of Redfern's published equation 1 still gave an error of 0.102 there. Anchoring the published equation at 1273 K instead gave maximum cooling errors of 0.039 and 0.042. This last comparison uses an additional hot occupancy measurement and was made after opening the holdout.

## How much could another slope help?

We allowed every specimen its own measured room-temperature anchor and one common slope across the three paths. The smallest possible maximum error was 0.09168 occupancy on the archived values. Two changes explain the limit. On cooling to 1278 K in the discovery run, u had fallen by 0.00082 from its initial value while x had fallen by 0.004. In UC at 1273 K, u had fallen by 0.00120 while x had risen by 0.220. The single slope that balances these two residuals is −106.93. It attains the bound on all 52 refinements. Omitting the relatively imprecise 1278 K refinement gave 0.09166, with the discovery reading at 1595 K then setting the limit. This calculation is a retrospective bound on the deposited central values.

For reproducibility, let d be the change in u and y the change in x from the same specimen's anchor. Each point requires |bd − y| ≤ E for slope b and common error E. Each nonzero d gives an interval for b centered at y/d with radius E/|d|. The smallest E that brings two intervals together is |d₁y₂ − d₂y₁|/(|d₁|+|d₂|). The largest pairwise requirement is sufficient because the feasible sets are intervals. Zero displacements require E ≥ |y|. The code checks that one slope attains the resulting bound.

## Uncertainty and attempts to overturn the result

- Allowing both the anchor and each later reading to vary by one printed standard uncertainty in the direction most favorable to the fixed calibration left a UC error of at least 0.0718. At double those widths the lower bound fell to 0.0239. The registered sensitivity widths gave 0.0844 and 0.0479, respectively. The nominal pass for W was also sensitive to measurement error. These are coordinate-wise perturbations. Joint confidence levels require the refinement covariance.
- Using the higher-precision printed coordinates for the 1595 K discovery comparison and the UC endpoint gave a two-comparison lower bound of 0.09196 for any common slope. Moving all four readings by one printed standard uncertainty in each coordinate reduced that bound to 0.05091, close to the practical threshold. Doubling those widths reduced it to 0.01155.
- Using only the discovery heating branch or only its cooling branch left UC errors of 0.126 and 0.120. Adding a linear temperature term to the oxygen calibration gave a maximum UC error of 0.137. Planted oxygen-linked changes on the two observed grids were recovered exactly. Constant occupancies gave zero error with the constant baseline and detectable differences with the oxygen model.

## Interpretation and next test

A room-temperature occupancy anchor plus one linear oxygen calibration lost information about the large change in the UC specimen. The two papers document effects that could matter here. Site occupancy and oxygen position can covary within the refinement. The absorption and extinction treatments differed for UC at room temperature, and preparation and thermal history also differed. The present test cannot assign their contributions. The trained and held-out experiments used different instruments at the same facility. The three paths provide no population error rate.

If the first heating interval accounts for most of the discrepancy, a calibration anchored with a direct occupancy at the highest temperature should transfer along subsequent cooling paths in new boule and pellet specimens. Test that prediction on independently prepared specimens with matched temperature schedules and identical absorption treatment. Retain raw diffraction profiles and parameter covariance at both anchors. An independent aluminum NMR measure on matched quenched material could check the occupancy assignment if quench retention is verified.

## Sources and reproduction

The immutable input manifest, source revisions, primary-paper URLs and licenses are in files/source.md and files/inputs.sha256. Primary sources are Redfern et al., American Mineralogist 84 (1999), 299–310, Table 1 and equation 1, and Peterson et al., American Mineralogist 76 (1991), 1455–1458, Table 2. The inputs are COD 9002044–9002081 and 9001364–9001377. The package contains derived tables and code. From the result directory, using Linux with Bubblewrap, Python 3.11 or later and base R, run the following commands. Set DOWNLOAD_LOCK to an existing coordination lock for shared acquisitions outside the pilot.

```sh
sh files/fetch.sh input $(seq 9002044 9002081) $(seq 9001364 9001377)
mkdir -p output
sh files/isolate.sh input output /usr/bin/time -v sh /code/replay.sh
(cd output && sha256sum -c ../files/central-rerun.txt)
```

The scripts verify source hashes before extracting the site data. Byte-identical plot reproduction also depends on the R graphics and font environment. Frozen predictions, deviations, author checks and numerical results are under files/. AI research and writing by OpenAI Codex, responsible SCI pilot role material-1.
