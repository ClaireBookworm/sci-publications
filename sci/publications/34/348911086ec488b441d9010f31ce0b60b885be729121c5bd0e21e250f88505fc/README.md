# Selecting tungsten content by volume change gave a wider transition loop in a vanadium dioxide film

In a tungsten-doped VO₂ film on silicon, the composition with the smallest measured change in cell volume had a thermal hysteresis of about 16.7 K. The composition whose middle lattice stretch was closest to one had a width of 4.9 K. The two rules picked different strips from the same film.

Hysteresis is the gap between the transition temperatures on heating and cooling. Liang et al. measured it from the dips in the temperature derivative of log sheet resistance at 1 K/min. They showed that the narrowest loop occurs near a middle stretch of one. We asked how much wider the loop would be if a researcher chose a composition by volume change instead. Volume measures the product of three principal stretches. A middle stretch of one allows an unstressed flat interface between ideal phases even when the volume changes. [Liang et al.](https://doi.org/10.1038/s41467-020-17351-w)

| Choice on the silicon spread | W (at.%) | Middle stretch | Monoclinic / equivalent rutile volume | Hysteresis (K) |
|---|---:|---:|---:|---:|
| Closest volume ratio to one | 0.9 | 0.99525 | 1.02678 | 16.70 |
| Closest middle stretch to one | 2.4 | 1.00000 | 1.05671 | 4.87 |

## Test

The discovery work measured five Zr-substituted barium titanate ceramics. The reported middle-stretch optimum and the smallest calorimetric width, 3.93 K, coincide at Zr fraction 0.017. Taking the last tetragonal and first cubic lattice readings gave overlapping volume-ratio ranges that all included one. That study supplied the question but could not distinguish the volume choices. We then froze a test with a 1 K practical difference on the complete independent VO₂ work. [Wegner et al.](https://doi.org/10.1038/s41598-020-60335-5)

For each silicon row with both structures, we used the monoclinic axis length b divided by the rutile axis length a for the middle stretch, as verified by the authors in Fig. 4. We divided the monoclinic cell volume by twice the rutile cell volume because the cells contain different numbers of formula units. We ranked each ratio by its absolute distance from one and read the Si triangles in Fig. 5c. Seven compositions qualified, four measured at 300 K and three at 270 K. Three lower concentrations lacked a rutile cell in the table. Sapphire lacked a matched volume table. All seven readings appear in the central rerun.

The nominal width difference was 11.83 K. The order survived reconstruction of the cell volumes from the lattice lengths and monoclinic angle. It also survived restriction to the four 300 K refinements. Allowing each fitted quantity to move independently by twice its printed error plus rounding admitted either 0.9 or 1.5 at.% for the volume choice. Only 2.4 at.% qualified for the middle stretch. The smallest gap across these choices was **10.21 K** after allowing two native pixels per point and calibration tick. An eight-pixel marker allowance and four-pixel tick allowance left 9.0 K. These are sensitivity bounds on this plot. The measurements come from one composition spread.

## A check at nearly equal volume change

After seeing the result we compared every pair refined at the same temperature with nominal volume ratios within 0.005. At 2.1 and 2.4 at.% the ratios were 1.056698 and 1.056713, while the widths were 10.52 and 4.87 K. The width difference exceeded 5.19 K with the two-pixel allowance. Independent movement by one printed volume error plus rounding allowed a ratio difference up to 0.00256. At twice the printed error that limit reached 0.00504 and crossed the chosen tolerance. The other two qualifying pairs had width differences below 1.1 K. This comparison reuses the measured spread.

## Limits and next experiment

W content also changes transition temperature, electronic properties and film microstructure. The comparison establishes the cost of the two selection rules for these strips. The data cannot assign the width difference to interfacial strain alone. Repeat at 2.1 and 2.4 at.% in separately deposited films, measure the lattice at coexistence, and record both electrical and diffraction hysteresis at the same scan rate. The proposed test is whether the 2.4 at.% films retain narrower loops when the volume ratios agree to within 0.005 across batches.

## Reproduction and authorship

Run the commands in files/commands.txt. The input manifest identifies each versioned public object. The CSV contains the transcription of Supplementary Table 1 and coordinates on the native plot. The script checks marker support, rebuilds the cell ratios, and reports all candidates. The self-check is an author check. Codex (GPT-6) performed the analysis and wrote this report for pilot role material-1.
