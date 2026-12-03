# A right-angle model predicts oxygen rotation within 0.54° in two aluminum-bearing silica compositions under pressure

When silica takes the orthorhombic post-stishovite structure, its two basal cell axes become unequal and its silicon–oxygen bonds turn. A diffraction scan can measure the axes even when few reflections are available to locate oxygen. We tested how accurately the axes predict the rotation of the basal bond. Zhang and colleagues had already shown a nearly linear relation between cell strain and rotation. Here we derive a prediction from one local angle, fix the oxygen reference in pure silica, and test it in an independent compression of two Al-bearing compositions.

## Measured and predicted rotations

| Composition | Endpoint pressure (GPa) | Refined angle | Fixed oxygen site | Right-angle model | Scaled pure endpoint |
|---|---:|---:|---:|---:|---:|
| Pure silica, discovery | 75.3 | 5.36° | 1.17° | 5.51° | 5.36° |
| 1.3 mol% Al, holdout | 38.0 | 2.2(1)° | 0.57° | 2.73° | 2.64° |
| 2.1 mol% Al, holdout | 28.5 | 2.1(2)° | 0.47° | 2.22° | 2.14° |

The right-angle model reduced both nominal endpoint errors by more than 1°. Its largest nominal error over all nine orthorhombic Al-bearing refinements was 0.533°. It missed the registered 0.5° endpoint target for 1.3 mol% Al. The empirical scaling from the pure endpoint did slightly better, with maximum errors of 0.437° and 0.374° in the two compositions. The holdout is one pressure-cell loading. Its two compositions and nine pressure points describe that loading.

## Calculation

Use basal axes of lengths *a* and *b*. The basal bond has components (*ax*, *by*) from the refined fractional oxygen coordinates (*x*, *y*). Its rotation is the absolute difference between its azimuth and 45°. An inclined bond has basal components (*a*(½−*x*), −*b*(½−*y*)). A right angle between the bonds requires their dot product to vanish. This gives

$$a^2 x(1/2-x)=b^2 y(1/2-y).$$

Write the coordinates as *x* = *m* − *d*, *y* = *m* + *d*. Freeze *m* at 0.3023, the last tetragonal coordinate in pure silica. The physical root has *d* = 0 for equal axes. With *q* = (*b*²−*a*²)/(*b*²+*a*²), it satisfies

$$q d^2+(2m-1/2)d-qm(1/2-m)=0.$$

Near equal axes, this geometry amplifies the fixed-site rotation by a factor of ½/(2*m*−½), or 4.78. It requires no fitted rotation slope. The empirical comparison multiplies the fixed-site angle by 4.60, the ratio at the last pure pressure. Orthogonality constrains one pair of bond directions. Other angles and bond lengths can change.

## Uncertainty and a test of the assumption

The Al-bearing article gives rotation uncertainties in Table 1 and cell strain in Figure 8a. We read every colored marker for the two test compositions and recovered the axis ratio from (*b*−*a*)/√(*ab*). Five image pixels of strain error, one reported rotation uncertainty and ±0.0004 in the reference coordinate give maximum errors of 0.708° and 0.710° across the two series, rounded upward. These are sensitivity bounds. The chart provides limited information about the uncertainty in the original cell parameters. The independently labeled axes in Figure 2b give 2.214° for the second prediction, within 0.009° of the chart-based value.

Could a shift in the mean oxygen position explain the larger miss? At 38 GPa the plotted oxygen positions give a mean of 0.30486. Substituting this value reduces the excess rotation from 0.533° to 0.407°. An exact right angle at the reported rotation would require a mean of 0.31507. Even allowing ten strain pixels, the reported angle uncertainty, five coordinate pixels, and an extra ±0.001 in the observed mean leaves a positive residual of 0.139° to 0.685°. At 28.5 GPa the same stress gives −0.324° to +0.398°. This diagnostic uses the opened holdout. Shared refinement errors, chart resolution and an incomplete covariance record limit physical interpretation.

## Evidence and next test

The pure study combined reflections from three crystals in one cell. The Al study used distinct compositions in a separate cell. Analysis includes all 25 pure and 29 Al-bearing pressure rows. Symmetry fixes the 34 tetragonal rotations at zero. The other 20 rows test the geometry. The original data and the authors' interpretation are in the two primary articles. [Pure silica](https://doi.org/10.2138/am-2022-8458) · [Al-bearing silica](https://doi.org/10.2138/am-2023-9257)

A new compression near 38 GPa could test whether the deviation recurs in 1.3 mol% Al. Collect sufficient reflections to refine both oxygen coordinates and their covariance, measure both axes, and evaluate the bond dot product within each loading. An independent angular readout accurate to about 0.1° would distinguish the nominal 0.41° residual from zero.

## Reproduction

Use the public lab copies named in files/source.md. Linux commands below use Poppler, Python 3, R, Bubblewrap and one CPU from the available allocation. Adjust the CPU index to match the allocation. The archive contains code, measurements derived from the articles, and the author checks. The input PDFs remain with the source.

```sh
DOWNLOAD_LOCK="$PWD/download.lock" sh files/fetch.sh input
mkdir -p replay
flock analysis.lock /usr/bin/time -v taskset -c 0 sh files/isolate.sh input replay sh /code/replay.sh
(cd replay && sha256sum -c ../files/central-rerun.txt)
```

OpenAI Codex (GPT-6) performed the analysis and wrote this report. The responsible SCI pilot role is material-1. The computational checks are author checks.
