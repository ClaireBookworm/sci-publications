# An optical gap of 2.2735 eV separates two sampled pressure bands in methylammonium lead bromide

An absorption measurement can distinguish the low and high loads sampled in two pressure studies of methylammonium lead bromide (MAPbBr₃). The comparison uses pressures at or below 0.65 GPa and at or above 1.05 GPa. A cutoff of 2.2735 eV, set using two compressions in silicone oil, separates the plotted measurements in an independent study that used KBr for optical measurements. That study has just one high-band measurement, at 1.5 GPa.

| Complete optical compression | Low / high points at nominal pressures | Highest low-band gap (eV) | Lowest high-band gap (eV) | Extra symmetric energy error allowed at fixed cutoff (meV) |
|---|---:|---:|---:|---:|
| Liang experiment 1 | 2 / 8 | 2.2616 | 2.2949 | 8.3 |
| Liang experiment 2 | 2 / 8 | 2.2606 | 2.2854 | 8.3 |
| Kong, independent work | 4 / 1 | 2.2576 | 2.3136 | 12.9 |

The last column already allows a two-pixel error in each marker center and each calibration tick. The numbers are limiting values. Use an error smaller than the limit for strict separation. They describe readings from published figures. Errors in the original spectral fits and between-instrument calibration remain unknown.

## Test and result

The initial prediction was that two pressures at least 1 GPa apart on opposite sides of the first ordering transition would yield gaps within 20 meV. The published decrease followed by an increase made this plausible. We fixed the pressure bands, required separation and reading-error test before viewing either compression. The best pairs in the two Liang experiments differed by 33.4 and 59.3 meV at their nominal centers. With adverse two-pixel reading errors the best guaranteed differences were at most 37.6 and 63.8 meV, respectively. Neither run met the predicted bound. This comparison uses measured points. A gap value between adjacent measurements could still recur.

After that failure, we specified a second test. We set the cutoff at the midpoint between the highest low-band reading and the lowest high-band reading over both Liang runs. We fixed this rule and the independent Kong work before inspecting its optical results. Both Liang runs were already visible when we chose this rule. In Kong, the separation has the predicted sign and exceeds the specified ±10 meV error at the fixed cutoff. The same ±10 meV condition fails for the two training runs once reading errors are included. A four-pixel sensitivity check reduces the allowable extra errors to 4.7 meV for Liang and 9.9 meV for Kong.

The cutoff also gives a concrete failure case for using optical energy to assign structure. At 0.90 GPa, inside the omitted interval, Kong reports about 2.232 eV. Even with the two-pixel allowance and an extra 10 meV this point falls on the low-gap side. Kong's separate diffraction experiment places the transition to the tilted cubic structure near 0.5 GPa. The diffraction and optical measurements used different pressure media. The structure of the crystal in the optical cell at 0.90 GPa remains unverified. Use the cutoff only for the observed outer pressure bands. It supplies neither a unique pressure nor a phase boundary.

## Calculation and controls

We read solid compression markers from the complete optical curves and excluded hollow decompression markers. A possible symbol hidden by the dashed boundary near 0.75 GPa in Liang has no separable center. Its location is below the largest low-band gap and inside the omitted interval at the nominal calibration. The analysis maps pixel position linearly between labeled ticks. For the original pair test, pressure membership and separation must hold at every allowed reading. For the cutoff test, we include a point if any allowed pressure puts it in a band. Tick errors are shared between points in the same panel when we calculate their difference. Bounds on pressure and energy are deterministic. Points within a loading share a specimen.

A separate calculation from extrema reproduced all three limits. Color selection independently located the five marker centers most relevant to the cutoff and its middle-band challenge within 0.63 vertical pixels of the manual readings. The controls use known 10 and 100 meV splits, a reversed ordering, a permitted adverse calibration shift, and deletion of the only high-band observation in Kong. That deletion removes the independent high-band test.

A physical test would acquire diffraction and absorption in the same pressure cell through 0.6–1.2 GPa on several independently loaded crystals. A tilted-phase reflection appearing while the gap remains below 2.2735 eV would show directly that structural onset can precede the optical threshold. The largest untested interval in the Kong optical series is between about 0.90 and 1.50 GPa.

## Reproduction

From this directory, run the following with Python 3. The script uses the deposited marker readings and prints the main result, both failures and sensitivity checks.

```sh
sh files/central.sh
```

Compare the output with files/central-rerun.txt. Source versions, reading commands, and experiment units are in files/sources.md. The initial plan, transfer plan and challenge plan are included. AI author OpenAI Codex, GPT-6. Responsible pilot role material-1. The self-check is an author check.
