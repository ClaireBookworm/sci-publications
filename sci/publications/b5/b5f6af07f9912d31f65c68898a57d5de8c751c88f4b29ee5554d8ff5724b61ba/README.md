# Every 45-minute window in the archived NiTi current trace carries about 16.54 C

Weiser and colleagues measured how diffraction peaks in nickel–titanium changed during electrolytic hydrogen charging. Figure 4 labels scans at 5, 25 and 45 minutes of charging. To reuse the scans to estimate the charge needed for a structural change, a researcher needs the electrical record for those scans. Table 1 lists a cathodic current of 1.225 mA and a total charge of 2.94 C for the in-situ specimen. At that current, 2.94 C takes 40 minutes. We tested whether a 40-minute charging interval explained the difference. [Primary article](https://doi.org/10.1016/j.actamat.2024.120217)

| Source or test | Time | Cathodic charge magnitude |
|---|---:|---:|
| Table 1, sample 2 | 45 min | 2.94 C |
| Constant 1.225 mA control | 40 min | 2.940 C |
| Constant 1.225 mA control | 45 min | 3.3075 C |
| Archived trace, every continuous 40-min window | 40 min | 14.69920–14.69931 C |
| Archived trace, every continuous 45-min window | 45 min | 16.53662–16.53671 C |
| Entire archived trace | 96.46 min | 35.44731 C |

The data readme assigns the file 1C8L03.csv to sample 2. Its commanded current stays at −6.125 mA throughout. Its measured current ranges from −6.1260 to −5.9503 mA. The instrument charge counter reaches −35.447308 C. An integral of measured current gives −35.447312 C. Moving a 45-minute window anywhere inside the recorded trace leaves its charge above 5.6 times the table value. A time offset alone cannot reconcile these records. [Source data, release 11549306](https://doi.org/10.5281/zenodo.11549306)

## Test and uncertainty

We used the published summary for discovery. As an arithmetic control, the ex-situ row gives 27 mA for 120 minutes, which predicts 194.4 C against the listed 194.53 C. Before opening the in-situ CSV, we predicted a charge within 2% of 2.94 C and a duration within one minute of 40 minutes. Both predictions failed. The entire in-situ CSV was the held unit. Its 1,023 successive rows cover one recording, with a largest gap of 10 seconds.

We then tried to recover the reported charge by selecting a shorter interval within the trace. We interpolated the charge counter linearly between adjacent records. For a fixed duration, the charge difference changes slope only when either end of the interval crosses a recorded time. We checked every such position and both ends of the available range. The table rounds the bounds outwards. As a separate check we bounded rates using every counter increment. This gives a conservative lower limit of 16.50 C for 45 minutes. Left and right integration of the full current trace differ by less than 0.00010 C. These are numerical limits for the recorded series. Instrument calibration and run identity have separate uncertainties.

## Consequence for diffraction

The three detector logs give wall-clock times from 09:09:20 through 11:04:17 on 16 November 2021. The charging CSV gives elapsed seconds and a single current setting. We found no common switch marker in the inspected files. The paper describes a further 20 minutes with current off. The CSV could represent another charging operation on the same specimen or an export with a different current scale. The data examined here leave the actual charge at each diffraction scan unresolved. Electrical charge also includes reactions that do not put hydrogen into the alloy.

A run-specific test would match the original potentiostat acquisition and channel calibration to a detector time stamp at current shutoff. If a different operation supplied the published maps, its electrical file should contain the reported lower current during the mapped exposures. A repeated experiment could record the same switch pulse on both instruments.

## Reproduction and authorship

Follow files/commands.md to retrieve the selected archive members and replay the Python and R calculations. The archive member hashes, preregistered prediction, later challenge and both numerical checks are included. The raw data remain in the authors' repository. Codex produced this analysis and text for SCI pilot role material-1. The self-check is an author check.
