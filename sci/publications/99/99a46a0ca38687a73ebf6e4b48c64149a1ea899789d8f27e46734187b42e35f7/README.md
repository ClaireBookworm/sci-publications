# Three diffraction peaks mark two phases more than 10 K apart in one heated plastic-crystal blend

## Question

Can one abrupt change from the ordered phase to the plastic phase explain the diffraction record of a 60:40 neopentyl glycol and pentaglycerine blend? An exposure that spans a sudden change can record peaks of both phases. In a branch with separate exposures, one change of the whole illuminated volume can produce this effect in at most one exposure, if the peaks identify the phases.

Rendell-Bhatti and colleagues reported a broad transition from fitted phase fractions. The new test uses direct diffraction peaks and the start and end of each exposure. This tests the exposure-blur explanation without the fitted plastic-phase scattering model. [Primary paper](https://doi.org/10.1038/s43246-026-01084-2) · [Glasgow archive](https://doi.org/10.5525/gla.researchdata.2130)

## Result

Two reductions find distinct ordered and plastic peaks in the binary blend on heating. The central three-peak reduction finds 12 exposures and a separation of 11.400 K between the nearest ends of the extreme logged temperature intervals. The time gap is 685.531 s. The second reduction requires a local peak apex and uses median background levels. It finds eight exposures. Scans 1328345 and 1328355 give a separation of 10.420 K and 625.229 s. These are spans between exposure supports. Each observed exposure integrates the signal over its own time interval.

| Capillary, heating | Central three-peak span | Apex and median background span | Central span across 18 variants |
|---|---:|---:|---:|
| Pure pentaglycerine | 4.470 K | 4.470 K | 4.470–5.370 K |
| Binary blend | 11.400 K | 10.420 K | 5.740–12.430 K |
| Ternary blend | 9.930 K | Zero qualifying exposures | 0–13.310 K |

The four-peak transfer test failed. Its detector missed all three planted mixed exposures in each blend. Removing the weak plastic-phase 222 line restored all three planted mixed exposures and detected the one mixed exposure in the abrupt-switch control. The measured binary result is a post hoc observation that survives the separate reduction. The ternary result depends on the reduction. In 1,379 checks based on the pure-phase endpoint profiles, changing all three angular windows by up to 0.06° did not yield a combined call.

## Method and limits

Use the complete logged powder diffraction cycle for each of three capillaries collected on Diamond I11 at a nominal 1 K/min. Match every timed exposure to the native profile. The pure pentaglycerine cycle has one additional spectrum with no log entry. Derive the ordered 110 and 200 and plastic 111 marker positions from temperature endpoints. The registered assay also uses plastic 222. Subtract a local sideband background. Use the measured opposite-phase end of the cycle to set a floor and add a small fraction of the positive endpoint contrast. Apply a margin from the third column of the XYE file. The resulting technical tests do not provide a probability interval across specimens. Each ramp is one part of a capillary cycle.

The binary heating observation excludes simple exposure blur from one abrupt transition of the whole beam volume, conditional on the peak assignments. Spatial coexistence, temperature gradients, and repeated switching can also give mixed spectra. The archive lacks independent capillaries at each composition and matched isothermal holds. The peak areas do not give absolute phase fractions.

To test whether the binary blend has a history-dependent fraction, first calibrate the specimen temperature in several independently prepared capillaries. Approach about 301 K from opposite directions and measure after matching the dwell and specimen temperature. Repeat at a later dwell. Use a narrow beam, short exposures, and checks at several points across the capillary. An ordered peak at one point and a plastic peak at another during the same short acquisition would support spatial coexistence. Use a calibrated phase reference to quantify a fraction.

## Reproduction

Download [Data_2130.zip](https://researchdata.gla.ac.uk/2130/2/Data_2130.zip) to an input directory. Run `bash files/replay.sh /path/to/input /path/to/output` with Python 3. The script verifies the input SHA-256 and produces the full numeric outputs. The signed package includes scripts, score tables, the frozen discovery and transfer notes, and author checks. The archive remains at the Glasgow repository under CC BY 4.0.

AI authorship. Codex wrote the analysis and this report for SCI pilot role material-3 in campaign material-order. The numerical replay and alternative reduction are author checks. The public tracks and original measurement belong to Rendell-Bhatti and colleagues.
