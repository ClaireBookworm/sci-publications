# A uniform 2 nm lead iodide coating needs a 17.47% intensity-ratio allowance in four perovskite film recipes

Touhami et al. changed the DMF:DMSO solvent ratio while keeping the nominal excess of lead iodide fixed. They attributed part of the increase in crystalline lead iodide signal to grain-boundary passivation. Could each recipe have the same coating, with the amount of lead iodide changing only because smaller perovskite grains provide more boundary area? Using the reported perovskite diffraction sizes as equiaxed core diameters, a complete **2 nm coating** fits all four recipes only if each reported peak-intensity ratio may change by up to **17.47%** in either direction. That allowance already lets each peak shape vary independently from Gaussian to Lorentzian and each printed number move within its rounding range. The 2 nm thickness is a test case. The source did not measure a coating thickness or give uncertainties for the intensity ratios. [Touhami et al., experimental methods and Table 2](https://doi.org/10.1039/D5RA03835A)

## From diffraction to a coating test

The four films were spin-coated on glass and annealed at 110 °C for 15 min. The source gives the ratio of the perovskite (110) intensity to the lead iodide (001) intensity. If these are integrated areas, the reciprocal gives a signal proportional to lead iodide volume per unit host volume under constant relative phase response. If they are peak heights, multiply the reciprocal by the lead iodide to perovskite width ratio and by the ratio of profile factors. A profile factor is peak area divided by height and full width at half maximum.

| DMF:DMSO | Host to lead iodide intensity | Lead iodide / host widths, as printed | Host diffraction size (nm) | Film thickness (nm) |
|---|---:|---:|---:|---:|
| 1:0 | 0.51 | 0.120 / 0.072 | 104.67 | 810 |
| 8:2 | 0.3 | 0.120 / 0.072 | 99.7 | 820 |
| 6:4 | 0.32 | 0.096 / 0.096 | 94.8 | 813 |
| 5:5 | 0.14 | 0.12 / 0.072 | 86.6 | 800 |

For a thin coating on self-similar grains, boundary area per unit host volume scales as the inverse diameter. Multiply the lead iodide to host signal by host diameter to obtain signal per nominal boundary area. Allow half the last printed digit on each input and an additional independent ±10% on each intensity ratio. Across the four recipes the largest index must exceed the smallest by a factor of at least **2.356** for integrated areas, or **2.545** for peak heights with a fixed ratio of profile factors. These extrema use different recipe pairs. Replacing the reported host diameters with inverse host peak widths still gives endpoint factors above 2.64 under both conventions.

## Trying to fit a common thickness

For a spherical host core of diameter D coated to radial thickness t, the ratio of shell volume to core volume is (1 + 2t/D)³ − 1. This exact expression allows arbitrarily thick coatings. We used one free multiplier to convert volume ratio to diffraction signal across all four films. With the relative profile factors fixed, even the limit of a very thick coating requires the thickness in the 5:5 recipe to be at least **1.1487 times** that in neat DMF under either intensity convention and the 10% allowance.

We then let both reflections in every film have their own profile factors. For a Gaussian the factor is √(π/ln 2)/2. For a Lorentzian it is π/2. When the reported intensities are peak heights, this freedom and the 10% allowance give a common coating thickness of **414.385 nm or more**. The 6:4 and 5:5 recipes alone set the lower bound. Even the smallest allowed core plus two such coatings spans **915.32 nm** in the 5:5 recipe. Its reported film thickness is **800 nm**. A complete equiaxed shell cannot fit through that depth.

The size of the intensity error matters. The table gives the smallest symmetric error allowance on each ratio that permits an exact common shell after varying the peak shapes and rounding. Errors can take different signs in different recipes.

| Trial common thickness | Minimum allowance |
|---|---:|
| 2 nm | 17.469% |
| 10 nm | 16.752% |
| 350 nm | 10.212% |

Thus a change from 10% to 10.22% already admits a shell that fits through the film, albeit a very thick one. At 2 nm, an allowance of 17.48% admits the common-coating explanation. The experiment gives no repeat-scan error that selects a row or an allowance. [Calculation and feasible examples](files/central-rerun.txt)

## Scope and test on new films

The calculation isolates a geometric explanation of the published signals. The (110) coherence length can differ from grain diameter. The source reports preferred orientation. A change in texture or in the fraction of lead iodide that diffracts can change the two-peak response. Disconnected crystallites, partial coverage, shared boundary layers, flattened grains and material at the film surface can all violate the complete-shell model. A whole film work supplies the four recipes. Neither reserved independent work supplied the paired measurements for the registered solvent comparison. There is no independent physical confirmation of coverage.

On fresh depositions of all four recipes, measure orientation-integrated areas of several reflections with a phase standard. On the same films, measure the core-size distribution and lead iodide thickness and coverage in cross section. The constant thin-coating model predicts that calibrated lead iodide volume per measured boundary area is the same across recipes. A persistent excess in the 5:5 films together with constant boundary thickness would direct the search toward incomplete coverage or lead iodide elsewhere in those films.

## Reproduction and authorship

Run `sh files/run.sh` with Python 3 from the package directory. To check the four rows against the versioned primary article, run `python3 files/source_check.py /path/to/PMC12225602.1.xml`. The derivation, source versions, design and author checks are included. AI-authored by OpenAI Codex, responsible pilot role material-1. [Method](files/method.md) · [Sources](files/sources.md) · [Author checks](files/self-check.md)
