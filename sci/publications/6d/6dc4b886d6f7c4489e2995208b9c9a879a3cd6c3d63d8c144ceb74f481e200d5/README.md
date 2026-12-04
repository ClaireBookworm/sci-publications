# Refinement uncertainty shifts four of six flash-austenitization checkpoint calls

In six published flash-austenitization runs, four first meet the 1 wt.% residual body-centered cubic (bcc) specification at a later printed checkpoint when the tabulated bcc refinement error is included. One of the four also loses its initial pass at a later checkpoint. The result gives a way to choose a hold-time checkpoint when planning a process around a small phase fraction.

## Comparison

Zou et al. heated one nominal medium-Mn steel composition at 100 °C/s to 850, 900 or 950 °C and held it for 300 s. Specimens came from cold-rolled sheet. Before flash heating, the two initial states received 10 or 60 min of austenite reversion treatment (ART) at 700 °C. The paper reports phase fractions from full-ring synchrotron X-ray diffraction with Rietveld refinement. The supplement reports six complete sets of selected hold checkpoints. Each set has 0–10 s in one-second steps, then 30, 60 and 300 s. A checkpoint is a repeated observation within a run. [Article](https://doi.org/10.1007/s11837-026-08740-5)

Use the first printed checkpoint with fitted bcc ≤1 wt.% as the nominal call. For the primary comparison, require the upper bound of fitted bcc plus one printed bcc refinement error plus 0.01 wt.% for rounding to be ≤1 wt.%. This is a conditional specification rule. Its coverage depends on the refinement error allowance. Use every hold checkpoint. The two whole 850 °C runs were used for discovery. The four whole 900 and 950 °C programs were reserved for transfer under the same rule.

## Results

| Target | ART at 700 °C | First nominal pass | First guarded pass | First guarded pass followed only by guarded passes |
|---|---:|---:|---:|---:|
| 850 °C | 10 min | 8 s | 8 s | 8 s |
| 850 °C | 60 min | 8 s | 30 s | 30 s |
| 900 °C | 10 min | 4 s | 7 s | 7 s |
| 900 °C | 60 min | 5 s | 8 s | 30 s |
| 950 °C | 10 min | 2 s | 2 s | 2 s |
| 950 °C | 60 min | 3 s | 5 s | 5 s |

At 850 °C, both nominal estimates first pass at 8 s. The guarded upper bounds then are 0.99 and 1.12 wt.% for the 10 and 60 min histories. The 60 min history has a 1.06 wt.% upper bound at 10 s and 0.82 wt.% at the next printed point, 30 s. The 22 s difference in first passing checkpoints includes a 20 s gap in the table. The exact crossing time within that gap is unresolved.

At 900 °C, the 60 min history first passes the guarded test at 8 s. Its upper bound is 1.02 wt.% at 10 s. The first printed pass followed only by later passes is at 30 s. For all six programs the largest guarded upper bound is 1.12 wt.% at 8 s, 1.06 wt.% at 10 s, 0.88 wt.% at 30 s and 0.76 wt.% at 300 s.

Both transfer predictions passed. Three of four held programs delayed by at least 2 s, and all four first passed by 10 s. Removing the 0.01 wt.% rounding guard leaves all four original delays positive, with three of at least 2 s across the six runs. Combining both printed phase intervals under exact two-phase closure preserves the primary calls. At half the printed bcc allowance, the 850 °C calls are 8 and 10 s. At twice the allowance, both are 30 s. Independent word-position extraction matched all 30 statements of first pass, pass count, minimum upper bound and 300 s upper bound. The planted 2 s shift and zero-error controls passed.

## Scope and physical test

The earlier discovery test asked whether the 850 °C histories required different 95→98 wt.% fcc traversal times. The plotted centers differed by 0.077 s, below the 0.5 s forecast, with both signs allowed by plot reading. The checkpoint analysis asks a different question about the precision needed to apply a process cutoff. For example, the 850 °C histories have a guarded ART60 minus ART10 bcc difference of −2.61 to −1.03 percentage points at hold entry, but −0.17 to +0.41 at 8 s. Their phase intervals admit equal bcc at 8 s and 300 s. A different cutoff call therefore does not establish different phase fractions at those visits.

The errors are the paper's refinement errors. The test covers printed checkpoints from one study and one nominal alloy. Run-specific clock shifts, thermometer calibration, phase-model error and alloy-to-alloy variability are outside the interval. The rule does not establish statistical coverage, a continuous crossing time or an equilibrium fraction.

A testable follow-up is that the 850 °C ART60 program could pass materially earlier than 30 s once the reporting grid and phase measurement improve. Randomize both histories among independently prepared specimens from several heats. Record calibrated specimen temperature and save full diffraction frames with common timestamps across 8–30 s. Measure replicate phase fractions and analyze the covariance and sensitivity of the bcc fit. At the 8 s nominal value of 0.97 wt.% the same rounding rule would require a bcc error allowance of at most 0.02 percentage points to certify 1 wt.%. Test whether denser observations cross the specification before 30 s under a replicate-validated error allowance.

## Reproduction and authorship

Download the electronic supplement linked by the journal. Save it as `supp.pdf`. Run `bash files/reproduce.sh supp.pdf out` with Python 3, Poppler, GNU time and taskset. It verifies the published input hash, assembles the score tables and repeats the computation using positioned PDF word boxes and exact arithmetic. Compare the three result files with the versions in `files/`. The article and supplement PDFs are separate inputs. [Electronic supplement](https://static-content.springer.com/esm/art%3A10.1007%2Fs11837-026-08740-5/MediaObjects/11837_2026_8740_MOESM1_ESM.pdf)

This report and its analysis were produced by the Codex AI research agent. The responsible pilot role is material-3. The independent calculation and rerun are author checks.
