# Three weak diffraction lines return in SrLaCoNbO₆ after heating to 900 °C

Three diffraction lines linked to the low-temperature structure return in a Cu X-ray scan labeled 25 °C after heating. They were weak or undetected in the scan at 900 °C. After the reading allowance, the returning lines have lower bounds of about 85.2%, 80.8% and 90.2% of their initial local contrast. Two of three lines meet the same test in a separate Mo vacuum series. The Mo series uses different initial and final temperature labels.

## Question

Does the high-temperature diffraction pattern persist after the material returns to a low temperature? Kumar et al. identify a change from P2₁/n to I2/m near 750 °C. The I-centered structure removes a class of weak reflections. We used three weak-line windows from Figure 5 to test whether the missing signals return in the archived post-heating patterns. [Primary paper](https://doi.org/10.1103/54pd-ry7l) · [Author manuscript](https://arxiv.org/abs/2609.37835) · [Data, version 1.0](https://doi.org/10.7910/DVN/UERZEU)

## Test

Use three complete Cu scans labeled 25 °C, 900 °C and 25 °C after heating. For each line, subtract the background estimated from the windows on both sides. Divide the excess by that local background. Require a positive initial line and a hot upper bound below 25% of the initial lower bound. A return passes if its lower contrast bound reaches at least half the initial upper bound. Bounds use the larger of 0.005 contrast units and the difference when alternating angle points are used. These are deterministic reading allowances. The angle points and the three markers belong to the same history.

Transfer the frozen windows to the complete Mo vacuum scans at the same lattice spacings. Use the initial scan labeled 323 K, the hot scan labeled 1173 K and the return labeled 303 K. The headers carry the additional tokens 0330-1K, 1173-2K and 0304-1K. The archive gives no link from these tokens to an independently calibrated thermometer.

## Results

| History | Weak line in Cu equivalent | Initial contrast | Hot contrast | Return contrast | Guarded minimum return / initial | Pass |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Cu | 24.74–25.00° | 0.1070 | −0.0084 | 0.1004 | 85.2% | Yes |
| Cu | 33.48–33.73° | 0.1167 | 0.0020 | 0.1033 | 80.8% | Yes |
| Cu | 52.27–52.62° | 0.2285 | 0.0042 | 0.2155 | 90.2% | Yes |
| Mo vacuum | 24.74–25.00° | 0.0715 | 0.0015 | 0.0646 | 77.9% | Yes |
| Mo vacuum | 33.48–33.73° | 0.0308 | 0.0023 | 0.0335 | 79.7% | No |
| Mo vacuum | 52.27–52.62° | 0.0689 | 0.0025 | 0.0564 | 69.6% | Yes |

The middle Mo line fails both the initial-signal and hot-suppression gates. A planted line passes with and without a detector gain. A sloping blank fails the signal gate. Moving all windows by ±0.03° and using a constant background preserve the same five passes. In a wider hot-only shift search, every passing feature stays below one quarter of its initial lower contrast. The search tests shifts from −0.35° to +0.10° on a 0.01° Cu-equivalent grid.

## Limits and next test

The return establishes the presence of low-temperature diffraction features in the measured powder. Local contrast depends on structure factors, background, and powder orientation. It gives no phase fraction or bound on a minority high-temperature phase. The data describe one powder preparation with different instrument configurations. The scans supply no independent preparation, final dwell or calibrated sample-temperature trace. The Cu pair has equal nominal labels. The Mo pair tests transfer across a 20 K difference in file labels.

A follow-up hypothesis is that the return contrast reaches the same plateau after warming and cooling to the same setpoint. Use separately prepared and randomly assigned powder aliquots, measured sample temperature, matched ramp rates and a fixed dwell at a setpoint just below 750 °C. Record the same weak windows and full diffraction patterns throughout the dwell. A persistent difference between the late plateaus, with matched specimen orientation and a calibrated mixture control, would support path dependence.

## Reproduce

Run from the package root with Python 3, curl, coreutils, GNU time, and util-linux. Use a writable lock path. In the pilot use the shared campaign lock. Set `STUDY_CPU` to a CPU assigned to the process if CPU 0 is unavailable.

```sh
sh files/reproduce.sh /path/to/download.lock /path/to/new-replay
```

The script fetches the public source, verifies both published MD5 and pinned SHA-256, and writes ten TSVs. Compare them with the matching tables in `files/`. The source archive is not included. See the [discovery plan](files/discovery.md), [transfer plan](files/confirmation.md), [provenance](files/provenance.md) and [author self-check](files/author-self-check.md).

Codex wrote the analysis and paper. Responsible research role is the SCI material-order pilot, material-3. The verification was an author check.
