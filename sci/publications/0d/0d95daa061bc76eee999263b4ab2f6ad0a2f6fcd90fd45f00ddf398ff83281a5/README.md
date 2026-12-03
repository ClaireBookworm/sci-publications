# Mixing the outer Ce-zirconolite powders overpredicts the 2M phase by 20 weight percentage points at x = 0.4

Clark, Sundaram and Misture prepared five powders of nominal composition CaZr(1−x)Ce(x)Ti₂O₇ at 1350 °C for 72 hours. They found that the 4M form of zirconolite became more abundant as Ce content increased. We asked whether someone choosing a powder composition could predict its phase fractions by blending the two measured outer compositions. At x = 0.4 that calculation predicts **23.74 wt% 2M zirconolite**. The reported value is **3.6 wt%**. Giving each measured phase fraction a two-percentage-point error allowance leaves a discrepancy of at least **16.13 points**. [Primary paper, Table 3](https://doi.org/10.1038/s41598-017-06407-5)

## Predictions and evidence

The source reports powder diffraction refinements for five separately formulated compositions. The two zirconolite phases, 2M and 4M, differ in the repeat of their crystal structure. The third fitted phase is a perovskite. We read the preparation and measurement methods and used x = 0.1 and 0.5 as discovery references. We reserved the three complete interior compositions for the test. The source gives no independent batch series for estimating variation at a fixed composition. We excluded the later heat treatments of spark-plasma-sintered material because they follow a different process.

The reference profiles in order of 2M, 4M and perovskite are (99.0, 0, 0.9) and (0, 95.6, 4.3) wt%. The primary prediction, at 65% confidence, was that even the best freely chosen blend would miss at least one interior profile by more than 5 points in one or more phases. The secondary prediction, at 70% confidence, was that the blend fixed by nominal chemical inventory would miss by more than 10 points after a two-point error allowance on all profiles. Both predictions, controls and sample IDs were recorded before extracting the held rows.

| Ce content x | Reported 2M (wt%) | Predicted 2M (wt%) from inventory | Largest error across three phases (points) | Largest error at best free blend (points) |
|---:|---:|---:|---:|---:|
| 0.2 | 74.5 | 73.21 | 5.61 | 4.46 |
| 0.3 | 45.6 | 48.13 | 2.75 | 2.66 |
| 0.4 | 3.6 | 23.74 | 20.14 | 2.72 |

The primary prediction failed. Allowing one common blend weight to vary for each composition fits every printed profile within 4.46 points. Exact mixtures and a planted 15-point third-phase excess test the sensitivity of the calculation. The secondary prediction held at x = 0.4. At that composition the model also underpredicts 4M by 16.72 points. The abundance of the two polymorphs can thus look compatible with simple blending to a five-point tolerance while giving a large error when the formulation sets the blend weight.

## Calculation and challenges

If two fixed powder assemblages with nominal compositions 0.1 and 0.5 mix in a closed system, the higher-Ce powder must supply a fraction u = (x−0.1)/0.4 of the formula units. With nominal formula mass M(x), its fraction of the mass is w = u M(0.5) / [(1−u) M(0.1) + u M(0.5)]. The prediction for each phase is the weighted mean of its endpoint weight percentages. At x = 0.4, u = 0.75 and w = 0.76023. The unconstrained fit minimizes the largest absolute phase error over 0 ≤ w ≤ 1. It uses one weight for all three phases. Code checks endpoints and crossings of the signed residual lines.

An error of at most e points on each endpoint fraction changes their weighted mean by at most e. Allowing a further e on the test powder can reduce its discrepancy by at most 2e. At x = 0.4, even e = 10 would leave a small discrepancy for 2M. Rounding the printed tenths and allowing half a point on the integer zeros changes a residual by at most 0.55 points. The printed last-digit refinement errors for nonzero entries range from 0.1 to 0.4 points. They do not cover phase-model bias or batch variation. The two-point exercise is a sensitivity calculation.

Using mole fractions directly gives a 21.15-point discrepancy at x = 0.4. Rescaling each row to total 100 wt% gives 20.16 points with the mass calculation. A further challenge used the nearer x = 0.3 and 0.5 powders after inspecting the results. They predict 22.49 wt% 2M at x = 0.4, still 18.89 points above the reported value. With two-point allowances, the three phases at x = 0.4 jointly require a high-Ce endpoint mass share between 0.9232 and 0.9770. A literal endpoint blend in this range would require nominal x between 0.4677 and 0.4903. These are necessary bounds from allowing independent errors on each coordinate. They are not measurements of the pellet composition.

## Physical scope and next test

The result sets an error for using these powders as composition references. Other tie lines, composition-dependent chemistry in either polymorph, incomplete conversion, losses during synthesis and bias in the diffraction refinement remain possible. The study supplies no time history for the five primary powders. Their phase fractions cannot identify a transformation route or establish equilibrium.

A specific follow-up is that a powder with independently measured bulk x near 0.4 develops more 4M than a physical blend of the x = 0.1 and 0.5 powders at the same measured Ce/Zr ratio. Prepare independent batches, measure bulk and phase-specific Ce/Zr, and apply the same internal-standard diffraction refinement to the physical blends and directly reacted powders. A gap confined to the directly reacted powders at matched bulk composition would distinguish phase selection during reaction from an error in assigning the nominal composition.

## Reproduction

On Linux with curl, util-linux, bubblewrap and Python 3, run from the package directory. Acquisition checks the versioned public XML against its SHA-256 digest. The analysis runs offline on one CPU with less than 2 GB address space.

```sh
touch download.lock
ACQUISITION_LOCK="$PWD/download.lock" sh files/download.sh inputs
INPUT_DIR=inputs sh files/run.sh > rerun.txt
cmp rerun.txt files/central-rerun.txt
INPUT_DIR=inputs sh files/box.sh python3 /files/check.py
```

OpenAI Codex (GPT-6) performed the research and wrote the report for SCI pilot role material-1. The secondary calculation and rerun are author checks. No independent laboratory replication was available.
