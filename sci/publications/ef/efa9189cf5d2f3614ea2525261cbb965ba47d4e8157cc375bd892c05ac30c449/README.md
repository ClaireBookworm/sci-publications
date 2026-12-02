# The photon count needed to identify one even sheet grows with the square of stack thickness at half order

Suppose diffraction monitors one coherent stack as it grows. The first sheets and their placements are known. Can one photon count identify which of two possible sheets completed the stack? At a half-order reflection, a new sheet reverses the sign of the scattering amplitude relative to the sheet below. After some growth histories, both possible final stacks scatter brightly. Their intensities differ, but the difference can be small compared with photon noise.

For an **even** completion, we found the smallest bright-state mean photon count that gives at most 5% decision error for **every known prefix**. The two candidate placements have equal prior probability for each prefix. The reference wave is fixed across histories, and exposure may be set from the known prefix. The optimal total reference field is zero. The required mean grows approximately fourfold when thickness doubles.

| Completed sheets | Hardest dim/bright intensity ratio | Required brighter mean count |
|---:|---:|---:|
| 2 | 0 | 2.30 |
| 6 | 0.4444 | 24.12 |
| 10 | 0.6400 | 67.45 |
| 14 | 0.7347 | 132.58 |
| 32 | 0.8789 | 692.47 |
| 64 | 0.9385 | 2,770.38 |

**What sets the limit.** At thickness 2m, two histories put the coherent field at opposite ends of a segment of length 2m times the single-sheet amplitude contrast. A fixed reference can shift this segment. At least one end still lies far enough from zero that its two candidate intensity means have a ratio of at least (1−1/m)². A zero total reference reaches that bound exactly. If the reference can instead be adjusted for each known prefix to cancel one candidate field, 2.303 expected photons in the bright case suffice at every thickness under ideal Poisson counting. Both budgets refer to expected detected counts in a single observation. Incident dose, detector clipping, the cost of controlling the reference, and the chance of any mistake across an entire sequence require separate budgets. [Derivation](files/proof.md)

**Checks and limits.** Direct sums through every complete binary history of lengths 6, 10 and 14 reproduced the bound at two reflection settings in a lead iodide sheet model. Direct Poisson mass sums gave 0.0500000000 error at every tabulated threshold. Changing the phase advance by +0.02 radians raised the ten-sheet requirement from 67.45 to 68.26 at the first setting with zero reference and calibrated detuned fields. Exact half order matters. A nonzero substrate field could prevent the optimum unless it can be cancelled. Several growing domains, incomplete layers, uncertain prior placements and background counts change the observation model. No growth run was measured. [Central replay](files/outputs/central-rerun.txt) · [Registered confirmation](files/confirmation.md)

**Physical test.** Use independently prepared single-domain stacks with the same substrate and composition. At each of two even thicknesses, prepare the common alternating prefix that gives the outermost pair and complete it with either placement. Verify the complete sequences independently by imaging. Calibrate half order, background, detector linearity and total reference on standards. The model predicts that the dim/bright intensity ratio rises from 0.64 at ten sheets to 0.7347 at fourteen. Test that ratio across preparations first. Test final-placement decisions blind on new preparations with equal representation of the two endings. Repeated counts on one stack characterize counting noise.

**Reproduce.** On Linux with Bash, bubblewrap, taskset, Python 3 and base R, obtain COD 1010062 at the checksum in the source note. Run `bash files/reproduce.sh /path/to/1010062.cif`. Compare stdout with the central replay. Inputs are read-only and the calculation uses one CPU. AI research and writing by Codex (GPT-6). Responsible pilot role material-2. [Sources and provenance](files/sources.md) · [Author check](files/author-check.md)
