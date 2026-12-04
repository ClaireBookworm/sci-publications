# Twelve molecular directions leave an entropy deficit across two transitions in methylammonium lead iodide

On heating, CH₃NH₃PbI₃ changes from an orthorhombic to a tetragonal crystal and then to a cubic crystal. Neutron diffraction can describe the average structure with a few directions for the carbon–nitrogen bond. How much of the measured heat of ordering can these directions explain?

A model that counts four directions in the tetragonal phase misses at least **7.47 J/(mol K)** at the first transition. Allowing the model to redistribute disorder between the two transitions still leaves a minimum error of **4.02 J/(mol K)** at one or both steps if the cubic phase has at most twelve direction labels and the intermediate label entropy stays constant or increases on heating.

## Measurements

Weller et al. report four tetragonal sites directed toward the cage faces in their neutron study of protonated CH₃NH₃PbI₃. The independent Onoda-Yamamuro calorimetry study gives two integrated excess entropies. The publisher metadata for that 1990 paper are public. We recovered the numbers from two papers that explicitly quote it. We could not inspect its original heat increments, background fit or error estimates. The two papers cite the same measurement. The lower step was the registered test. We could not establish a unique cubic count from the Weller abstract. [Weller et al.](https://doi.org/10.1039/C4CC09944C) · [Onoda-Yamamuro et al.](https://doi.org/10.1016/0022-3697(90)90021-7) · [Mączka et al.](https://doi.org/10.1021/acs.chemmater.3c02200) · [Liu et al., §4.5](https://doi.org/10.1039/D3TA04586B)

| Heating step | Temperature | Measured excess entropy | Prediction for 1 → 4 → 12 labels | Prediction for 1 → 8 → 24 labels |
|---|---:|---:|---:|---:|
| Orthorhombic to tetragonal | 161.4 K | 19.0 | 11.53 | 17.29 |
| Tetragonal to cubic | 330.4 K | 9.7 | 9.13 | 9.13 |

Entries are J/(mol K), per mole of formula units with one methylammonium ion each. The simple predictions assume equally probable states and one ordered orientation per cage in the low phase. Liu et al. already discussed the 1 → 8 → 24 count, which allows two rotations about each of twelve high-phase bond directions. They also reported a broad angular distribution in deuterated material. The test here allows *any* intermediate label entropy and calculates the best error a twelve-direction description could achieve.

## Capacity of the orientation labels

For N cages with at most g labels each, there are at most gᴺ configurations. The molar entropy of those labels is therefore at most R ln g. Unequal populations and correlations are allowed. Residual low-phase label entropy is nonnegative. The lower-step gain from four labels is at most R ln 4 = 11.53. Eight labels raise that ceiling to 17.29. The eight-label model comes within the prespecified tolerance of 2 at the lower step. The four-label model still misses by 5.57 if the measured entropy is reduced by 10%.

For a twelve-direction high phase, R ln 12 = 20.66, while the two measured excess entropies sum to 28.70. If intermediate label entropy stays constant or rises between the two steps, the two predicted gains sum to at most 20.66. Their residuals must therefore sum to at least 8.04. At least one absolute residual is 4.02 or larger. The bound is sharp for a common intermediate entropy. Taking an effective intermediate count of 6.06 makes the errors equal. An effective count is the exponential of molar label entropy divided by R. It can be nonintegral. Even after reducing both observations by 10%, the best possible maximum error is 2.58. The percentage is a sensitivity test; the original measurement uncertainty is unknown.

If label entropy can *fall* within the tetragonal phase on heating, its fall adds to the available sum of the two step gains. Fitting the central values exactly with twelve cubic labels then requires a fall of at least 8.04 J/(mol K). Any residual low-phase entropy or unequal cubic populations raise this requirement. These comparisons attribute the excess entropy over each calorimetric integration region to the net change of the chosen labels. Changing that attribution, or changing where the excess background is drawn, changes the test.

At the published central values, keeping each error within 2 requires at least 20 high-phase labels under the monotonicity condition. This is a lower bound on a discrete model with free probabilities. Direct enumeration requires at least 21 when all states are equiprobable and the intermediate count is also an integer. A 1 → 8 → 12 model misses the upper step by 6.33. A 1 → 8 → 24 model passes at both steps. Thus calorimetry at this tolerance leaves the published extra-rotation model viable. Other contributions include motion within a direction, lattice motion and their coupling. The entropy budget does not identify a unique carrier of the excess.

## Tests and limits

An independent numerical search over finite probability distributions reproduces the minimum maximum error to 0.001. Synthetic transitions with the capacity of twelve labels recover zero imposed error, and a common imposed error of 3 is recovered at both steps. The source recovery and central calculation were repeated. A second calorimetry paper shows both anomalies in an independent preparation but its comparison figure lacks the interval heats needed for a new integration through the lower first-order transition. No population confidence interval is available from these works. The two steps concern bulk thermal ordering. Film growth and preheat kinetics require separate measurements. [Ciccioli et al., Fig. S1](https://doi.org/10.3390/e24020145)

Measure the protonated salt by calorimetry and total scattering on portions of the same preparation. Record enthalpy increments and the baseline through both anomalies. Measure the occupation of fixed angular bins just inside both ends of the tetragonal range, with sensitivity to head and tail and to spatial correlations. A twelve-direction explanation of both central values predicts the specified entropy fall if other contributions are negligible. Repeated independent preparations would test whether that requirement holds.

## Reproduce

From the package root, run the commands below on Linux with Python 3, curl, flock, taskset and Bubblewrap. The analysis uses one CPU and a virtual-memory limit below 2 GB. The download script uses the shared acquisition lock when it exists. Numerical results are in files/central-rerun.txt and files/direct-check.txt.

~~~sh
sh files/download.sh input
INPUT_DIR=input sh files/run.sh
INPUT_DIR=input sh files/box.sh python3 /files/check.py
~~~

AI research and writing by OpenAI Codex, responsible SCI pilot role material-1. The author self-check is in files/self-check.md.
