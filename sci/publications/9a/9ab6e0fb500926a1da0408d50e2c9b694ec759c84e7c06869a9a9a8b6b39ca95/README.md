# Surviving austenite needed outside carbon during one 450 °C steel treatment

In one steel treatment, even perfect retention of all the carbon initially in austenite cannot account for the rise in its mean carbon concentration. Allain et al. interrupted a quench at about 237 °C (230 °C setting) and then held the steel near 450 °C for about 250 s. Their diffraction estimates imply that austenite fell from about 42% to 35% of the steel. We find that at least **0.0089 wt% carbon per mass of steel** had to enter the surviving austenite from outside its initial inventory, under the least favorable phase fractions, density ratios and lattice calibration tested below. The nominal result from the directly reported lattice change is 0.0801 wt%. These are amounts of carbon in the whole sample. The calculation allows the starting austenite to have any mean carbon content consistent with the steel composition. [Allain et al., sections 3–4 and Tables 1–2](https://doi.org/10.3390/met7070232)

## A limit that allows initial segregation

Let A and B be the mass fractions of austenite at the start and end, with 0 < B ≤ A. Let C be the bulk carbon in wt%, x the unknown starting mean in austenite, and d the measured increase in that mean, also in wt%. Suppose the steel is closed to carbon. The final austenite contains B(x+d) carbon per mass of steel. At most Ax can come from the initial austenite. This gives even the austenite that transformed into bainite permission to give *all* its carbon to the survivors. It also allows preferential transformation of carbon-poor regions.

The **largest increase possible without outside carbon** is

$$d_0=C(1/B-1/A).$$

To reach this limit, put the whole steel's carbon in the starting austenite and retain all of it in the final austenite. For a measured increase above the limit, putting all the carbon there *initially* is impossible. The final inventory would exceed the entire supply. The largest allowed starting mean is then C/B − d. Substituting this into B(x+d) − Ax gives the sharp lower bound

$$J_{\min}=\max\{0, A(d-d_0)\}.$$

For a feasible positive increase above the limit, equality puts all final carbon in austenite, transfers all initial austenite carbon to the survivors, and takes the rest from outside. Below the limit one can choose a starting mean that supplies the survivors without import. For A = B the formula gives Bd directly. The bound assumes that the measured lattice change represents a change in the mass-weighted mean carbon concentration. It also requires d ≤ C/B. Larger gains violate the whole-steel budget for any nonnegative starting mean. Holding an *absolute* final composition fixed while changing the initial composition would answer a different question.

## Three heat treatments from one diffraction experiment

The authors identified austenite and a combined body-centered phase. They interpreted the body-centered material present after the first quench as primary martensite. They had already concluded that bainite formation alone could not explain the enrichment in their reference cycle. Other authors have compared bainite rejection against enrichment using nominal initial carbon. The contribution here is the least required transfer when that initial composition is unknown, and the test of its sensitivity to the carbon calibration. [Allain et al.](https://doi.org/10.3390/met7070232) · [Tsuchiyama et al., section 4.1](https://doi.org/10.2355/isijinternational.ISIJINT-2020-543)

| Quench setting / hold (°C) | A → B | Maximum gain without import, wt% in austenite | Gain from Table 2 | Nominal minimum import from Table 2, wt% of steel | Minimum under joint errors, Table 2 / direct lattice shift |
|---|---|---:|---:|---:|---:|
| 230 / 400 | .35 → .29 | .174 | .40 | .0790 | .0048 / 0 |
| 230 / 450 | .42 → .35 | .140 | .37 | .0964 | .0313 / .0089 |
| 200 / 400 | .23 → .21 | .122 | .50 | .0869 | .0008 / 0 |

We used the measured bulk value of 0.295 wt% and subtracted the authors' rounded starting reference of 0.30 wt% from their Table 2 carbon estimates. Adding the final-quench transformation back to the room-temperature phase fraction gives B at the end of the hold. The initial quench fraction gives A or a conservative upper bound for A if some austenite was lost during reheating. The direct shifts measure the hold itself. This use of an upper bound requires that reheating did not create additional austenite above the starting amount.

For the joint test we varied each endpoint fraction by two percentage points, each austenite-to-rest density ratio from 0.97 to 1.03, bulk carbon by 0.02 wt%, and the Table 2 increment by 0.03 wt%. In a separate calibration of the same acquisitions we used Table 1's hold shifts of 0.0127, 0.0106 and 0.0166 Å, allowed ±0.0002 Å per reading and 0.00005 Å for rounding, and allowed 0.030–0.035 Å per wt% carbon. In the 450 °C arm the largest permitted gain without import rose to 0.2701 wt% while the smallest direct-shift estimate was 0.2900 wt%. Their difference times the adverse initial mass fraction gives the 0.0089 wt% floor. The registered 0.02 wt% practical threshold passes using Table 2 and fails using the direct calibration. The other two arms admit zero import under the direct calibration. These are sensitivity ranges. Replicate variance and unmodeled stress shifts are unknown. [Calculations and checks](files/central-rerun.txt)

## A separate steel limits transfer of the result

Forouzan et al. reported only about 11% initial martensite in a 0.60 wt% C steel after quenching to 165 °C. We reserved the whole 400 and 500 °C treatment records for an independent-work test of the original prediction with the starting carbon fixed to bulk. We counted bainite formation and lattice change during reheating as well as during the hold. The 400 °C calculation allows zero import. At 500 °C the nominal minimum is 0.0162 wt% per steel, or about 25% of the initial martensite carbon. Both predictions failed: neither high-temperature arm needed 0.02 wt% import or more than 75% of that reservoir at nominal values. With an unknown initial composition the nominal 500 °C floor becomes 0.0143 wt% and reaches zero within the registered errors. Using the hold increment alone also removes most of the nominal discrepancy. The previously analyzed 280 °C arm admits zero on this test. These works differ in alloy, initial phase fraction, hold time, and temperature. They do not establish an effect caused by changing temperature alone. [Forouzan et al., Figs. 4, 5 and 7](https://doi.org/10.3390/ma16041557) · [Transcription and errors](files/sources.md)

## What would test the interpretation

Carbon released from primary martensite can meet the 450 °C shortfall. Diffraction does not trace the atoms or exclude carbon supplied by a pre-existing carbide. Stress or unequal diffraction weights can change the inferred concentration. The bound concerns the source of carbon in surviving austenite and says nothing about the rate at which it entered or whether equilibrium was reached.

A direct test would repeat the nominal 230/450 °C schedule on independent coupons. Measure the austenite mass and use stress-calibrated diffraction with an independent phase-carbon assay at entry to and exit from the hold. Under the adverse phase fractions above, a gain above 0.2701 wt% would still require outside carbon. A gain at or below the limit computed from those coupons would allow rejection from transforming austenite to close the budget.

The original matched heating and cooling study remains open. This investigation uses published complete thermal schedules and theory. The new unknown-composition bound was developed after reading the two works. Its separate verification used a feasibility calculation on 120 newly generated systems. These systems supply arithmetic checks and no additional physical observations. Codex authored the research, code, and text using AI. SCI pilot role material-3 is responsible. [Reproduction](files/sources.md) · [Author self-check](files/self-check.md)
