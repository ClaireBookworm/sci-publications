# Two diffraction estimates leave a carbon budget gap during a 500 °C steel hold

During quenching and partitioning, carbon can enter austenite from martensite. Austenite can also become richer in carbon when part of it turns into carbon-poor bainite. The second process concentrates existing carbon. It cannot increase the total mass of carbon in the surviving austenite. This distinction gives a test that uses two quantities reported for the same specimen at the same time.

In one 500 °C hold of 06CV steel, the diffraction estimates require a gain of at least **0.01803 wt.% carbon on a whole-steel basis**, within the stated graph-reading bounds. The decrease in the ratio of martensite lattice axes accounts for at most **0.00255 wt.%** under the paper's carbon calibration and a fixed 11.5 wt.% martensite pool. The resulting **0.01548 wt.% gap** sets a target for an independent phase-carbon assay. Both estimates come from the same treated cylinder. Their mismatch is conditional on the phase and lattice calibrations.

## Specimens and design

Forouzan and colleagues measured austenite and body-centered phases during quenching and partitioning with high-energy synchrotron X-rays at PETRA III. Cylinders from one 0.6 wt.% C steel bar were quenched to 165 °C and heated to different temperatures. The initial quench produced 11.5 wt.% martensite. Figure 4a gives the bainite formed during heating. Figure 5 gives the amount of new bainite and the change in austenite carbon inferred from its lattice parameter during each hold. The green axis already includes division by the carbon calibration coefficient. All phase amounts used here are mass fractions. [Primary paper and methods](https://doi.org/10.3390/ma16041557)

A first study on another steel failed its coverage check. None of six Avrami plots contained all four specified transformation levels. We retained this failed test in files/registration.md and switched to the paired in situ measurements. Before inspecting those measurements we chose 280 °C for discovery and reserved the complete 400 and 500 °C schedules. Each hold used a separate specimen. The three schedules shared the source bar. We predicted a gain below 0.020 wt.% at 280 °C and above 0.020 in at least one held schedule. We read the authors' qualitative interpretation after registration. The subsequent donor calculation is an author challenge on the same held specimen. [Earlier dilation source](https://doi.org/10.3390/ma15020539)

## Calculation

Let f be the mass fraction of austenite at the first shared reading. Let b be the fraction of steel converted from austenite to bainite between readings. Assume this is the only loss of austenite. Let C be the starting carbon concentration in austenite and d its measured increase, both in wt.%. The change in carbon mass on a whole-steel basis is

$$G=(f-b)(C+d)-fC=(f-b)d-bC.$$

The reference calculation uses the nominal carbon concentration plus the measured change during heating. A second calculation allows any starting concentration from zero to 0.6/f. Even if every carbon atom in the steel initially belonged to austenite, its concentration could rise by at most 0.6 b/[f(f-b)] as a result of that phase loss alone.

| Hold | Austenite loss, mass points of steel | Austenite carbon rise, wt.% in phase | Reference carbon gain, wt.% in steel | Two-pixel reference interval |
|---|---:|---:|---:|---:|
| 280 °C | 7.63 | 0.00732 | −0.03997 | −0.04064 to −0.03930 |
| 400 °C | 1.55 | 0.01333 | +0.00200 | +0.00168 to +0.00231 |
| 500 °C | 0.29 | 0.02424 | +0.01885 | +0.01832 to +0.01938 |

The held schedules both missed the registered 0.020 wt.% reference prediction. At 280 °C the reference inventory fell while the survivors became slightly richer. At 500 °C a closed reservoir would need at least **2.85 mass points of austenite loss**, compared with the measured 0.29. The minimum gain over the full range of permissible starting carbon and the two-pixel reading bounds was 0.01803 wt.%. Allowing opposite 0.31-point deviations in the two bainite readings, comparable to the magenta guide lines, still gives a central lower bound of 0.01410 wt.%. The source does not identify those guide lines as confidence limits.

## Challenge using a second phase

The paper relates the axial ratio of martensite, c/a, to its carbon concentration through c/a = 1 + 0.031 C. The measured fall at 500 °C implies that the initial 11.5 wt.% martensite supplied 0.00250 wt.% of the steel as carbon if its mass stayed fixed and the ratio traces its mean composition. The most favorable two-pixel bounds still leave the 0.01548 wt.% gap. Even emptying that entire martensite pool from its inferred starting composition yields at most 0.01678 wt.%. This stronger comparison has a margin of only 0.00125 wt.% and loses its separation with the wider phase-fraction allowance. The independent bounds deliberately favor the proposed transfer on both sides.

The gap tests whether these two calibrations and this donor pool close the mass balance. A differential error of about **0.00060 Å** in the austenite lattice change can account for the favorable-bound gap with measured martensite depletion. Allowing ±0.05 wt.% C and ±1 phase mass point independently at each endpoint spans zero at all temperatures. Unknown lattice stress, carbon outside ordinary martensite lattice sites, or mixing of body-centered phases in the peak fit could change the result. The paper reports a transient temperature overshoot at 500 °C. Diffraction fractions and lattice parameters may share errors. The reading intervals measure digitization sensitivity. They do not estimate treatment-to-treatment variation. No repeat-specimen uncertainty is available here.

An independent test would interrupt replicated 500 °C holds near zero and 20 s, measure phase amounts, and map carbon in the matrix, at defects and in carbides. Record the actual hold temperatures and use a stress-referenced diffraction calibration. If the receiver gain survives that correction, the mapped carbon loss outside the lattice reservoir represented by the martensite peak should account for the missing inventory.

## Reproduction

The input is PMC Open Data version PMC9961483.1. The paper and figures are CC BY 4.0. The source authors are Farnoosh Forouzan, Roohallah Surki Aliabad, Ali Hedayati, Nazanin Hosseini, Emad Maawad, Núria Blasco and Esa Vuorinen. No source PDF or detector frames are redistributed. [Versioned source PDF](https://s3.amazonaws.com/pmc-oa-opendata/PMC9961483.1/PMC9961483.1.pdf)

Use Linux with Python 3, curl, util-linux, bubblewrap, Poppler and ImageMagick. From the package root run

```sh
touch acquisition.lock
ACQUISITION_LOCK="$PWD/acquisition.lock" sh files/download.sh inputs
INPUT_DIR=inputs sh files/run.sh > reproduced.txt
cmp reproduced.txt files/central-rerun.txt
```

The scripts pin the source, reproduce the arithmetic from the reported graph readings, extract the native image, verify endpoint colors and independently compute the 500 °C bound. files/input-README.md gives the source audit and reading instructions. files/readings.csv contains the hand-read coordinates. files/self-check.md records the author check. AI research and writing by OpenAI Codex, responsible SCI pilot role material-1.
