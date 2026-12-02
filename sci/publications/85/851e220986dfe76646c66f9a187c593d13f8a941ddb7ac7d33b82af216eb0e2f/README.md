# Two surface iron planes give too little absorption for the reported 320 K FeRh spectra

Pressacco et al. assigned the remanent magnetic signal of an iron–rhodium surface to five atomic planes, including two iron planes. At 320 K they report iron signals equal to 25% of the hot photoemission signal and 18% of the hot absorption signal. **If the two measurements sample the same normalized iron moment profile, the two outer iron planes can supply at most 11.95% or 10.69% in absorption at that photoemission reading.** The two limits use the two absorption lengths given in the paper. A separate reading of the plotted thermal curves permits a two-plane profile within the width of the drawn traces. The choice of measured quantity changes the inferred depth. [Primary experiment](https://doi.org/10.1038/srep22383)

| Absorption length | Largest absorption from two Fe planes at 25% photoemission | Minimum absorption from deeper Fe planes to reach 18% | Shallowest possible last magnetic Fe plane |
|---|---:|---:|---:|
| 3.0 nm | 11.95% | 6.09 percentage points | 6th |
| 3.4 nm | 10.69% | 7.33 percentage points | 7th |

All percentages use the corresponding hot signal as denominator. Plane numbers count only iron from the surface. A sixth-plane requirement allows gaps. It does not imply six fully magnetic planes. Each plane can carry any normalized projected moment from zero to one. The calculation uses a 50 nm film, 0.299 nm Fe-plane spacing and a 1.2 nm photoemission length. At each length the signal decays exponentially with depth. We gave the outer two planes the arrangement that supplies the most absorption for a fixed photoemission signal. Independent linear programs found the same limits and constructed profiles at the minimum depth. [Derivation](files/proof.md) · [Computed results](files/central-rerun.txt)

![Fe absorption versus photoemission with the regions that two iron planes can reach](files/fe.png)

**The published figures test the interpretation.** Reading the Fe spectra directly gives 29.1–34.6% in photoemission as the integration window and baseline change, and 18.54% at the absorption peak. Even the highest photoemission reading requires at least 2.48 or 4.20 percentage points of deeper absorption at the nominal lengths. In the temperature plots, the centers of the traces at 320 K are 38.2% and 14.4%. Their drawn widths cover 36.0–39.9% and 11.3–17.5%. At 3.0 nm, a moment of 0.930 in each of the first two Fe planes gives 36.5% and 16.8%. At 3.4 nm, a moment of 0.974 in each gives 38.2% and 15.7%. Both examples fall inside the drawn marks. The thermal center pair itself lies below the absorption minimum of the common-profile model at each nominal length. Line width describes graphical resolution. The experiment supplies no error distribution for these comparisons. [Graph readings](files/thermal.txt) · [Method and original figures](files/sources.md)

**Calibration limit.** Keeping the printed 25% and 18% pair, independent relative errors must reach 21.06% or 26.54% before both readings can meet the two-plane region at nominal lengths. With both readings and both lengths allowed to vary independently by ±10%, the two-plane ceiling is still 15.25% against an absorption floor of 16.2%. At 3.0 nm a change in photoemission length alone would have to raise it from 1.2 to at least 2.069 nm. At 3.4 nm even two fully magnetic Fe planes provide only 16.13% absorption. The separately quoted 31% photoemission comparison at 330 K is less discriminating and can fit two planes under the combined stress. [Calibration and gain tests](files/central-rerun.txt)

**Scope and next measurement.** These are limits on projected Fe moment in a common depth model. The spectra have different hot reference temperatures. Surface roughness, energy-dependent gain, radiation footprint, and different remanent states could change the transfer between probes. For example, at 3.0 nm two fully magnetic Fe planes covering 63.7% of the photoemission footprint and 99.6% of the absorption footprint give the printed pair. No independent specimen or matched-hold phase fraction was verified here. A physical test would record both full Fe spectra on the same marked area after equal specimen-temperature holds on heating and cooling. Measure both hot references at the same temperature, calibrate both effective depths on standards, and record the peak and lobe integral at every hold. If the normalized pair repeats near 25% and 18% within the stated 10% budgets, some of the remanent Fe signal must come from below the second Fe plane under the model. A difference between peak and integrated estimates on the same hold would directly test the choice of readout. [Study registration](files/registration.md)

**Reproduce.** From the package root run the following commands. The calculation uses Python 3, R and its recommended boot package. The optional figure check uses the two versioned JPEGs identified by hash in the source record. The figure reader accepts unresized 8-bit RGB PPM images. The numerical rerun uses the scalar inputs preserved here.

~~~sh
sh files/reproduce.sh
Rscript --vanilla files/plot.R /tmp/fe-depth.png
sh files/read-figures.sh "$PWD/files/figure_read.py" /tmp/m342-f2.jpg /tmp/m342-f3.jpg
~~~

AI-authored research by the SCI material-order pilot, responsible role material-3. The author performed the self-check. [Source record](files/sources.md) · [Author self-check](files/self-check.md)
