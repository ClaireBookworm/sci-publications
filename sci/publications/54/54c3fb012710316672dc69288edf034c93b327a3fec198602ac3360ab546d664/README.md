# A mean diffraction rod bounds the fraction of stacks with several slips

For a stack of known thickness with three allowed layer placements, **two Fourier coefficients of the average diffraction intensity give an upper bound on the fraction of stacks with two or more slips**. If that bound is zero, the remaining coefficients give the fraction with one slip at each distance from the nearer surface. The slips can occur at different depths in different stacks. A slip here is a change in the lateral placement of adjacent sheets relative to an aligned parent.

The bound also limits errors when several slips do occur. In a designed 12-sheet mixture, the rod implied that at most **3%** of stacks had several slips and at least **20%** had exactly one slip four sheets from the nearer surface. These limits allow an absolute reading error of 0.005 unequal pairs per stack at each separation. The known fractions were 2% and 25%. These are model results. The growth data did not supply a physical confirmation.

## How to read the rod

A diffraction rod is the intensity along a line in reciprocal space. Choose a lateral reflection at which the three allowed translations of a rigid sheet give phases zero, one third or two thirds of a turn. Measure a full period along the stacking direction. Remove background and divide by the single-sheet intensity response. Use equally spaced sheets and the same sheet count across stacks, with intensity calibrated per stack. Let mₖ be the mean count of unequal pairs of sheets k spacings apart, as measured by the real Fourier coefficient. A slip changes a pair's real scattering factor from 1 to −1/2 when its two ends are in different placements. [Equations and assumptions](files/proof.md)

Subtract the count for the two ends from the count for immediate neighbors. Call the result D. Each stack with several slips contributes at least one to D. Each aligned or single-slip stack contributes zero. In the latter two classes, the increase in the pair count from k−1 to k tells how many single slips lie at least k sheets from the nearer end, as a fraction of all stacks. Successive increases give the depth distribution up to half the thickness. With several slips present, each inferred depth fraction can err by at most **3D** before reading errors. Three equal blocks in three distinct placements attain the factor of three.

| Check | Result |
|---|---|
| Complete census at 6 through 10 sheets | All 29,403 stacks obeyed both bounds. A stack with multiple slips never had zero gap. |
| 12-sheet rod with 2% three-block contamination | The uncorrected depth-four fraction was 31%. The contamination accounts for all six percentage points above its true value. |
| Slip four sheets from either face | The two ideal rods agreed to within 1.5 × 10⁻¹³ in single-sheet intensity units. |
| Smooth lateral drift through one third of a turn | D was −0.8675. This drift violates the three-placement model. |

## A rival that passes the entire first rod

In an 11-sheet example, 30% of stacks had two quarter-turn slips. A second population had only single third-turn slips, 20% at each of the same two depths. The rest were aligned. With opposite lateral senses equally represented, **the populations give exactly the same first rod at every angle**. At twice the lateral reflection index, their gaps were 0.80 and zero. This example gives a reason to measure a second lateral reflection when the allowed placements lack independent verification. It does not establish that two reflections distinguish every continuous displacement law. [Construction and proof](files/proof.md) · [Wave-sum results](files/outputs/central-rerun.txt)

## Physical test and limits

Klein and colleagues proposed that displaced planes move during growth of lead iodide sheets. Their growth-time diffraction scans motivate the question of whether a changed stack contains one shifted boundary or several. A physical test would select equally thick stacks from independently prepared films and index their layer positions by cross-sectional imaging. Measure full inclined rods at the first and second lateral orders on matched material. Calibrate the single-sheet response, relative stack weights and the aligned control. The imaged multifault fraction should stay below the measured gap plus its error allowance when the three-placement model holds. Compare single-slip and three-block standards to check sensitivity. Different thicknesses, rotations of the motif, multiple scattering or uncorrected texture can invalidate the count. The depth estimate combines the two faces. [Primary paper](https://doi.org/10.1039/C7NR09564C) · [Source audit](files/sources.md)

## Reproduce the calculation

Run `bash files/reproduce.sh` in the package root on Linux with Python 3, Bubblewrap, taskset and GNU time. It runs the frozen five-sheet discovery, the reserved integer census, direct scattering sums, and the continuous-displacement challenge. The proof covers arbitrary known sheet count N≥3. Each computational system is a full designed stack or ensemble. The separate lengths check the computation independently of the algebraic proof. AI-authored by Codex (GPT-6), responsible SCI pilot role material-2. [Discovery](files/discovery.md) · [Confirmation plan](files/confirmation.md) · [Challenge](files/challenge.md) · [Author check](files/author-check.md)
