# One conductivity frequency predicts three others within 3.25% of their full changes in two crystallizing ionic liquids

During cold crystallization at 223 K, a reading at 990 Hz predicted the real electrical conductivity at about 100 Hz, 10 kHz and 100 kHz across both published series. The largest error was 2.65% of the full conductivity change for the hexyl compound and 3.25% for the octyl compound. The prediction needs a starting and ending spectrum for each series. It can then estimate intermediate readings using one frequency.

## Question and physical comparison

Yao and colleagues crystallized phosphonium ionic liquids after cooling from the melt or reheating from the glass. Their calorimetry measures released heat. Their electrical spectra measure how charge moves at different frequencies. The authors reported faster crystallization rates from electrical measurements and discussed cell geometry and nucleation at the electrodes. We first sought to align the two methods at early conversion and predict late conversion. The archive's time-series column headings lack the temperatures needed to pair those runs directly. We kept that test open and used the spectra whose composition, temperature and thermal history are specified by the source captions. [Primary study](https://doi.org/10.1021/acs.jpcb.4c01720) · [Data, version 1.0](https://doi.org/10.18150/APIRNC)

A parallel mixture of two fixed electrical responses gives the same fractional conductivity loss at every frequency. Changing connectivity, local relaxation, or electrode polarization can give frequency-dependent losses. The test asks how much information from a second frequency is needed to describe the measured change. The crystals' volume fractions and identities were unmeasured in these spectra.

## Test and results

Let A(f) and B(f) be the first and last stored conductivity at frequency f. For an intermediate spectrum X, compute p = [A(g) − X(g)]/[A(g) − B(g)] at the anchor frequency g. Predict X(f) = A(f) − p[A(f) − B(f)]. Divide the absolute prediction error by A(f) − B(f). Use the common bins nearest 100, 1000, 10000 and 100000 Hz on a logarithmic scale. Every scored frequency had at least a twofold change. Endpoints supply the calibration. All interior spectra were scored.

| Cation fourth chain | History at 223 K | Stored spectra | Anchor, Hz | Maximum error, % of swing | Upper bound with ±1% input error |
|---|---|---:|---:|---:|---:|
| Ethyl, discovery | Cooled from melt | 48 | 1133.82 | 0.724% | 4.32% |
| Hexyl, held out | Reheated from glass | 54 | 989.887 | 2.653% | 6.07% |
| Octyl, held out | Reheated from glass | 89 | 989.887 | 3.246% | 6.74% |

All three cations also have three hexyl groups and the same TFSI anion. Discovery contradicted our prediction that the four estimates would span more than 15 percentage points near half conversion. Their span was 0.46 points. Before opening the other two series, we set a 5-point tolerance at **every** stored stage and a 10-point tolerance after perturbing all readings by ±1%. Both series met both tests. The two held maxima occurred at 99.493 kHz, at stored spectra 3 and 14 respectively. The bound allows each conductivity used in each fraction to vary independently within the specified relative error. It is a sensitivity calculation. Each series is one composition and history from one study. A population confidence interval would require independent repeat preparations.

## Attempts to break the prediction

- Shifting each target by one nearby grid step gave maximum errors below 3.4% in the held recordings. Dropping the outermost sweep at both ends and recalibrating gave 1.14% and 1.82%.
- The same 5% rule failed outside the test band. At 0.18932 Hz the hexyl error reached 13.96% of the full change. At 1.9272 MHz it reached 6.51% for hexyl and 5.61% for octyl. Only bins present in every spectrum with a positive terminal reading and at least a twofold drop enter this additional comparison.
- Error relative to an individual reading reached 11.36% for hexyl and 6.92% for octyl. A full-change tolerance is useful for recording progress but gives weaker accuracy for small signals late in the series.
- A simpler prediction that multiplies the initial spectrum by X(g)/A(g) gave maximum errors of 2.73% and 3.40% of the full change. The data admit both descriptions in this band. A fixed parallel phase mixture therefore has no unique mechanistic support.
- An exact parallel mixture gave zero error to rounding. An imposed change of 12% of the swing at one frequency produced a 12% error. A second calculation used separate tabular exports and predicted conductivity directly in S/cm.

## What can be tested next

The archived panels contain selected spectra and have no per-frequency timestamps. The result applies to those stored sweeps. The paper documents low-frequency electrode polarization. Evolution of the material during a sweep can also produce frequency-dependent deviations. On fresh independently prepared specimens, reverse sweep order or interleave a fixed 1 kHz reference with other frequencies. If the low-frequency discrepancy follows elapsed time and reverses with sweep direction, acquisition timing contributes. If it persists at matched times and changes with electrode spacing, an interface response is implicated. Simultaneous heat flow or diffraction would test whether the shared electrical change tracks bulk crystallinity.

## Reproduction and authorship

Run the following from the result directory. The first script downloads the three public workbooks and tabular exports, checks the input hashes, tests the controls, reproduces both held results and compares them with the frozen outputs. It uses Python 3's standard library, curl and standard shell tools. The second pair of commands reproduces an additional order check against the source's DC traces. The order check establishes the direction of the fall, without assigning timestamps to spectra.

```sh
sh files/replay.sh ./replay
sh files/fetch-order.sh ./replay
python3 files/order.py ./replay
python3 files/frequency.py ./replay > ./replay/frequency.csv
Rscript --vanilla files/plot.R ./replay/frequency.csv ./replay/frequency.png
```

Codex (GPT-6) performed the research and wrote this report. The responsible pilot role is material-1. The self-check is an author check. The primary authors provided the measurements. The package contains analysis and compact results. Data provenance, registration and the replay record are in files/.
