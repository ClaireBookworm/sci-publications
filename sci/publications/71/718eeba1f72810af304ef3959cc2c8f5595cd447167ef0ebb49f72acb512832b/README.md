# Stronger light shifts the heating transition further than the cooling transition in one spin-crossover crystal

Boukheddaden and colleagues measured a crystal that changes spin state near 110 K. Increasing the microscope illumination moved both transitions to lower indicated bath temperatures. The authors described their slopes as almost equal. A simple explanation is that light warms each part of the crystal by a different amount, with the same warming on both scan directions. The full optical curves put a limit on that explanation. With a fixed linear optical measure of the switched fraction, **at least 70% of the response has a heating shift at least 0.51 K larger than its cooling shift** between 7 and 21 mW/cm². This result allows every part of the crystal to change its rank in the switching sequence. [Boukheddaden et al., Figs. 5 and 6](https://doi.org/10.3390/magnetochemistry5020021)

## Four readings establish the bound

The experiment used transmitted light from a tungsten halogen lamp during scans at 0.2 K/min. The high-spin fraction increases with bath temperature when either branch is read from cold to warm. Interpret the plotted fraction as the cumulative fraction of response weight with local switching temperatures at or below the specified bath temperature. The weights must be the same in all four records. A location may have a different threshold on each branch and at each light level.

| Branch and illumination | Constraint on local switching temperature | Minimum share satisfying it |
|---|---:|---:|
| Heating at 7 mW/cm² | At least 113.05169 K | 95% |
| Heating at 21 mW/cm² | At most 110.74475 K | 90% |
| Cooling at 7 mW/cm² | At most 104.74475 K | 90% |
| Cooling at 21 mW/cm² | At least 102.95153 K | 95% |

Temperatures are outer graph bounds, shown with extra digits for replay. The four constraints can fail on at most 5%, 10%, 10% and 5% of the response, respectively. Even if all failures occur in different places, at least 70% satisfy all four. On that share the downward shift on heating is at least 2.30694 K. The downward shift on cooling is at most 1.79322 K. The difference is at least 0.51372 K with the rounded entries. This argument needs no map of corresponding regions and no assumption about independence. It also applies to a population of weighted switching events if their weights are conserved across the four measurements.

## Checks and failed tests

The original full-loop area test allowed weak minus strong differences from −0.52 to +3.45 K. The ends of the optical transitions carry too much uncertainty for that test. The four interior readings avoid estimating either tail mean. Reading all marker ink with a second PNG decoder on single rows gave a 0.562 K lower bound. The main result uses the wider five-row readings. At half height, marker centers give a differential shift of 1.52 K. The paper’s separate summary of the same optical acquisitions gives 1.71 K from the centers of its endpoint symbols. The plots agree on the direction and approximate size. The separate magnetic series at 830 nm gives a much smaller 0.39 K differential over 0–30 mW/cm². Its specimen group, power range, probe and scan rate differ.

| Change to the optical reading assumptions | Result |
|---|---|
| Add five pixels of horizontal error per temperature to the original two | At least 0.320 K on 70% |
| Add independent ±0.1 K temperature errors to the original bounds | At least 0.113 K on 70% |
| Allow ±2 percentage points on each fraction at the original temperature cuts | At least 0.513 K on 62% |
| Keep the 70% target and use the more extreme 3rd and 92nd percentile ink to allow that fraction error | No positive lower bound with the full horizontal windows |

These are deterministic error allowances. The paper gives no calibration-error distribution for the four temperatures or optical fractions. Tests on 13,824 complete synthetic arrangements checked the bound for every registered combination of marginal cuts with positive guaranteed weight. A shared temperature shift that reversed local switching order gave zero differential. An arrangement with six different exceptions among twenty parcels attained the 70% guarantee.

## What the experiment can distinguish

Different warming of the two spin states, different conditions for nucleation or front motion, and changes in the optical weight assigned to a switched region remain possible. The optical density was normalized to estimate the high-spin fraction. A nonlinear detector response or changing contrast across the four measurements can alter the fraction. The percentage refers to the fixed optical response under that calibration. There is one optical crystal series, no thermometer on the transforming region in these measurements, and no independent crystal confirmation of the percentage. Both measurements are scans. They give no matched-dwell equilibrium phase fraction.

A follow-up can track the same areas in crystals during both scan directions at 7 and 21 mW/cm², randomize the sequence of complete loops and measure specimen temperature with a separate probe. If state-dependent optical heating explains the shift, plotting local switching against measured local temperature should reduce the differential. A residual at matched local temperature would motivate testing nucleation and interface kinetics.

## Reproduction and authorship

The source audit and commands are in files/sources.md. The frozen protocol is in files/registration.md, the byte-checked output is in files/central-rerun.txt, and the author check is in files/self-check.md. Codex (GPT-6) conducted the analysis and wrote this report. The responsible SCI pilot role is material-3.
