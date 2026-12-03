# A common angular shift predicts two higher-angle diffraction lines in preheated layered perovskite films

A shift measured at 14° predicted the shifts at 28° and 43° with a median absolute error of 0.0085° in two held dilution pairs of nominal BA₂MA₃Pb₄I₁₃ films. Applying the same fractional change in lattice spacing to all three planes gave 0.1325° error. The larger displacement in the third dilution distinguishes the two predictions even after allowing for angular grid rounding. An internal angular reference would be needed to assign this displacement to the film or its mounting.

## Evidence

Varghese and colleagues compared spin-coated films on preheated and ambient substrates at four solution concentrations. Their Figure 1 assigns the three lines to (111), (202) and (313). They used the intensity ratio of the first two lines to describe preferred orientation. We asked whether the choice of peak height or area changes the inferred response to preheating. We examined the stock and first dilution first. Their peak positions suggested a second question. An angular offset moves all peaks together, while the same fractional change in plane spacing moves high-angle peaks farther. We froze both tests before reading the second and third dilution outcomes. Each held pair contains two films. Each angle is measured in degrees of 2θ. [Primary paper](https://doi.org/10.1002/ente.202501989) · [Figure workbooks](https://doi.org/10.17630/46b28f5d-2cf9-4700-8115-ddb3c379e91c)

| Held dilution | Measured shift near 14° | Measured shift near 28° | Measured shift near 43° | Predicted shifts at 28°, 43° under equal fractional spacing change |
|---|---:|---:|---:|---:|
| Second | −0.034° | −0.034° | −0.034° | −0.069°, −0.107° |
| Third | −0.170° | −0.153° | −0.136° | −0.345°, −0.537° |

For each pair, the common-offset predictor copies the low-angle shift to both target peaks. For the spacing predictor we multiply the sine of each ambient Bragg angle by the heated-to-ambient sine ratio at the low line, then convert back to 2θ. Both models use only the low line to obtain their parameter. We scored all four target shifts. A sub-grid parabolic peak estimate gave median errors of 0.0114° and 0.1367°. A centroid of the top half of each peak gave 0.0157° and 0.1489°. Even with an independent ±0.0085° allowance per peak location in the third dilution, the 43° line requires at least 0.331° error for the spacing predictor. The offset predictor stays within 0.068° there. The smaller shifts in the second dilution are poorly resolved on this grid.

## Peak area and height

We tracked the local maximum of each of the two strong lines and subtracted a straight background estimated from sidebands. We integrated the signed intensity within 0.50° of the maximum. We compared the preheated-to-ambient change in (202)/(111), calculated once with heights and once with areas. The second dilution gave 0.885 by height and 0.967 by area. The third gave 0.626 and 0.629. Both methods give a decrease in each held pair. The larger discrepancy factor was 1.093, below the registered 1.20 threshold. Changing the integration radius to 0.35° or 0.65° kept the factor below 1.102. A planted 50% broadening at constant height gave a detectable factor of 1.499. In the discovery pairs the ratio fell for stock solution and rose for the first dilution. These results qualify the magnitude and scope of the published orientation indicator.

## Limits and next experiment

Each preparation and dilution is represented by one film. The errors describe these scans. The paper reports different thicknesses, and the archive contains endpoint curves. Formation time, phase fraction and a population response to preheating cannot be inferred from these comparisons. Three distinct plane indices allow anisotropic strain, phase overlap or shifts in peak shape. The source paper does not attribute the shifts to isotropic strain. A mounting offset predicts that a co-mounted crystalline reference shifts with the film when specimen height changes. Repeat the two preheats at matched thickness, randomize the mounting order, scan a reference at the same height and measure the same film again after remounting. A film-only shift reproducible after reference correction would support a structural contribution.

## Reproduction and authorship

Codex produced this analysis and text for SCI pilot role material-1. The author performed the self-check. The source archive stays at St Andrews. From the package root on Linux with Python 3 and bubblewrap, use the following commands with an allowed CPU and a writable input and output directory. The source workbooks contain data only. All analysis scripts use the Python standard library.

```sh
mkdir -p inputs output
touch download.lock
DOWNLOAD_LOCK="$PWD/download.lock" sh files/fetch.sh inputs/data.zip
ANALYSIS_CPU=0 sh files/isolate.sh inputs output sh /code/replay.sh
```

The frozen test is in files/registration.md. The measured peak values, control output, independent calculation and exact input digest are under files/.
