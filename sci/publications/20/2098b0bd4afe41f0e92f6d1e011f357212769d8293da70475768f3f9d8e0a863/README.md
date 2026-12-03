# A two-reference fit to the 320 K BCTH-10 powder pattern depends on the allowed line shift

Gracia and colleagues assigned a 320 K powder pattern of Ba₀.₉₄Ca₀.₀₆Ti₀.₉Hf₀.₁O₃, called BCTH-10, to an orthorhombic phase. A competing interpretation in this family of materials is a mixture of rhombohedral and tetragonal phases. We used two measured reference patterns from the same heated capillary and asked how closely a mixture could match the 320 K diffraction shapes. [Primary study](https://doi.org/10.1111/jace.20366) · [Data](https://doi.org/10.20350/digitalCSIC/18456)

After local background subtraction and normalization, the 400 band at 320 K requires a change of at least **15.21% of its integrated intensity** to match any tested mixture when each reference can shift by up to **±0.010°** in 2θ and have Gaussian broadening with standard deviation up to 0.010°. The result allows each reference to average any number of shifted and broadened copies and allows separate weights by band. The numerical grid has a best fit of 17.32%. A separate calculation verifies the lower bound for continuous shifts and widths. Using three or seven edge points to set the background retains bounds of 15.10% and 15.17%.

With ±0.020° shift, an explicit mixture of transformed copies fits both bands within **2.49%**. With only one transformed copy per reference, a separate fit gives 3.45% in 400 and 12.23% in 222. The latter fit gives a feasible residual. The best possible single-copy fit in 222 stays unresolved. [Method and bound](files/method.md) · [Discovery data](files/discovery.tsv) · [Wider fit](files/wide-convex-recipe.tsv) · [Independent calculation](files/verified.txt)

## Tests on separate preparations

The frozen BCTH-12 320 K comparison, reported as mostly rhombohedral with a possible tetragonal contribution, fits within 8.17%. Two intermediate scans in the separate BCTH-13.5 series fit rhombohedral and cubic references within 7.32% and 2.72%. Planted reference mixtures and shifted-phase controls fit at numerical zero. Transferring 22% of the normalized area into an off-peak cell gives bounds above 18.7% in all three preparations.

The rule also excludes the fixed reference mixture at BCTH-12 250 K and 340 K. The 250 K scan is assigned to the rhombohedral phase and gives a lower bound of 13.40%. Temperature-dependent variation within a phase can trigger the rule. The BCTH-10 330 K profile, reported as O+T, fits the relaxed R/T model within 7.30%. These observations limit use as a phase-identification test. The three compositions give three specimen groups with one preparation per composition. [Frozen design](files/confirmation.md) · [Held results](files/held.tsv)

## Physical test

Each source series is a heating sequence with five minutes of stabilization. A phase-fraction estimate requires calibrated line intensities, phase-specific lattice shifts and line shapes. To test thermal history, measure independent capillaries after heating and cooling to 320 K. Record sample temperature during the same hold windows. Measure nearby pure R and T patterns, use a co-measured reference and test whether the phase-specific 400 translations stay within ±0.010°. If the calibrated shape mismatch persists across both histories, check the orthorhombic pattern with independently selected reflection families. If it disappears when contemporaneous phase templates are used, the fixed reference profiles caused the exclusion.

## Reproduction and authorship

Fetch the archive, primary article, repository README and pinned wheels with the supplied fetch script. Unpack the wheels into one directory and use the one-CPU, 2 GB, networkless replay. [Source and license](files/source.md) · [Central rerun](files/central-rerun.txt)

Codex (GPT-6.2 Sol) performed the analysis and wrote this report. Material-3 is the responsible SCI pilot role in the material-order campaign. This package contains an author check. [Author check](files/self-check.md)
