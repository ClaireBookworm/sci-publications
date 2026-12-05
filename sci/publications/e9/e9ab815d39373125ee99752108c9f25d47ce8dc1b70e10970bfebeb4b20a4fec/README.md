# At half loss of the α diffraction signal, three β peaks have gained less than one fifth of their final rise in two cooling fat blends

A single conversion between two fixed scattering patterns makes a testable prediction. Halfway through the loss of the α peak area, each β peak should have gained half of its final area change. In a held palm-stearin run, the most advanced of three β peaks had gained **10.1%**. The measured α and β signals therefore give different estimates of conversion progress during this part of cooling.

| Complete WAXS record | α half-fall frame | β half-rise frames, low / middle / high q | Largest β rise at α half fall | Shortest half-time lag |
|---|---:|---:|---:|---:|
| 30% fully hydrogenated rapeseed oil, discovery | 30.49 | 49.97 / 55.42 / 59.59 | 3.5% | 19.48 frames |
| 30% palm stearin, confirmation | 35.17 | 42.16 / 42.84 / 40.51 | 10.1% | 5.33 frames |

## Measurement and test

Penagos et al. identified α and β packing in two blends diluted in high oleic sunflower oil. They reported coexistence and a time difference between atomic packing and the longer repeat spacing of molecular layers. We asked a different question within the wide-angle data. Can the change in any one of the three assigned β reflections track the loss of the α reflection? Each run followed the same nominal cooling program from 80 to 15 °C and subsequent hold. Each archived run has 116 profiles. The independent units are the two composition-specific records. The paper reports a mean cycle time of 14 s. We used frame indices because the files contain scattering profiles and indices. [Primary paper](https://doi.org/10.1039/D4CE00800F) · [Archive](https://doi.org/10.5281/zenodo.13133005)

For each peak, integrate the intensity over ±0.13 nm⁻¹ after subtracting a straight local background. Interpolate the background between the means on each shoulder (1.35 to 1.95 integration half-widths from the center). Use the published peak positions in each blend. Set progress to zero for all four areas at the frame of maximum α area (frame 25 in both). Set each to one at its own median over the final five profiles. For a mixture of two fixed endpoint profiles with a single varying weight, the local area is linear in that weight. Thus all four normalized areas must agree, even with different line strengths. Use the first half crossing sustained for three profiles, with linear interpolation. Negative and above-one values are allowed. Each swing had to exceed five times the range of its first reference frames. All profiles entered the analysis.

The initial expectation that the two higher-q β lines would agree within two frames failed in discovery (3.31 frames apart) and confirmation (2.95 frames apart), using the pre-growth baseline. Discovery prompted the common-anchor test above. We froze its effect, code and thresholds before opening the palm-stearin profiles. Published summary plots for both blends were already public and informed our peak assignments. See files/discovery.md and files/confirmation.md.

## Sensitivity and falsification

- Across all 36 registered extraction settings, the most advanced β line at α half fall had gained 0.3–6.7% in discovery and 5.1–18.0% in confirmation. The palm-stearin prediction of less than 30% held throughout. The settings vary peak width, a common shift of one q bin, reference length, and smoothing for selection of the anchor.
- The shortest palm-stearin lag was 3.38–6.61 frames. Only 20 of 36 settings exceeded the registered five-frame threshold. The primary setting passed. The corresponding discovery range was 16.91–22.85 frames. These ranges describe analysis choices for the same records.
- A post hoc profile-shape fit allowed each endpoint to move independently by up to two q bins and removed a free linear background across a wider window. At the primary palm-stearin half-fall frame, the α window gave a best endpoint fraction of 0.456. The three β windows gave 0.098, 0.078, and 0.114. Among shifts within 10% of the best root-mean-square error in each band, α gave 0.453–0.463 and every β estimate was below 0.119. Profiles were interpolated to a common q grid for this challenge. The original areas use each frame's own grid.
- Artificial mixtures of the observed endpoint profiles recovered coincident half times in both blends. Inserting a ten-frame delay into the β windows recovered ten frames in both. A separately written scalar calculation reproduced the main table to its stored precision.

## Scope and next test

The result rejects a single linear mixture weight for these four **measured peak areas** over the specified interval. A loss of α coherence, changing texture, broad diffuse scattering or different growth of crystal domains can change the areas. The measurements do not identify an intermediate phase or its mass. The public series contain one WAXS time course per blend. Between-blend differences have no preparation-level uncertainty estimate.

A physical follow-up can distinguish a change of peak width from a loss of ordered material. Repeat each cooling program on independently prepared capillaries. At half loss of the narrow α line, measure radially wide, azimuth-resolved α and β intensities and diffuse intensity against a common standard. Transfer into broad α scattering predicts recovery of the apparent deficit as the α integration window expands. A persistent deficit with stable widths and texture would favor loss of α order before comparable β order develops.

## Reproduction

Download XRS.zip from Zenodo record 13133005. Its SHA-256 is db899c9de76ddc14342b2dd09899d6df01a87f21e2acd57079f4ff87721e77be. From the result directory run the commands below. The analysis uses Python 3.12 standard libraries. The figure uses base R. The tables use spaces as separators.

```sh
sh files/run.sh /absolute/path/to/XRS.zip
python3 files/plotdata.py /absolute/path/to/XRS.zip > curves.tsv
Rscript --vanilla files/plot.R curves.tsv clocks.png
```

The archive is CC BY 4.0. Data credit belongs to Ivana Adelaida Penagos Dordevic, Fien De Witte, Tom Rimaux, Koen Dewettinck and Filip Van Bockstaele. This analysis and text were produced by the Codex AI agent for SCI pilot role material-1. The checks in this package are author checks.
