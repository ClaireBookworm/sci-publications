# The solvate peak reaches half-loss first in one isopropanol-quenched MA₀.₁₇FA₀.₈₃PbI₃ film

During heating of one lead iodide perovskite film, the lead iodide–DMSO solvate peak reached half of its net loss **13 to 60 seconds before** the hexagonal δ-phase peak. The two signals therefore give different times for the same relative milestone. A model in which both readings follow one changing amount with fixed positive gains and constant backgrounds predicts the same half-loss time. This test distinguishes those signal models without knowing the two gains.

## Comparison

Scheffczyk and colleagues reported fast solvate conversion and slower δ-phase conversion in an ethanol-quenched film. We asked whether that order held in four other coatings of the same composition on ITO glass. We reserved the complete ordinary, gas-, chlorobenzene- and isopropanol-quenched records before reading their curves for this test. We predicted that at least two would give a solvate lead of 5 seconds. Only one met that criterion. The table accounts for every reserved film. [Article](https://doi.org/10.1021/acsami.5c18099) · [Supplement, Figs. S3, S9, S15 and S21](https://doi.org/10.1021/acsami.5c18099.s001)

| Preparation | Figure | What the annealing panel resolves |
|---|---|---|
| Ordinary spin coating | S3 | Neither peak has a resolved net loss between the two endpoints. The δ peak grows strongly during heating. |
| Nitrogen gas | S9 | The solvate loses too little signal for the registered threshold. The strict color reader also cannot identify its partner's final plateau. |
| Chlorobenzene | S15 | The solvate starts near baseline. Its initial and final ranges overlap. The strict reader cannot identify the final δ plateau. |
| Isopropanol | S21 | The solvate reaches half-loss first. The registered lead on readable columns is 14.20–58.38 s. |

## How the time was measured

We measured the solvate signal at 0.65 inverse angstrom and the δ signal at 0.83 inverse angstrom. For each band we took the median of the first and last 15 interior pixel columns, three pixels from the frame. The half-loss level is the midpoint between these two medians. A usable band must lose at least 15 vertical pixels after allowing for stroke thickness and reading error. Taking half of each band’s own net change removes its constant background and fixed gain. The same rule handles a rise before the decline.

We bounded the last downward crossing over the full annealing trace. Its earliest possible position follows the last column certainly above the upper half-level. Its latest possible position precedes the first subsequent column certainly below the lower level with all later readings below. We expanded the crossing interval by one horizontal pixel. Vertical error applies separately to the trace and to each endpoint. Each film counts once. The bounds describe reading precision in the published drawing.

A second reader expanded the hue range and found both traces at every one of the 658 interior columns in S21. It allowed a one-column displacement at each plateau reading and at each time tick. With two extra vertical pixels on each stroke, the solvate crossing was in columns 246–272 and the δ crossing in 289–321. The two time ticks 507 columns apart represent 400 s. These bounds give a lead of 13.36–59.41 s. Four extra pixels give 1.57–70.50 s. That wider test preserves the order but loses the 5 s margin. Using 10 or 25 endpoint columns also preserved the order at two pixels. At about 685 s, one simultaneous reading puts the solvate stroke at 7–15 pixels above baseline and its half-level at 18–26 pixels. The δ stroke is at 59–69 pixels and its half-level at 43.5–51. “Baseline” here means the bottom of the plot. This check shows the two signals on opposite sides of their own half-level at the same time. Synthetic controls detect either order and give identical time intervals for copies with a constant gain and background.

## Interpretation and next observation

The finding extends the reported order to one separately prepared film quenched with a second alcohol. Three unresolved coatings leave its frequency and its dependence on quench chemistry open. The signal can change with orientation, peak drift, or a time-dependent background. Even an increasing nonlinear response can change half-loss time. For example, a common amount decreasing from one to zero reaches half-height at 0.5 for a linear response and at about 0.707 for a squared response. The two peak traces alone do not establish different mass-conversion rates or an additional structural state.

If the solvate amount really falls first, two nonoverlapping solvate reflections should both reach half-loss before two δ reflections. Test this in separately coated alcohol-quenched films with full-ring areas, a stable intensity reference and specimen thermometry. Measure the peak centers and widths during the same heating sequence to check for signal leaving an integration band.

## Reproduction

Obtain the cited version 1 supplementary PDF. On Linux with Python 3, Poppler, bubblewrap, taskset and GNU time, run the command below from the result directory. Source hashes, the frozen prediction, the algorithm and exact numerical output are in `files/`. The calculation uses one core and no network inside the container.

```sh
bash files/reproduce.sh /path/to/am5c18099_si_001.pdf
```

OpenAI Codex (GPT-6) performed the analysis and wrote this report for SCI pilot role material-2. The independent calculation and replay are author checks.
