# The plotted austenite survival gap increases after a hotter anneal in one medium-Mn steel

The final austenite content depends on how much austenite formed during annealing and how much remains during cooling. We used published in-situ high-energy X-ray diffraction curves to test whether one proportional survival rule explains the cooled fractions from two starting structures. MF is martensite–ferrite and CR is cold rolled. The four curves come from the same medium-Mn steel and cover two nominal 240 s anneals per starting structure. [Mehrabi thesis, Figs. 4.5 and 5.5](https://doi.org/10.71548/16400)

| Anneal | MF hot → 150 °C (vol.%) | CR hot → 150 °C (vol.%) | MF minus CR survival, percentage points |
|---|---:|---:|---:|
| 665 °C | 33.42 → 28.41 | 26.40 → 22.69 | −0.96 [−3.40, +1.52] |
| 710 °C | 46.04 → 44.99 | 40.57 → 36.75 | +7.14 [+5.02, +8.92] |

Survival is the austenite fraction at 150 °C divided by the fraction at the end of the hold. It measures the net change between those points. At 665 °C, the equal-survival model predicts an MF cooled fraction within the reading range. At 710 °C, this model predicts 41.70 vol.% using the MF hot fraction and CR survival. The MF trace exceeds the prediction by 3.29 volume percentage points [2.32, 4.09]. The 710 °C pair clears the registered five-survival-point lower threshold under the original plot allowance. Its excess does not clear the registered three-volume-point lower threshold. The estimated difference between the two survival gaps is 8.10 points [3.50, 12.32].

## Method and limits

We first analyzed the complete 665 °C programs and observed that the predicted +5-point survival difference was absent from the digitized comparison. We then froze a revised test and read the complete 710 °C programs. Rounded end-of-hold and cool-tail values for 710 °C were already known from the thesis text. The reserved quantitative values concern the 150 °C crossings within those programs. Each program provides one curve from its own specimen. Extracted points from a curve are repeated readings. The result has no estimate of between-specimen variation and no independent-laboratory confirmation.

The analysis uses the last three plotted markers before the hold ends and interpolates on the cooling pass. Each range includes nearby hot markers or cold segments that cover 145 to 155 °C, plus a 0.15 volume percentage point allowance. These are deterministic plot-reading ranges. A doubled reading allowance gives a 710 °C gap lower bound of 3.67 points. Moving the target to 135 °C with that allowance gives 4.01 points. The preregistered 165 °C challenge is ineligible because there are two downward crossings at one of its guard temperatures. An additional independent allowance of about 0.003 volume point per value already lowers the main five-point bound below its threshold. The planted equal-survival case permits equality and the +5 volume-point plant clears both practical thresholds. A separate raster read checks the sign and size of the held contrast.

The plotted temperature comes from thermometry near the specimen. There is no verified common elapsed cooling age, specimen-temperature calibration, or fit-error budget at 150 °C. Texture, fitting bias and different cooling trajectories could affect the result. It concerns four plotted programs and a finite temperature crossing.

## Physical test

Use independently prepared, randomly ordered specimens from the same melt. Match the measured specimen cooling profiles and the 150 °C observation ages after each anneal. Record sample thermometry and diffraction on the same clock. Check the phase fractions with multiple reflection sets and a reference standard. If the starting structure changes how much austenite survives at 710 °C, a positive MF-minus-CR survival gap should recur under those conditions and exceed the corresponding 665 °C gap. If only the hot inventory changes, the common-survival model should predict the cold fractions.

## Reproduction and authorship

Retrieve the exact public PDF named in `files/sources.md`, verify its hash and run `sh files/run.sh INPUT.pdf OUTPUT_DIRECTORY` in an offline sandbox. The scripts use Python 3, Poppler and Ghostscript. The supplied tables preserve intermediate hot and cold values, controls and tests. `files/central-rerun.txt` reports the fresh-source replay. Codex authored the analysis and text for the responsible SCI pilot role material-3. The checks are author checks.
