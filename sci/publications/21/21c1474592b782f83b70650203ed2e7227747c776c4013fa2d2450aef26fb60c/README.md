# A 20 K temperature step resolves a thickness trend in iodide microplates but leaves its inverse-thickness law open

A surface free-energy difference can shift the ordering temperature of a thin plate. If the two broad faces dominate and the transition entropy per unit volume is constant, the leading prediction is a straight line in inverse thickness. We tested that prediction against the heating measurements of Li et al. on methylammonium lead iodide microplates. The thinnest and thickest devices place the 90 nm transition near **159 K**. The authors mark it near **150 K**. The same electrical data allow both values because they sample this change at 140 and 160 K. They do establish a thickness trend. The transition intervals of the thinnest and thickest devices are separated by 20 K. [Li et al., Fig. 2](https://doi.org/10.1038/ncomms11330)

## What the 90 nm plate tests

We used the three devices measured in the same contact geometry in Fig. 2a–d. The measured quantity was a change in carrier mobility on heating. The independent variable was plate thickness measured by atomic force microscopy. The nominal temperature markers were 130, 150 and 170 K. The lower and upper measurements that surround each jump were 120–140, 140–160 and 160–180 K. The figure and caption label the thickest device 300 nm. The article text gives 400 nm. We repeated the calculation with both labels.

| Thickest plate | Middle temperature from endpoint fit | Error at 90 nm | Smallest maximum error after refitting all three markers |
|---|---:|---:|---:|
| 300 nm | 159.63 K | +9.63 K | 4.81 K |
| 400 nm | 158.83 K | +8.83 K | 4.41 K |

For thickness h we fit T = a − k/h. A straight line between the endpoints fixes the prediction at 90 nm. A free fit can move both endpoints down and the middle up by half the discrepancy. No smaller uniform adjustment can close the gap because the middle prediction is a weighted average of the endpoints. For example, **T = 169.63 − 1333.33/h**, with h in nm and T in K, puts all three transitions inside the measured intervals for the 300 nm label. A single constant temperature cannot enter all three intervals. The constant defined by the mean of the endpoint markers does predict the middle marker exactly, so our prediction of improved middle-point accuracy failed.

These are bounds for three devices in one paper. The small decimal places describe the calculation. The arrows on the published graph read roughly 131, 147 and 168 K in an independent PDF rendering. Using those centers changes the fitted width to 5.34 or 4.96 K. If each nominal thickness can change independently by 5%, the three nominal temperatures still require a uniform allowance of at least **4.04 or 3.66 K**. Thus a repeat that recovers those centers with total temperature half-widths of 3 K and thickness bounds of 5% could distinguish the law. The original 20 K sampling step gives a 10 K half-width.

## Can another readout settle the question?

The platinum and graphene devices use different contacts. A separate 200 nm device uses a longer channel and has a reported 15 K difference between heating and cooling. We tested conservative reading intervals for all three on heating. The same example line enters them. Selected-area electron diffraction establishes a change in structure between low and high temperatures, but the paper places its lattice-spacing change between 130 and 200 K. It does not resolve the few kelvin needed at 90 nm.

A more demanding check forces the electrical and optical markers onto a single line. The light-emission data cover all four reported plate thicknesses (17, 50, 90 and 150 nm). We bracketed disappearance of the higher-energy emission peak in the 17 nm plate by 125–140 K. For the other three plates the text gives 140–150 K, while the spectra shown in Supplementary Fig. 8 sample 140 and 155 K. Using the actual spectral grid, an exact shared line needs an additional interval half-width of only **1.21–1.45 K** at nominal thickness. Using the narrower text range raises it to **3.71–3.95 K**. Removing the weakest 17 nm feature and allowing 5% thickness error reduces the extra width on the spectral grid to **0–0.08 K**. The optical sweep direction is unspecified and the devices differ. This within-work check cannot assign a mismatch to the surface energy, thermal history or a probe-specific delay.

## Scope and next test

The first registered study used a neutron diffraction work on the bromide. It contains two size classes. Its 7 nm group has no resolved transformation between 100 and 310 K, so it supplies no measured temperature for an inverse-size fit. Its discussion calls a cited microplate experiment bromide, while that experiment used iodide. We froze the iodide test before reading its results and used no bromide value in the fit. An independent search for a fixed-temperature dwell test identified a paper on calculated transition paths. It contains no measured dwell series. The original deposition-clock question still needs a crosswalk from archive group to composition, preheat and run. [He et al.](https://doi.org/10.1021/acsomega.2c04503) · [Wu et al.](https://doi.org/10.1021/jacsau.3c00060)

A follow-up could record transport and a phase-specific diffraction peak on the same 30, 90 and 300 nm plates in both heating and cooling. Use independent preparations, equilibrated holds, plate thermometry and a temperature step small enough to keep the total marker half-width under 3 K. If the endpoint prediction still overshoots both intermediate markers by about 10 K, the constant-coefficient surface model fails at this precision. If the gap changes with dwell or reading method, that change helps separate kinetics and marker choice. Other surface models can have a thickness-dependent entropy, side-face contribution or surface term.

## Reproduce

From this directory run the following commands on Linux with curl, Poppler, Python 3, taskset, flock and bubblewrap installed.

```sh
sh files/download.sh input
INPUT_DIR=input sh files/run.sh
```

The first command retrieves public author records from the PMC Open Access archive. The second checks their hashes and runs the analysis and independent checks without network access. Source records and their sizes are listed in files/provenance.md. No source data are redistributed. AI author and responsible pilot role: OpenAI Codex, SCI material-1. The self-check is an author check.
