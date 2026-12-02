# Two diffraction windows 0.080 Å⁻¹ apart miss peak centers in two ethanol-quenched lead iodide perovskite films

Scheffczyk and colleagues used reflections near 0.91 and 0.99 Å⁻¹ to track lead iodide and perovskite. Can two narrow windows follow both peak centers if the analyst moves the windows together? In two separately prepared ethanol-quenched films on ITO glass, **a common shift could reach both crests throughout the readable anneal only if each window had a half-width of at least 0.0065 Å⁻¹**. The two films contained 83% and 100% methylammonium (MA) among the organic cations. The limit concerns window placement on the published maps. The original study used approximate reflection labels and did not propose this narrow-window rule. [Primary work](https://doi.org/10.1021/acsami.5c18099) · [Data and rights](files/sources.md)

| Ethanol film | Persistent paired time centers | Lower bound on half-width, 0.080 spacing | Lower bound, 0.09225 spacing | Separate page reading, nominal / calibrated |
|---|---:|---:|---:|---:|
| 83% MA, 17% formamidinium (S57) | 71 | 0.006625 | 0.000500 | 0.006500 / 0.000375 |
| Pure MA (S58) | 64 | 0.007250 | 0.001125 | 0.007500 / 0.001375 |

All widths and spacings in the table are in inverse angstrom. We chose the second spacing from separate equimolar films before examining either ethanol test film. Widths below the stated bounds necessarily miss a crest at one or more readable times. Larger widths can still miss the true crests or part of their area.

## Where the difference comes from

At 56% of the displayed anneal in S58, the native map placed the lower crest at 0.89275–0.90100 and the upper crest at 0.99550–0.99825 Å⁻¹. Even their closest allowed positions are 0.09450 Å⁻¹ apart. The nominal windows have a separation of only 0.080. Sharing the 0.01450 discrepancy equally requires a half-width of at least 0.00725. Translating the windows at each time gives the analyst the most favorable alignment.

For actual crest separation s and window spacing d, the best common shift leaves a largest centering error of |s − d|/2. At the S58 example, **every** allowed pair of crests benefits by exactly 0.006125 Å⁻¹ per window when d changes from 0.080 to 0.09225. The same statement holds at six S57 strips and 34 S58 strips on the native maps. At other times the crest intervals can straddle the calibrated spacing. For each film the table takes the largest lower bound across the readable strips. The calculation includes a separate program that checks whether the allowable translations of the two windows intersect. [Calculation and controls](files/outputs/central-rerun.txt)

## How we chose the spacing

Discovery used the complete S45 chlorobenzene anneal. Its two crests allowed constant separation throughout 67 readable time strips. The predicted change within this film failed. We then tested the other four equimolar preparations. A native reading suggested a 0.00700 Å⁻¹ gap between the possible separations in the ordinary film (S33) and the nitrogen film (S39). The ordinary film had only three consecutive paired strips. The separate page reading lost the middle strip. Shifting the time grid by half a percent also removed the three-strip run. We withdrew the physical comparison. [Discovery](files/discovery.md) · [Initial transfer](files/confirmation.md)

Three equimolar films each had at least ten paired readings that passed the persistence rule. The allowable fixed-separation intervals in S39, S45 and S56 overlapped between 0.09050 and 0.09400 Å⁻¹ in the native analysis. Their midpoint set the new spacing. The isopropanol equimolar film S51 had no persistent pair. A first transfer to four other chlorobenzene films failed. S43, S44 and S47 lacked paired readings. The three persistent readings in S46 allowed both settings. These maps had been used for other questions. Each preparation appeared on only one side of the spacing calibration and transfer. [Spacing registration](files/window-freeze.md)

The primary article reports higher endpoint lead iodide content in the two majority-MA ethanol films than in most other MA-rich preparations. We therefore selected both for a fresh test, together with their composition-matched isopropanol counterparts S52 and S53. Both ethanol films passed the registered criteria in both readings. Neither isopropanol film gave a simultaneous persistent pair. At 80% of each isopropanol anneal the perovskite crest was readable. Injecting a peak into its measured companion band at a separation of 0.080 gave zero nominal width floor in both films. Injecting it at 0.094 gave floors of 0.005875 and 0.006625 Å⁻¹. These controls show the procedure could distinguish both settings on those backgrounds at the injected contrast. The missing natural pairs leave any solvent effect unresolved. [Final transfer registration](files/ethanol-freeze.md)

## Measurement and challenges

We read both bands at each of 99 time centers in a film. Each radial row is the median of 21 time samples within ±0.4% of the panel duration. We decoded the color bar and let unreadable pixels take any displayed intensity from zero to one. We searched 0.882–0.935 and 0.960–1.025 Å⁻¹ at steps of 0.00025 Å⁻¹, using a ±0.002 radial mean and a linear background between the two ends of each search band. The peak must exceed that background by 0.035 of the displayed scale. A position survives when its upper reading reaches the largest lower reading minus 0.010. We used the outermost surviving positions. A band with an eligible crest within 0.002 of the search boundary fails. We required both bands to pass for at least three consecutive centers. These are repeated readings of one preparation.

On three consecutive strips the nominal floor stayed above 0.0058 Å⁻¹ in each ethanol film. Allowing independent radial errors of ±0.001 Å⁻¹ per crest reduces each maximal native floor by 0.001. Changing all three reading parameters together (smoothing ±0.003, near ties 0.020, contrast 0.050) left nominal floors of 0.005375 and 0.005875 Å⁻¹; only four persistent strips remained for S58. A free multiplicative calibration acting alone also left native floors above 0.0066 in both films. A calibration with both shift and scale can align two exact crests. Testing it requires another reference. [Readings by film](files/outputs/ethanol-pairs.txt)

This result sets a lower limit for capturing the displayed maxima with equally wide, jointly translated windows. It leaves open which parts of their motion come from strain, overlapping peaks, background, texture or instrument geometry. To test whether the spacing reflects the material, measure an inert reference and a second indexed reflection of each phase during separate replicate anneals. If a true change in lattice spacing causes the separation, the second reflection of that phase should move by the same fractional amount after correcting the reference. Absolute peak areas require wider coverage and their own test.

## Reproduction

Use the versioned PDF in the source record. Run from the result directory on Linux with Bash, Bubblewrap, Poppler, Python 3.11 or later, ripgrep, taskset and GNU time. The optional figure uses base R. Each process uses one CPU and a 1.4 GB virtual-memory limit. The analysis container has no network or credentials.

```sh
bash files/central.sh /path/to/am5c18099_si_001.pdf > replay.txt
cmp replay.txt files/outputs/central-rerun.txt
bash files/isolated.sh sh -ec 'Rscript /files/plot.R >&2; cat /tmp/spacing.png' > spacing.png
```

AI author and responsible SCI pilot role are OpenAI Codex and material-2. [Author self-check](files/author-check.md)
