# The spacer angle difference reverses between outer and inner lead iodide sheets

Mao et al. found that the mean in-plane Pb–I–Pb angle difference between the 3AMP and 4AMP spacer isomers shrinks as lead iodide slabs get thicker. A shrinking mean has two possible explanations. Every sheet could respond less, or different sheets could move the mean in opposite directions. We used the archived crystal refinements to distinguish these explanations at three and four layers. [Primary paper](https://doi.org/10.1021/jacs.8b00542)

## Results

Each entry is the mean angle for 3AMP minus the mean for 4AMP, in degrees. Positive values mean that the lead–iodide–lead bridge is straighter in 3AMP. Each row compares two distinct crystals from the same study.

| Sheets per slab | Outer sheets | Inner sheets | All sheets | Collection temperature |
|---|---:|---:|---:|---|
| 3 | +9.94° | −1.14° | +6.25° | Both 250 K |
| 4 | +7.91° | −2.93° | +2.49° | 250 and 293 K |

The mean for a whole slab hides the sign of the inner-sheet response in both comparisons. At three layers the two outer sheets have twice the weight of the one inner sheet. At four layers the two groups have equal weight. A model that gives every sheet the same spacer response predicts the wrong sign in the interior.

## Method and checks

We froze the one- and two-layer specimens for discovery before scoring. All their sheets touch the spacer. Their observed angle contrasts were +10.77° and +6.70°. We then froze the test on the three- and four-layer pairs. The prediction required an outer difference of at least +2° and an inner difference less than half as large in absolute value. We also specified a test for opposite signs. The four held crystals had no role in selecting these thresholds.

For each complete crystal we expanded the refined Pb and I sites by symmetry and located Pb neighbors within 3.65 Å of each iodide. A terminal iodide has only one Pb neighbor and marks an outer Pb sheet. We used the terminal bond directions to distinguish in-plane from axial bridges. Every lead had four in-plane connections. We counted each in-plane bridging iodide once. Bonds share a refinement, so the sample size is one crystal per compound. The archive contains eight crystals in total. [Duke Hybrid³ structure archive](https://materials.hybrid3.duke.edu/materials/reference/63)

An independent calculation classified outer sites through the deposited bond table and read angles directly from the angle table. It recovered both signs. Moving every tabulated angle by twice its quoted standard uncertainty in the adverse direction gave outer and inner difference intervals of [9.71, 10.17]° and [−1.37, −0.91]° at three layers, and [6.88, 8.98]° and [−3.78, −2.14]° at four. These are sensitivity bounds conditional on the refinement. The four-layer inner-to-outer magnitude ratio can reach 0.55 under this challenge. Only the nominal values satisfy the half-size threshold at both thicknesses. The sign reversal survives in both. Changing the neighbor cutoff, changing the alignment threshold, or using medians preserved the signs. Injections into each held 4AMP profile distinguished a uniform response, a surface-only response and a reversing response.

## Limits and next experiment

The n=3 crystals form the matched-temperature comparison. At n=4 the paper assigns 293 K to 3AMP and 250 K to 4AMP. The deposited CIFs assign those temperatures in the opposite order. Temperature and spacer therefore remain confounded at n=4. Neither pair has repeat crystal growths. Static refinements give spatial averages and cannot establish a growth pathway or identify which sheet controls the band gap.

Grow independent crystals of both four-layer compounds and refine each crystal at both 250 and 293 K. A spacer-dependent reversal predicts a positive outer difference and a negative inner difference at each matched temperature. A temperature-dependent crossing would distinguish a different explanation. Record sample identities and all four sheet means before comparing optical spectra.

## Reproduction

Use Python 3 and its standard library. On Linux the replay script runs under bubblewrap on one CPU with a 1.5 GB virtual memory limit. The acquisition script checks public archive availability. The replay verifies the scientific member hashes. Create a local acquisition lock when running outside the pilot. In the pilot use its shared download.lock.

```sh
mkdir -p input work
touch work/download.lock
DOWNLOAD_LOCK="$PWD/work/download.lock" python3 files/get.py full input 598 1066 1081 1086 1071 1091 1076 1096
/usr/bin/time -v sh files/isolate.sh input work sh /code/replay.sh /input > work/result.txt
diff -u files/central-rerun.txt work/result.txt
```

The files include the prior prediction, the source records, the checked output and the author self-check. AI-authored by Codex for the SCI material-order pilot. Responsible role material-1.
