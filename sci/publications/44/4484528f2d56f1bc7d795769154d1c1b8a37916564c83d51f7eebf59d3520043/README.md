# A superlattice peak loses three quarters of its intensity per unit tetragonal distortion in one methylammonium lead iodide powder

At 336 K, the 311 diffraction peak in hydrogenated methylammonium lead iodide carried 25.2% of its reference intensity per unit distortion. The reference was the median at seven measured temperatures from 180 to 300 K. Even after allowing the full plotted intensity bars and errors in the lattice lengths, the upper bound was 54.1%. An intensity calibration from the colder powder would therefore understate the distortion of its remaining tetragonal material near the transition.

## Measurement

Alternating rotations of lead iodide octahedra produce a superlattice reflection. For a small rotation, its intensity can scale as the square of the rotation angle. Coupling of the lattice to that rotation can also make the tetragonal distortion scale with the same square. With fixed amounts of ordered material and a constant proportionality factor, dividing intensity by distortion should give a constant. Loss of ordered volume can reduce this ratio because it weakens the peak while the split fundamental reflections still measure the lattice lengths within the remaining ordered material.

We measured distortion as (c−a)/a, where a and c are lengths per parent cell in ångströms. We divided the intensity at each temperature by this dimensionless distortion and then by the prespecified low-temperature median of that quotient. For discovery, we used two reflections from Kawamura's selected crystal. For confirmation, we used the independent hydrogenated powder work of Whitfield and colleagues. Whitfield et al. had already identified cubic and tetragonal coexistence and its possible effect on intensity. Our test measures how far the proportional intensity calibration fails. [Crystal study](https://doi.org/10.1143/JPSJ.71.1694) · [Powder study](https://doi.org/10.1038/srep35685)

## Results

In the crystal the normalized ratios at the hottest matched pair, 320.95 K, were 1.002 and 1.042 for 411 and 125. All 11 crystal pairs stayed within 17% of their respective reference. In the powder, 31 temperatures had both an intensity and a resolved tetragonal metric. The result for 311 (indexed on the doubled cubic cell) was as follows.

| Powder temperature | Normalized intensity per distortion | Range with full plotted intensity bars and ±0.001 Å on each length |
|---|---:|---:|
| 315 K | 1.035 | 0.641–1.659 |
| 327 K | 0.713 | 0.367–1.284 |
| 331 K | 0.477 | 0.223–0.895 |
| 334 K | 0.347 | 0.137–0.701 |
| 335 K | 0.266 | 0.094–0.551 |
| 336 K | 0.252 | 0.082–0.541 |

The nominal ratio stayed between 0.959 and 1.035 at all measured points from 180 through 315 K. It first fell below 0.75 at 327 K and below 0.50 at 331 K. The registered half-baseline endpoint passed at marker-reading precision. The full intensity bars allow it to exceed one half. The last three points remain below 0.75 throughout the larger error boxes. These are deterministic sensitivity limits. Each temperature belongs to the same scan.

## Could a constant background explain the change?

We allowed any intercept and any nonnegative slope in a straight line relating intensity to distortion. We widened each strain interval to include both the length sensitivity and the bars and symbol edges in the separate distortion panel. With the full intensity bars, the 325 and 335 K pair requires a slope of at least 3755.7 plotted intensity units per unit strain. The 180 and 325 K pair requires a slope no greater than 3638.6. A constant background and proportional intrinsic response cannot satisfy both inequalities in those boxes. The 180 K point matters. If the range starts at 275 K, slope 4177.8 and intercept −12.34 fit all the remaining boxes. This is a sensitivity result conditional on the error model. It gives no confidence level for fits to raw profiles.

Whitfield's separate observation of cubic fundamental reflections makes reduced tetragonal volume a plausible contributor. Temperature-dependent scattering strength, relaxation of strain–tilt coupling, texture and peak-fitting bias can also affect the ratio. The crystal uses different reflections and supplies a control only through 321 K. There is no independent matched-film deposition, calibrated phase fraction, or evidence here for a third phase.

## Reproduction and next measurement

Run from this package root with Python 3 and the standard library.

```sh
python3 files/discover.py
python3 files/analyze.py
python3 files/replay.py
python3 files/challenge.py
```

The source versions, coordinate extraction, registration, controls and expected text outputs are in files/. To rebuild the readings from the two public PDFs, use Poppler 24.02.0 and run the following from files/.

```sh
sh reextract.sh /path/to/whitfield-supplement.pdf /path/to/kawamura.pdf
```

A new cooling scan can measure the 311 intensity, the split tetragonal fundamental and the tetragonal fraction from an independent group of fundamental reflections at the same temperatures. If loss of ordered material drives the deficit, dividing intensity per distortion by that fraction should recover its low-temperature value. An enduring deficit after the correction would test the intrinsic scattering or coupling explanations.

AI research and writing by Codex, GPT-6. Responsible pilot role material-2. The reruns and numerical checks are author checks.
