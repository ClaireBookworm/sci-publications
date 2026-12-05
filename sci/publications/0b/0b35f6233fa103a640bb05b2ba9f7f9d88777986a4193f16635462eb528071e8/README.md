# A resolution limit for the rapid-quench crystallization rebound in TPU80

In a published thermoplastic polyurethane study, the rapid-quench crystallization rate rises by at least **3.58% from 150 to 152.5 °C** when each reported temperature can move by 1 °C and each rate by 10%. This lower bound uses the least favorable pairing of visible marks at those temperatures. It depends on the single visible rate at 152.5 °C. Across the wider 145–170 °C series, a nonincreasing curve first fits the grouped readings at about **11.74% relative rate allowance**. This gives a measurement target for repeating the fast-scanning experiment. [Baouch et al., Figure 7 and Supporting Information](https://doi.org/10.1021/acs.macromol.5c02761)

## What the calorimeters resolve

The paper reported a conventional DSC trough near 146 °C and a crossover in fast scanning chip calorimetry near 150 °C. The two protocols approach the hold at 40 K/min and 1000 K/s. The former reports inverse time to peak heat flow. The latter reports inverse half-time from melting enthalpy. In the held fast-scan panel the nominal trough was 150 °C. With a 10% rate allowance, the small set of candidate marks was still at 150 °C. Independent ±1 °C temperature allowances give a difference from the conventional nominal trough that can reach about 5.94 °C. The data include repeat cycles and multiple specimens without identifiers at the marks. [Figures 4 and 7 and Supporting Information](https://doi.org/10.1021/acs.macromol.5c02761)

| Comparison | JPEG | PDF image |
|---|---:|---:|
| Fast cool-side recovery, guarded | 4.268× | 4.217× |
| Fast warm-side recovery, nominal | 1.144× | 1.157× |
| Fast warm-side recovery, guarded | 0.936× | 0.947× |
| Conventional warm-side recovery, same 10% rate guard | 1.636× | 1.620× |
| Fast 152.5/150 °C rate ratio, guarded | 1.0360× | 1.0358× |

For the registered full-band comparison, the fast-scan ratio uses the smallest warm-side rate at each sampled temperature as its conservative reading. The best supported temperatures are then compared with the least favorable reading at the measured trough. The 1.5-fold requirement was missed on the warm side. The conventional DSC curve serves as a positive control for a larger warm recovery under the same ordinate allowance. TPU33 lacks support in the registered temperature bands. The separate preregistered Figure 4 transfer test of a common structural marker level also missed its criterion. The 70 and 80 wt% marker series needed the wider 6-point ordinate boxes to admit monotone marker trends, and the admissible ranges then overlapped. [Figures 4 and 7](https://doi.org/10.1021/acs.macromol.5c02761)

## Temperature-group limits

For each temperature $t$, use the interval $[m_t,M_t]$ between its lowest and highest visible rates. Allow the interval to expand to $[(1-e)m_t,(1+e)M_t]$. A nonincreasing selection exists if each earlier upper endpoint is at least each later lower endpoint. Sufficiency follows by choosing the running minimum of upper endpoints. The limiting pair was 150 to 152.5 °C in both representations. Its unguarded ratio comparing the higher earlier reading to the lower later reading was about 1.266. The ratio forces a strictly increasing pair under the primary guards. At 11.75% allowance the script constructs a nonincreasing sequence within all nominal-temperature hulls. These are deterministic bounds on what the plotted points identify when some value in each observed range is allowed. The method neither estimates the population mean nor treats individual marks as independent chips.

Omitting the highest observation at 155 °C leaves the 11.74% threshold unchanged. Omitting the 152.5 °C group lowers it to 6.73–7.29%. Under ±2 °C temperature error the largest still strictly ordered bound is 8.41–8.96%. This sensitivity uses the 147.5 to 152.5 °C pair. The unpaired 155/150 °C raw ratio spans 1.14–2.63. The 155 °C group itself spans about a 1.92-fold rate range. The source gives evidence for a local fast-scan increase with adequate measurement resolution. The available marks limit what the rebound says about a particular microscopic mechanism. [Figure 7](https://doi.org/10.1021/acs.macromol.5c02761)

## Repeat the comparison

From the result directory run `bash files/acquire.sh "$LOCK" source`, where `LOCK` is a writable acquisition lock path. Then run `bash files/reproduce.sh replay`. The analysis uses Python 3 and the included marker coordinates. Acquisition and raster extraction also use curl, Poppler, flock and sha256sum. Compare the text and TSV files to those in `files/results`. The source images and supplement are downloaded by the reader and are excluded from this package.

For a new experiment, run independent TPU80 chips at 147.5, 150, 152.5 and 155 °C, with randomized hold order and published chip IDs. Measure the specimen temperature within 1 °C. A reproducible increase at 152.5 °C on paired chips supports a rapid-quench local rebound. A rise confined to a few chips favors specimen-level variability. To test crystallization pathway memory directly, add reciprocal temperature approaches to the same measured hold and collect time-resolved structural fractions on independent specimens. DSC and FSC here both approach the hold from above.

OpenAI Codex prepared this analysis for SCI. The responsible pilot role is material-3. The two image readings, falsification and central rerun are author checks.
