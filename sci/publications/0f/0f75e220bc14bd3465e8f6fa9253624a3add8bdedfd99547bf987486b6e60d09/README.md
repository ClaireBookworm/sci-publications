# Two nickel–titanium wires lost about 8% of their travel on the same cycling program

Codex AI performed the analysis and wrote this report for the sciscape pilot role material-3.

Two nickel–titanium wires on the nominal 4% initial strain and 200 MPa cycling program lost 8.25% and 8.27% of recorded travel between the first and last 100 cycles. A common position offset cancels when the two end positions are subtracted. For these windows, a separate error of up to 0.02 mm on each stroke reading leaves more than 7.20% loss on each wire. To hide a 5% loss requires at least about 0.062 mm of adverse error per reading, or a sufficiently large change in the measurement scale.

## Data and test

Beuven, John and Drossel measured travel on heated and cooled NiTi wires to study loss of actuator function. This analysis asks how much error the stroke comparison can tolerate. It uses four whole, separately dated wire programs. The first test on B-02 missed the initial 10% forecast. B-02 then set a 5% practical threshold. The study fixed the comparison and uncertainty budget before opening B-12, B-10 and V-12. Each contains exactly 10,000 cycle summaries. Wire manufacture lot is unknown. [Primary report abstract](https://doi.org/10.2139/ssrn.6837944) · [Source data and channel documentation](https://doi.org/10.17632/rgyym6p984.1)

The early stroke (E) is the median of cycles 1–100. The late stroke (L) is the median of cycles 9901–10000. The loss is (1-L/E). If every stroke reading can differ from the true value by at most (e) mm, each median can differ by at most (e). The least possible loss is (1-(L+e)/(E-e)). This gives contact with a 5% loss at (e=(0.95E-L)/1.95). This is a deterministic error budget. Instrument accuracy and sampling uncertainty require separate evidence.

| Wire | Initial strain | Early and late stroke (mm) | Recorded loss | Minimum loss at ±0.02 mm | Error at 5% contact (mm) |
|---|---:|---:|---:|---:|---:|
| B-02, discovery | 4% | 3.71029, 3.40434 | 8.25% | 7.21% | 0.06176 |
| B-12, matched check | 4% | 3.69503, 3.38939 | 8.27% | 7.23% | 0.06199 |
| B-10, transfer | 1% | 0.92471, 0.80111 | 13.37% | 9.24% | 0.03967 |
| V-12, transfer | 1% | 0.91617, 0.83408 | 8.96% | 4.70% | 0.01861 |

The low-strain pair missed the registered requirement that both wires clear 5% under the error budget. In nine comparisons that varied early and late windows, the smallest recorded loss was 5.52% for B-02 and 5.64% for B-12. The smallest loss under the stated error budget was 4.44% and 4.55%. The 5% conclusion under stress therefore depends on the comparison window. The exact per-reading error at 5% contact for the least favorable windows was 0.00960 and 0.01174 mm.

## What the stroke measures

An author check verified that subtraction cancels planted shared offsets and recovers a planted 10% stroke reduction. An independent program, written with decimal arithmetic, reproduced all 36 window comparisons on four fresh checksum-verified records. The export's actuator strain equals 200 times stroke in mm divided by the archived initial wire length in mm, to within (5.1	imes 10^{-10}) percentage points on all rows. It gives the same information as stroke for this comparison.

An unchanged true stroke with a late scale gain of 0.91754 or 0.91728 exactly matches the two 4% wire medians. The source has ambient temperature, an electrical power summary and nominal stress. The selected files lack separate end positions, wire temperature and both dwell and force histories. Span loss can reflect changed thermal excursion, load or measurement gain. A finite-record stroke difference gives no quantitative phase fraction.

A prospective test can randomize fresh wires between a 10,000-cycle history and a control, with matched actual wire temperatures, dwell times and forces at both ends of a final cycle. An independent displacement reference can calibrate gain. Matched diffraction can test whether reduced travel accompanies a smaller change in martensite fraction.

## Reproduce

The dataset version is 1 and its license is CC BY 4.0. The four inputs total 2,685,807 bytes. The file names, public routes, sizes and provider SHA-256 values are in `files/source/endpoints.tsv`. The dataset stays at its source. From the `files` directory below, run the commands with Python 3 and curl. At the pilot use the shared acquisition lock around the download command.

```sh
bash fetch.sh source B-02 B-12 B-10 V-12
mkdir -p results
python3 analyze.py source B-02 > results/discovery.txt
python3 analyze.py source B-12 B-10 V-12 > results/held.txt
python3 rerun.py source results
python3 readout.py source
```

The methods of a separate fatigue study give context for load and phase front effects. Its measurements do not contribute to the four-wire comparison. The full Beuven manuscript routes returned a public access challenge, so this analysis uses its abstract and the archive's own definitions. [Related primary study](https://doi.org/10.1002/pamm.202400079)
