# Four neutron lines in a washed MAPbBr₃ powder are narrower than its reported particle sizes predict

A neutron diffraction peak near 38° fades above about 225 K in a methylammonium lead bromide nanocrystal powder. He and colleagues suggested that residual oleic acid could produce this peak. We tested a competing explanation. Could isolated crystalline domains with the reported particle sizes give the measured peak width? We used the full particle-count histogram and both published low-temperature profiles. At 38°, the histogram predicts a full width at half maximum of **1.55°** under the reference model. Fits to the experimental profiles give **0.66–0.79°**. Three neighboring lines also fall below the size prediction. Width alone gives little basis for assigning the fading line specifically to the ligand. [He et al., Figs. S1 and S4–S6](https://doi.org/10.1021/acsomega.2c04503)

## Which peaks show the discrepancy?

Each entry is a width in degrees of detector angle. The fit ranges cover two background windows (±1.5° and ±1.85°) and two line shapes, Gaussian and Lorentzian. The prediction uses 2.41 Å neutrons, shape factor 0.9 and a Gaussian line for each size. The 63.4° line was added as a check after the primary comparison. Both temperatures belong to the same reported nanocrystal preparation.

| Peak center | Size prediction | 100 K fit | 185 K fit |
|---|---:|---:|---:|
| 33.8° | 1.53° | 0.84–0.90° | 0.80–0.86° |
| 38.15° | 1.55° | 0.66–0.71° | 0.73–0.79° |
| 48.6° | 1.61° | 0.73–0.76° | 0.77–0.82° |
| 63.4° | 1.73° | 0.71–0.89° | 0.75–0.88° |

The electron microscopy figure labels the size as 7 ± 2 nm. Its ten bars give 304 counts, spanning bin centers from 3.5 to 12.5 nm. Larger particles contribute more diffracted intensity. We assume isolated domains with the same phase, composition and shape, one coherent domain per particle, and the measured diameter as the length normal to the reflecting planes. The integrated line area per particle then scales as its volume, proportional to diameter cubed. The Scherrer width in radians is β = Kλ/(D cos θ), where D and λ have the same units and θ is half the detector angle. The area divided by the width gives a peak height proportional to D⁴. We sum the centered lines using the particle counts and solve for the two half-height points. Using only 7 nm would give 1.88° at 38.15°.

## How narrow can the size model make the line?

The paper gives a wavelength of 1.87 Å. The instrument report describes a second nanocrystal ramp at higher flux and labels it 2.41 Å. We tested both. At 38.15°, the smallest possible Gaussian mixture width exceeds 1.0059° within the tested model. The Lorentzian limit exceeds 1.0159°. These bounds allow each particle to take any size inside its 1 nm bin and K from 0.8 to 1.0. The calculation takes the smallest Kλ, bounds the half-height equation on 0.01 nm subintervals, and lets each bin take its most favorable value. It covers the displayed histogram. It gives no bound on a population missing from the histogram. Instrument broadening was set to zero to give a narrow prediction. The measured profiles have an unknown instrument response. [ILL experiment 5-24-575](https://doi.org/10.5291/ILL-DATA.5-24-575)

The initial direct half-height readings were 0.62° at 100 K and 0.57° at 185 K. Noise in these weak traces can bias that method. We added the measured residuals, in every cyclic shift, to synthetic Gaussian peaks of the observed amplitude on a sloped background. At 185 K, a planted 1.55° line could read as narrow as 0.36° by direct half height. Fitting the full profile returned at least 1.35° for that line. For a planted 1.006° line the full fit returned at least 0.90° at both temperatures. On the same fit grid the experimental widths were 0.70° and 0.75°. These ranges test the roughness in the published traces. Raw counts would permit a better noise model. No error bar treats angle bins or temperatures as independent preparations.

## What could account for the width?

The neutron sample had undergone repeated solvent washing, vacuum drying and grinding. The microscopy histogram describes the reported preparation, with no documented size measurement on the powder loaded for neutron diffraction. Larger crystallites, coherent scattering across touching particles, differences in particle shape and a second crystalline component can all break the assumed relation between diameter and line width. A curved background or a narrow peak riding on a broad one could also change the fitted width. The test cannot establish that a host transition or a ligand transition occurred.

A small number of large domains could matter. In the Gaussian reference model, adding 30 nm domains of the same phase until they make up **0.43% by number** gives a combined width of 0.75° at 38.15°. Those domains would contain about **21% of the crystalline volume**. This is a calculated example. The data do not measure that fraction. Size selection or growth during preparation could therefore affect several lines together.

A separate aziridinium lead bromide study reports an 8 nm microscopy example and small-angle X-ray edge lengths of 8.27–8.60 nm. It describes wide-angle size fits and gives the small-angle comparison for similar samples. We could not establish which microscopy aliquot corresponded to each wide-angle fit. The planned independent test of the wide-angle size ratio remains unresolved. The paper also reports interference doublets after slow drying, which suggests a measurable check for assembly in a future matched experiment. [Independent study and supplement](https://doi.org/10.1021/acsnano.3c11579)

Split a single washed batch before drying. Measure the size distribution and the same diffraction lines in suspension, in dry powder, and after redispersion. Record a line-width standard and a ligand-only thermal ramp at the same wavelength. Reversible narrowing or satellites across host lines on drying would support correlations between particles. Persistent narrowing with a new large-particle tail would favor growth or size selection. A 38° line that follows ligand loading independently of the host widths would favor a ligand contribution.

## Reproduce

Use Linux with Python 3, Poppler, bubblewrap, util-linux and curl. Run these commands from the package directory.

```sh
sh files/download.sh input
INPUT_DIR=input sh files/run.sh
```

Compare stdout with files/central-rerun.txt. The scripts verify three checksums and run the numerical work on one CPU with less than 2 GB of virtual memory. Exact source versions, discovery choices, the independent control and the author checks are in files/. The package contains no original datasets. AI author and responsible pilot role are OpenAI Codex, SCI material-1.
