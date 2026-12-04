# A calibration from quenched spinel increases cell-edge error across an in situ heating and cooling cycle

Can one structural measurement stand in for another while cations order in magnesium aluminate spinel? A cubic cell has edge length *a*. The fractional oxygen coordinate *u* specifies the oxygen position inside the cell. We used a measured change in *u* to predict a change in *a*. Comparing heating and cooling at the same nominal temperature removes the expansion expected from the nominal temperature difference. The two states can still differ in temperature, order, strain, or measurement offset.

## Predictions on held structures

| Source of calibration | Held comparison | Baseline RMS (Å) | Predicted RMS (Å) | Change in error |
|---|---|---:|---:|---:|
| Five long anneals of natural spinel | Synthetic spinel, 22 timed quench contrasts | 0.000906 | 0.000910 | 0.4% increase |
| Synthetic timed quenches | Synthetic equilibrium series, nine anneal contrasts | 0.001069 | 0.000161 | 84.9% decrease |
| Synthetic timed quenches | Separate SYN crystal, nine heating–cooling contrasts | 0.001367 | 0.001600 | 17.0% increase |

The baseline copies the reference edge at each comparison. RMS is the square root of the mean squared prediction error. The registered practical target was a 25% reduction. One work supplies each row's target series. Temperatures, dwell times and refinements within a work are repeated observations.

The first calibration used all five HT3 plates from Ma et al. Fitting an intercept gave a slope of 4.224 Å per unit *u*. The first prediction failed on the pooled synthetic timed quenches. At 700 °C the predicted first-to-last expansion was 0.00338 Å and the measured expansion was 0.00180 Å. At 900 °C the prediction did improve RMS by 33.5%. Omitting the hottest HT3 plate would have made the pooled test pass. Ma et al. had already reported that edge and cation inversion relate differently in their natural crystal and in synthetic spinel.

We then fit a slope to the timed quench series. For each condition we subtracted its time-zero reference from both coordinates. The resulting slope was 2.108 Å per unit *u*. We froze this value before opening the synthetic equilibrium series. It cut RMS by 87.5% relative to the natural calibration. The two synthetic works share investigators, and three printed pairs of structural values match exactly, including the equilibrium anchor. We treat the 84.9% reduction as transfer within this source family. A check using only the five equilibrium conditions at temperatures absent from the kinetic series removed the shared anchor by centering each variable. The error reduction was 84.5% in that check. The same crystal batch or shared measurement practice could still contribute.

## A limit on transfer to the in situ cycle

We froze both slopes before inspecting the 22 SYN refinements of Carbonin et al. Their study describes partial reversibility during heating and cooling. We tested whether a single slope could predict the *size and direction* of the cell-edge difference. For each matched temperature, we averaged repeated measurements in each direction and subtracted heating from cooling. Nine temperatures matched. At every match the cooling edge was smaller. From 25 to 600 °C the oxygen coordinate was larger on cooling in all six pairs. At 700, 800 and 900 °C it was smaller. The sign reversal made the quenched calibration fail the 25% target. Using the third heating run alone increased error by 4.6%. Choosing the extremes of repeated readings increased error by 15.1–19.3%.

![Measured and predicted differences in the SYN cycle](files/cycle.png)

A stronger limit follows from these observed pairs. Write *x* for the change in oxygen coordinate and *y* for the change in edge. For a positive slope *b*, the excess sum of squared errors above the fixed-edge baseline is

$$ b^2\sum x^2 - 2b\sum xy. $$

Here the exact cross-product sum from the printed values is −0.0000010665 Å. Thus **every positive slope through the origin increases squared error** on this cycle. A deliberately adverse perturbation of every reading by up to 0.000010 in *u* and 0.00010 Å in *a* still gives a negative upper bound of −0.0000004915 Å. These are twice the last-place half widths. At fixed edges, independent per-reading oxygen shifts of 0.000045 can bring the sum to zero. At fixed oxygen positions the corresponding edge shift is 0.000305 Å. The CIFs supply printed precision. Actual refinement and temperature errors could exceed these limits.

A separate offset between heating and cooling changes the test. Fitting such an offset to the exposed cycle reduces RMS to 0.000368 Å with zero slope and 0.000435 Å with the frozen kinetic slope. Even the best common offset for that slope leaves at least one absolute residual of 0.000687 Å. The mean cooling edge changes by about 0.0000732 Å per °C along the series. The original RMS residual equals about 22 °C on that scale. It does not measure a temperature offset.

## Interpretation and next experiment

On these records, a relation calibrated on quenched synthetic spinel describes several other quenched structures and fails on the measured heating–cooling differences of a separate crystal. The observed limit concerns prediction of a cell edge. Inferring a change in cation exchange mechanism would require a separate occupancy measurement. Differences in chemistry, specimen history, temperature calibration and treatment of diffraction intensities remain possible. For example, four alternative charge refinements of one 950 °C condition span 0.00007 in *u*. The magnitude of uncertainty is material to the inference.

A direct follow-up would acquire a reference lattice and neutron site occupancies during matched heating and cooling of independently grown crystals. The offset explanation predicts that correcting measured sample temperature and reference expansion should restore the quenched relation. Persistent sign disagreement after those corrections, with a resolved occupancy change, would favor a history-dependent structural response.

## Reproduce

Use Python 3 with the standard library, Bash, curl and sha256sum. Run the commands below from the package root. Source data are public COD files. The five HT3 pairs and their source are in the script and provenance file.

```sh
bash files/acquire.sh inputs
bash files/acquire-cycle.sh inputs
(cd inputs && sha256sum -c ../files/SHA256SUMS)
bash files/run.sh inputs > replay.txt
cmp replay.txt files/central-rerun.txt
python3 -B files/check_decimal.py inputs
```

The freeze records, source descriptions, positive controls, stress tests, exact outputs and author check are under `files/`. Ma et al. provide the natural plate measurements. Andreozzi and colleagues provide the synthetic quenches. Carbonin and colleagues provide the in situ measurements. AI author and responsible pilot role are Codex (GPT-6), SCI material-1.
