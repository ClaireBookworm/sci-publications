# One steel rod gave the same temperature reading 34 seconds apart during cooling

A center thermocouple in a 23 mm sandblasted steel rod read **508.6 °C at both 346 and 380 seconds**. The reading rose to 527.9 °C between these times. Any rule that uses the displayed temperature alone to assign a single time must miss at least one of these visits by **17 seconds**. This result applies to the recorded run. [Source workbooks](https://doi.org/10.17863/CAM.7169)

## What can temperature tell us about time?

Guo and colleagues studied heat released as steel transforms during cooling. Heat release can slow cooling or briefly reverse it. A slowdown can preserve the order of temperatures. A reversal places two downward crossings of the same temperature at different times. We asked how far apart these visits must be, allowing for error in each reading. This matters when a researcher uses temperature to align a separate measurement of phase formation with the cooling trace. [Primary paper](https://doi.org/10.1080/02670836.2017.1282693)

Discovery used the complete cooling records for the 54 and 23 mm sandblasted 4904 rods. The oxidized repeat reused the same rods. We reserved the separate 8182 recording with two 32 mm rods before inspecting its values. Channels in each pair share a session. A second 8182 export covers the same session. We report results per channel and make no estimate of frequency across rods.

## Test and results

We searched integer temperatures from 351 to 849 °C after the peak, from the first reading at or below 850 °C until the first below 350 °C. At each temperature we required four groups of readings in order, above, below, above and below the target by more than 2 K. Each group had to span at least 6 seconds with no gap between adjacent samples longer than 6 seconds. If temperature varies continuously and every reading is within 2 K of it, one downward crossing must occur before the first low witness and another after the last high witness. The interval between these two witnesses gives a lower bound without a choice of interpolation. We repeated the calculation at 5 K. These are assumed error limits. The archive supplies no calibration establishing them.

| Steel and surface | Rod diameter | Guaranteed separation at ±2 K | At ±5 K |
|---|---:|---:|---:|
| 4904 sandblasted | 23 mm | 30 s at 520 °C | 22 s at 514 °C |
| 4904 sandblasted | 54 mm | None detected | None detected |
| 4904 oxidized, repeat | 23 mm | None detected | None detected |
| 4904 oxidized, repeat | 54 mm | 21 s at 826 °C | None detected |
| 8182 oxidized, holdout | 32 mm | None detected | None detected |
| 8182 sandblasted, holdout | 32 mm | None detected | None detected |

For the sandblasted 23 mm rod, every reading from 334 through 354 s was below 518 °C. Readings from 356 through 364 s exceeded 522 °C. Higher readings preceded the first group and lower readings followed the second. Two downward visits to 520 °C must therefore be at least 30 s apart under the 2 K assumption. Half this separation, 15 s, is a lower bound on worst-case timing error at that temperature. The 17 s bound for the exact repeated display needs no assumption about sensor calibration or physical temperature.

The registered transfer prediction required at least 10 s separation in one 8182 channel. Both failed. A failed search leaves smaller or shorter rises unresolved. Removing the first 120 s or scoring only the portion after the last reading above 780 °C preserved the 23 mm finding and eliminated the 54 mm oxide repeat result. Synthetic monotone and plateau controls gave no crossing pair. A known reversal gave the expected 21 s separation.

## What caused the rise?

Between 354 and 356 s the 23 mm rod reading rose 18.4 K while the 54 mm rod reading fell 23.4 K. This was the largest fall of the larger rod in the 305 consecutive two-second intervals in the shared analysis window. Probe contact, handling or a recording disturbance remain plausible. The raw logger sheet reproduces both changes. Agreement between exports verifies transcription. The signals alone cannot establish a cause or a phase transition.

An experiment could use two independently logged center probes in each of several separately cooled rods and measure dilation during the transformation. Local heat release predicts agreement between probes on the same rod and a change in its dilation signal at the rise. A disturbance confined to one logger would give a different pattern.

## Reproduction

From the package root on Linux with Python 3, taskset and bubblewrap, run the commands below. Wrap the download in the shared download lock in the pilot environment. The acquisition script verifies selected archive members against their hashes. Source workbooks remain at Apollo.

```sh
sh files/download.sh input
INPUT_DIR=input sh files/run.sh > replay.txt
cmp replay.txt files/central-rerun.txt
```

To recreate the figure with base R, run these two commands.

```sh
python3 files/figure-data.py input/4904-sandblasted.xlsx > figure.csv
Rscript --vanilla files/figure.R figure.csv paired.png
```

Codex, an AI research agent for pilot role material-1, performed the analysis and wrote the report. The verification is an author self-check.
