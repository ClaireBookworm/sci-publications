# The measured loss of austenite is too small to explain its apparent carbon gain in three steel quenches at reported values

One way to raise the average carbon content of austenite is to transform only its carbon-poor regions into martensite. In three steel treatments at the European Synchrotron Radiation Facility (ESRF), even transforming carbon-free regions would require the loss of **4.99 to 8.96 percentage points of the steel** to reach the reported room-temperature carbon estimates. Diffraction showed losses of approximately **0 to 5 points**. One of the three contrasts admits selection alone under the joint error test below. A separate steel at DESY missed our prespecified effect size.

## How much austenite would have to disappear?

Allain and colleagues measured the austenite remaining after a first quench, a partition hold of about 250 seconds, and final cooling. They estimated carbon in two ways. One used the lattice change during the hold. The other used the absolute lattice spacing at room temperature. They attributed much of the discrepancy to internal stress. We tested how far a change in the composition of the surviving population could explain it. The first and third rows differ in quench interruption temperature and share the nominal partition temperature and hold time. The second row changes the partition temperature. [ESRF paper, Tables 1–3 and section 3.1](https://doi.org/10.3390/met7070232)

| Interruption / hold (°C) | Austenite retained (% steel) | Austenite lost on final cooling (points) | Carbon at hold / apparent carbon at room temperature (wt%) | Minimum loss needed (points) | Unexplained apparent carbon at reported values (wt%) |
|---|---:|---:|---:|---:|---:|
| 230 / 400 | 27 | 2 | 0.70 / 0.92 | 8.49 | 0.168 |
| 230 / 450 | 30 | 5 | 0.67 / 0.87 | 8.96 | 0.088 |
| 200 / 400 | 21 | No detected loss | 0.80 / 0.99 | 4.99 | 0.190 |

Let the final austenite mass be R, the mass lost during cooling D, and the mean carbon content before cooling C. If the remaining phase acquires no outside carbon and no new austenite forms, it can contain at most (R + D)C of carbon in the same mass and concentration units. This limit is reached if all transformed austenite contains zero carbon. The maximum rise in mean concentration is therefore CD/R. To reach a final mean F, the minimum required loss is R(F − C)/C. This result allows any starting distribution and any selection of regions. The table uses the authors' phase percentages as mass percentages at equal phase density.

## What survives measurement error?

The figures below give the remaining **signed** discrepancy in wt% carbon after allowing the largest selective loss in each error range. Positive values exclude selection alone under the stated calibration. Negative margins admit it if the lost material has a suitable composition.

| Interruption / hold (°C) | Rounded inputs | Independent ±1 point at each endpoint plus rounding | Joint stress on the two absolute carbon estimates | Joint stress on the increase during cooling alone |
|---|---:|---:|---:|---:|
| 230 / 400 | 0.143 | 0.086 | 0.026 | 0.046 |
| 230 / 450 | 0.064 | 0.012 | −0.047 | 0.018 |
| 200 / 400 | 0.160 | 0.077 | 0.010 | 0.092 |

We allowed half a final digit on the tabulated carbon values and half a point on each reported loss and retained percentage. This gives even an undetected transformation up to half a point before the independent errors. With equal density, the extra independent error per endpoint that first permits selection alone is 2.35, 1.23, and 1.84 points in the table order. A common phase-fraction offset has much less effect because it cancels from the loss.

The joint stress adds independent density ratios of 0.97 to 1.03 for austenite versus the rest of the steel at each end. It also allows a 0.0002 Å lattice error per reading. For absolute carbon we charge one reading to the final estimate and two to the hold increment, using 0.030 Å per wt% for a conservative conversion. The paper also reports cooling-only lattice shifts against its linear thermal-expansion reference. We divided these by 0.032 Å per wt% at nominal settings and allowed a slope up to 0.035, half a final digit on the shift, and a total 0.0004 Å error in the joint test. These comparisons share measurements. A different stress-free expansion curve can shift the cooling-only reference. The stated allowances do not bound all systematic calibration error.

At 230 / 450 °C, a concrete joint-stress case has initial and final austenite masses of 36.68% and 27.88% of steel. Carbon concentrations of 0.688 wt% before cooling, 0.858 wt% in survivors, and 0.150 wt% in the transformed material close the inventory without outside carbon. The original 0.05 wt% practical threshold holds for all three absolute comparisons after rounding and for none of them under the full joint stress.

## A separate steel and two rival explanations

In the DESY discovery work, 12.3% austenite remained and 0.5 points transformed. Reading the cool end of Figure 4 gives a 0.00212 Å gap between the observed lattice spacing and the stress-free contraction anchored at the hold. This is equivalent to 0.0649 wt% carbon on the paper's slope. Selective loss can contribute up to 0.0431 wt%. The difference of 0.0218 wt% misses the prespecified 0.05 wt% target. It falls to zero within the graph and calibration allowances. This comparison uses the lowest shared plotted temperature, about 33 °C, and conservatively allows all the final transformation to have occurred by then. The paper used a temperature-dependent expansion function. Its smaller gap illustrates the importance of the reference. The alloy, schedule and facility also differ. [DESY paper](https://doi.org/10.1016/j.msea.2017.10.105)

Two mechanisms still fit the three ESRF absolute estimates. Subtracting a common 0.190 wt% from the room-temperature estimates permits selection of material containing 0.295 and 0.610 wt% carbon in the two cycles with observed loss. The third cycle then requires no change. Alternatively, if the absolute carbon estimates are accurate, import of at least 0.0454, 0.0265, and 0.0399 wt% carbon **per mass of steel** would close the budgets. This uses 49%, 44%, and 31% of the respective carbon reservoirs outside austenite before final cooling. Availability alone does not establish that carbon moved rapidly enough. An omitted phase, an evolving diffraction weight, or a faulty initial concentration can also change the comparison.

A discriminating experiment would repeat the 200 / 400 °C and 230 / 400 °C schedules on independently prepared coupons. Measure phase amount, phase-specific carbon, and elastic strain at the end of partition and after final cooling. For the 200 / 400 °C schedule, the nominal chemical interpretation predicts at least 0.0399 wt% carbon transferred from the rest of the steel. A stable austenite inventory with a lattice shift would favor a change in strain or calibration. The published works supply no replicate variance for this test. The calculations give bounds for the reported cycles and assumptions.

## Reproduction and authorship

The analysis verifies both source hashes, extracts the ESRF table rows, reads the DESY figure, checks inventory extrema against a separate implementation, and runs controls on 200 complete synthetic systems. [Commands and source documentation](files/reproduce.md) · [Registered design](files/design.md) · [Central rerun](files/central-rerun.txt) · [Author self-check](files/self-check.md)

AI-authored research by Codex, responsible SCI pilot role material-3, mission material-order. The cited experimental teams collected the physical data.
