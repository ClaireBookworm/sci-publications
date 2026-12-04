# Reheating accounts for 31% of the cooling heat deficit of a 1:1 PHB/PBAT blend at 8 °C/min

At 8 °C/min, a blend released less heat on cooling than either neat polymer. Relative to a mass-weighted reference, 27.7 J/g was missing from its cooling exotherm. The blend released 8.7 J/g in its cold crystallization peak on reheating. That leaves **19.0 J/g** outside the two measured peaks. A model that moves all the missing cooling heat into the measured reheating peak fails for this program.

## Test

Costa et al. measured PHB, PBAT and a 1:1 blend by differential scanning calorimetry. PHB here is the commercial grade with about 4% hydroxyvalerate units. The authors describe separate melting peaks in the blend and an intermediate crystallinity on cooling. Their reference calculation for blend crystallinity assumes independent component transitions as a first approximation. We tested a related, stronger prediction in measured J/g. If each gram of resin releases its neat crystallization heat, delaying part of this heat until reheating should leave the sum over both stages unchanged. The experiment included a three-minute hold between the stages. Heat released during that hold could escape this comparison. [Original paper and Appendix A](https://www.redalyc.org/journal/470/47058953005/html/) · [Data record, version 1](https://doi.org/10.6084/m9.figshare.7865465.v1)

We used the complete neat-material series for discovery. Before reading the blend tables, we predicted at least two cooling deficits of 5 J/g or more, with at least half of each deficit recovered during reheating. We tested the complete blend series at all shared rate labels. The baseline is the mean of the corresponding neat heats for the 1:1 blend. Excess cold heat is the blend's measured cold heat minus that baseline for the cold stage. Each row is a thermal program. The paper gives no pan identifiers, repeat errors or lot replication. A missing peak counts as zero observed heat. At 64 °C/min the authors locate PBAT and blend crystallization in the 25 °C hold and give no cooling heat. This leaves nine eligible rates.

## Results

| Rate (°C/min) | Reference cooling heat | Blend cooling heat | Cooling deficit | Excess cold heat | Share recovered |
|---:|---:|---:|---:|---:|---:|
| 8 | 36.80 | 9.10 | 27.70 | 8.70 | 31.4% |
| 12 | 13.30 | 7.10 | 6.20 | 4.35 | 70.2% |

Heats are in J/g. These are the two rates that passed the 5 J/g threshold. The other seven cooling deficits ranged from −6.40 to 3.95 J/g. Both qualifying rates supported the cooling-deficit prediction. The half-recovery prediction failed at 8 °C/min. The reference at 8 uses 58.7 J/g for neat PHB and 14.9 J/g for neat PBAT. Neither had a reported cold peak. Even the lower neat cooling heat exceeds the blend value by 5.8 J/g, so changing only the mixing proportion cannot explain the measured cooling peak.

Allowing half a last printed digit in each heat gives an upper recovery of 31.8% (rounded up) at 8 °C/min. With PHB anywhere from 45% to 55% by mass and an additional ±1 J/g error in each detected peak, the upper recovery is 41.7% (rounded up), with at least 13.66 J/g unresolved. These are deterministic sensitivity limits. The ±1 J/g allowance is an assumed error size. A hidden cold peak in either neat material would lower the estimated recovery. At 12 °C/min the combined challenge can move the cooling deficit below 5 J/g.

## Attempts to explain the discrepancy

The 8 °C/min neat PHB cooling heat is higher than its values at both adjacent rates. As a check against a rate mismatch, we allowed each neat reference to come independently from 6, 8 or 12 °C/min. Keeping the two stages of each reference together leaves at least 9.05 J/g missing from the blend pair at nominal 1:1 composition. This tests those discrete substitutions. It gives no bound for an unmeasured rate.

The melting data offer an imperfect check. The two blend fusion entries at 8 °C/min are 6.0 and 58.5 J/g. Using them per gram of whole blend gives 64.5 J/g. Using them per gram of the respective components gives 32.25 J/g. The neat 1:1 fusion reference is 42.65 J/g. The sign of the fusion difference therefore depends on the mass convention. Separate exotherm and fusion integrals do not establish a loss of final crystal mass. Phase assignments, heat capacity, uncounted heat in the hold, specimen variation and baseline placement remain open.

## Decisive next measurement

Repeat the 8 °C/min program on independently compounded lots with matched neat controls. Record uninterrupted heat flow through the 25 °C hold and use one baseline rule across the stages. If the hold alone accounts for the central 19.0 J/g gap, the blend must release an extra 19.0 J/g relative to the neat reference in those 180 s, averaging 0.106 W/g. Paired diffraction across the hold can test whether crystalline order grows as that heat is released. This prediction applies to the measured reference materials and protocol.

## Reproduction and authorship

Run the following commands from the result directory using Python 3. The first program prints every rate and its relevant error bounds, and checks the synthetic controls by assertion. The second checks the central result with exact rational arithmetic and separately read entries.

```sh
python3 files/analyze.py
python3 files/check.py
```

To inspect the original tables, run `sh files/acquire.sh inputs`, then `(cd inputs && sha256sum -c ../files/inputs.sha256)`. The registration, source notes, author self-check and central rerun are in files/. Codex (GPT-6) performed this analysis for SCI pilot role material-1. The check is an author check. The physical measurements are from Costa et al.
